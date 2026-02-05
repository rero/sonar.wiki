# Migration workflow steps

# Restore test
### Index:
#### sonar
```bash
poetry run invenio rero es snapshot create backup -n migration-20250924 -w
```

#### sonar dev
```bash
uv run invenio rero es snapshot repository create backup /invenio/storage/prod/es-backup

# clean indices
uv run invenio rero es snapshot list backup
uv run invenio rero es snapshot restore backup migration-20250924 --wait
```

### Files [sonar-setup-shell]
```bash
apt update
apt install rsync

rsync -avr --delete --progress /invenio/storage/files_prod/* /invenio/storage/files/new_files/  --exclude=lost+found --exclude=sonar_prod
```

### DB kerosen
#### export kerosen
```bash
ssh root@kerosen
su - postgres
pg_dump --clean sonar > /database/dump/sonar_prod_20251014.sql
exit

#### import sonar dev
psql -U sonar sonar < /invenio/storage/backup/dump/sonar_prod_20251014.sql
exit
```

### Correct problems
```bash
poetry run /invenio/storage/scripts/correct_sonar.py utils correct-wrong-pids -t doc -v -c
```
## v1.12.3 --> v1.12.4

### docker

- Change grobid version to `grobid/grobid:0.8.2-crf`

### projects data

- for all projects where organisation is not "hepvs", delete `validation` field
- for all hepvs projects where there is a field `validation.logs`:
    - for each log entry where `user` contains a "name" and "pid", change it to `user.$ref` with the user as a $ref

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