## -> v1.13.0(old)

### config
- Add SNL public key : `INVENIO_SONAR_APP_FTP_SNL_HOST_KEY=sftp.e-helvetica.nb.admin.ch ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILyMYlnnFQtUBifqkwWy/N9nx0xyayCVqH0pWTR3Zfmg` for https://github.com/rero/sonar/pull/1180
- Add new flask-wiki configs: 
    - `WIKI_ICON_TEMPLATE = "wiki/icons/fontawesome.html"`
    - `WIKI_TOAST_TEMPLATE = "sonar/macros/messages.html"`
    - `WIKI_URL_PREFIX_DEFAULTS = {"view": SONAR_APP_DEFAULT_ORGANISATION}`
- Adapt production config for stat-events, see https://github.com/rero/sonar/pull/1143/changes#diff-aba7f218eb624983abdca0f8e4d3f9589bda4160e7710cb71cc5b7ea42276cdc
- Add `SONAR_APP_DEPOSITS_DISABLE_NEW_PROJECT_ORGANISATIONS = ["hepvs"]` (https://github.com/rero/sonar/pull/1134/)
- Remove `ACCOUNTS_REGISTER_BLUEPRINT = True` (should be False by default) (https://github.com/rero/sonar/pull/1151/)
- Adapt production config for exports, see https://github.com/rero/sonar/pull/1130/changes#diff-aba7f218eb624983abdca0f8e4d3f9589bda4160e7710cb71cc5b7ea42276cdcR351-R404
- Adapt production config for aggregations and shard sizes: https://github.com/rero/sonar/pull/1164
- Change the variable for cache : "INVENIO_CACHE_TYPE=redis" -> "INVENIO_CACHE_TYPE=RedisCache"

## -> v1.13.0

### config
- Add SNL public key : `INVENIO_SONAR_APP_FTP_SNL_HOST_KEY=sftp.e-helvetica.nb.admin.ch ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILyMYlnnFQtUBifqkwWy/N9nx0xyayCVqH0pWTR3Zfmg` for https://github.com/rero/sonar/pull/1180
- Add new flask-wiki configs:
    - `WIKI_ICON_TEMPLATE = "wiki/icons/fontawesome.html"`
    - `WIKI_TOAST_TEMPLATE = "sonar/macros/messages.html"`
    - `WIKI_URL_PREFIX_DEFAULTS = {"view": SONAR_APP_DEFAULT_ORGANISATION}`
- The help pages are served by flask-wiki itself and are scoped per organisation: `WIKI_URL_PREFIX` becomes `/<org_code:view>/help`, the default organisation keeping `/help`. Old links to another organisation's help are not redirected.
- Change the variable for cache : "INVENIO_CACHE_TYPE=redis" -> "INVENIO_CACHE_TYPE=RedisCache"

### database

```bash
invenio alembic upgrade
```

The pending revisions all come from the Invenio bumps (records, indexer, pidstore, oaiserver, oauth, accounts, access, files-rest); SONAR itself adds none.

One of them aborts: `66db9c49c699` (invenio-records, "Alter datetime columns to utc aware") alters `records_metadata` *and* `records_metadata_version`, while SONAR disables versioning (`DB_VERSIONING = False`), so it stops on `relation "records_metadata_version" does not exist`. Apply the part that concerns us, mark the revision as applied, and resume:

```python
from invenio_db import db
from sqlalchemy import text

for column in ("created", "updated"):
    db.session.execute(
        text(
            f"ALTER TABLE records_metadata ALTER COLUMN {column} "
            f"TYPE TIMESTAMP WITH TIME ZONE USING {column} AT TIME ZONE 'UTC'"
        )
    )

db.session.commit()
```

```bash
invenio alembic stamp 66db9c49c699
invenio alembic upgrade
```

The `AT TIME ZONE 'UTC'` clause keeps the stored instants unchanged whatever the session time zone — Invenio stores naive UTC datetimes.

Check when done: `invenio alembic upgrade` runs without applying anything.

> Should `f9843093f686` (invenio-access) fail too, with `invalid input syntax for type integer: "superuser"`, then `access_actionsroles.role_id` is already a `varchar(80)` carrying its foreign key: the recipe is redundant and `invenio alembic stamp f9843093f686` moves past it.

### search indices

The `documents`, `projects`, `collections`, `subdivisions` and `users` mappings changed and require a **full reindex**: the `suggestions` nested field replaces the `completion` sub-fields, and the `autocomplete` analyzer is paired with a new `search_autocomplete` one. Neither can be applied to an existing index — `invenio rero es index update-mapping` fails on the analyzer and, where it succeeds, leaves the obsolete `completion` sub-fields behind.

```bash
# One fresh index per resource, filled from the current one, then the alias is
# switched and the old index deleted. Asks for confirmation before switching.
invenio rero es index rebuild documents
invenio rero es index rebuild projects
invenio rero es index rebuild collections
invenio rero es index rebuild subdivisions
invenio rero es index rebuild users

# Projects: second pass, from the database this time
invenio resources reindex projects
```

Documents need that second pass too, but there is no command for it — `invenio index reindex` indexes with the default indexer, which ignores the dumper of the record class and would leave `fulltext` and `suggestions` out again:

```python
from invenio_pidstore.models import PersistentIdentifier, PIDStatus
from sonar.modules.documents.api import DocumentRecord

indexer = DocumentRecord.get_indexer_class()()
indexer.bulk_index(
    pid.object_uuid
    for pid in PersistentIdentifier.query.filter_by(
        pid_type="doc", object_type="rec", status=PIDStatus.REGISTERED
    )
)
print("indexed, failed:", indexer.process_bulk_queue())
```


### RERODOC identifiers

The `/rerodoc/<pid>` route and the minter creating the `rerod` PIDs are both gone, so those PIDs and their `pidstore_redirect` rows are dead weight. The RERODOC value itself stays in the `identifiedBy` field of the documents, nothing is lost by removing them.

```python
from invenio_db import db
from invenio_pidstore.models import PersistentIdentifier, PIDStatus, Redirect

pids = PersistentIdentifier.query.filter_by(pid_type="rerod").all()

for pid in pids:
    # A redirected PID holds the id of its `Redirect` row in `object_uuid`.
    if pid.status == PIDStatus.REDIRECTED:
        redirect = db.session.get(Redirect, pid.object_uuid)
        if redirect:
            db.session.delete(redirect)
    db.session.delete(pid)

db.session.commit()
print(f"{len(pids)} RERODOC PIDs removed")
```

### Flask wiki

- Create the `editor` role, which now opens the help edition (`Permission(RoleNeed("editor"))`): `invenio roles create editor`.
- Reindex the wiki search: `invenio flask_wiki init-index && invenio flask_wiki index`


## v1.12.3 --> v1.12.4

### docker

- Change grobid version to `grobid/grobid:0.8.2-crf`

### projects data

- for all projects where organisation is not "hepvs", delete `validation` field

```python
"""Remove validation field from projects not belonging to hepvs.

Usage (from flask shell):
    from scripts.remove_validation_non_hepvs import run
    run(dry_run=True)   # simulation
    run()               # exécution réelle
"""

from elasticsearch_dsl import Q, Search
from invenio_db import db
from invenio_pidstore.models import PersistentIdentifier
from invenio_search import current_search

from sonar.resources.projects.api import Record
from sonar.proxies import sonar

def run(dry_run=False):
    """Remove the validation field from all projects not belonging to hepvs."""
    client = current_search.client
    service = sonar.service("projects")

    # Search for projects that:
    # - do NOT belong to organisation "hepvs"
    # - have a validation field
    search = Search(using=client, index="projects").query(
        Q(
            "bool",
            must=[
                Q("exists", field="metadata.validation"),
            ],
            must_not=[
                Q("term", metadata__organisation__pid="hepvs"),
            ],
        )
    )

    total = search.count()
    print(f"Found {total} project(s) to update.")

    if total == 0:
        print("Nothing to do.")
        return

    updated = 0
    errors = 0

    for hit in search.scan():
        project_id = hit.meta.id
        try:
            record = Record.get_record(project_id)
        except Exception as exc:
            print(f"  ERROR loading project {project_id}: {exc}")
            errors += 1
            continue

        org_info = hit.to_dict().get("metadata", {}).get("organisation", {})
        org_pid = org_info.get("pid", "unknown")

        if "validation" not in record.get("metadata", {}):
            print(f"  Skipping {project_id} (org={org_pid}): no validation field in DB.")
            continue

        print(f"  Removing validation from project {project_id} (org={org_pid})")

        if not dry_run:
            del record["metadata"]["validation"]
            record.commit()
            db.session.commit()
            service.indexer.index(record)

        updated += 1

    if dry_run:
        print(f"\n[DRY RUN] Would have updated {updated} project(s). {errors} error(s).")
    else:
        print(f"\nDone. Updated {updated} project(s). {errors} error(s).")
```

## v1.11.0 --> v1.12.0

### Alembic
```bash
uv run invenio alembic stamp 428b919be0ea
uv run invenio alembic upgrade
```
### Update mapping

```python
from invenio_search import current_search_client
current_search_client.indices.create('records-record-v1.0.0')
```
```bash
uv run invenio rero es index update-mapping
```
### Documents

Remove _oai in documents.
```python
# estimation for 300'000 records: 5h
from invenio_pidstore.models import PersistentIdentifier
from rero_invenio_base.modules.tasks import run_on_worker
from rero_invenio_base.modules.utils import chunk


code = '''
def pop_oai(_ids):
    from sonar.modules.documents.api import DocumentRecord
    from invenio_db import db
    success = 0
    failed = 0
    for uuid in _ids:
        try:
            record = DocumentRecord.get_record(uuid)
            if record.get('_oai'):
                record['_oai'].pop('updated', None)
                record['_oai'].pop('sets', None)
                record.commit()
                db.session.commit()
                record.reindex()
                success += 1
        except Exception as err:
            print(f"Exception {uuid}: {err}")
            failed += 1
    return {"success": success, "failed": failed}
'''


parallel = 7
ids = [pid.object_uuid for pid in PersistentIdentifier.query.filter_by(pid_type='doc').filter_by(status='R').all()]
for count, c in enumerate(chunk([str(val) for val in ids], len(ids) // parallel), 1):
    res = run_on_worker.delay(code, 'pop_oai', c)
    print('documents', count, len(c), res)

```
```bash
index_name=`uv run invenio rero es index info -i documents |grep -v percolator`
echo $index_name
uv run invenio rero es index move documents $index_name documents-document-v1.0.0-20250923 -v
uv run invenio index delete $index_name --yes-i-know
```

### Deposits

Remove category from deposit.
```python
from sonar.modules.deposits.api import DepositRecord
n = 0
for pid in PersistentIdentifier.query.filter_by(
            pid_type='depo').filter_by(status='R').all():
    try:
        record = DepositRecord.get_record(pid.object_uuid) 
        n += 1
        changed = False
        for f in record.get('_files', []):
            if 'category' in f:
                del f['category']
                changed = True
            if 'embargo' in f:
                del f['embargo']
                changed = True
        if changed:
            record.commit()
            db.session.commit()
            record.reindex()
    except:
        print(f"Failed to update record {pid.pid_value}")

print(f"Updated {n} records")
```


```bash
index_name=`uv run invenio rero es index info -i deposits | grep -v percolator`
echo $index_name
uv run invenio rero es index move deposits $index_name deposits-deposit-v1.0.0-20250923 -v
uv run invenio index delete $index_name --yes-i-know
```
### Organisations

```bash
index_name=`uv run invenio rero es index info -i organisations | grep -v percolator`
echo $index_name
uv run invenio rero es index move organisations $index_name organisations-organisation-v1.0.0-20250923 -v
uv run invenio index delete $index_name --yes-i-know
```

### Collections

```bash
index_name=`uv run invenio rero es index info -i collections | grep -v percolator`
echo $index_name
uv run invenio rero es index move collections $index_name collections-collection-v1.0.0-20250923 -v
uv run invenio index delete $index_name --yes-i-know
```
### ConfigMap
- replace `INVENIO_SQLALCHEMY_POOL_RECYCLE` by `INVENIO_SQLALCHEMY_ENGINE_OPTIONS: '{ "pool_recycle": 360 }'`
- set the config in the sqlalchemy container/server by setting `PGOPTIONS` to `-c statement_timeout=30s -c idle_in_transaction_session_timeout=60s`
- add `IDP_CERTIFICATES_DIR: /invenio/storage/prod/data/idp_certificates`
- add `SONAR_FILES_PATH: /invenio/storage/files`
- add `PYTHONWARNINGS: ignore`

### Post migration

- fix res in update mapping -> [fix(es): error handling in update_mapping #24](https://github.com/rero/rero-invenio-base/pull/24)
- fix number of replicas for event stats and stats
- add move files to rero-invenio-base
- make a minor version with the APP_ENV fix -> [fix: flask env does not exists anymore #1062](https://github.com/rero/sonar/pull/1062)
- fix monitoring db_connection_counts "error": "Textual SQL expression '\\n            select\\n     ...' should be explicitly declared as text('\\n            select\\n     ...')" -> [fix(monitoring): database counts #1063](https://github.com/rero/sonar/pull/1063)