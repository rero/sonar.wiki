### Index:
#### sonar
```bash
uv run invenio rero es snapshot create backup -n migration-20250924 -w
```

#### sonar dev
```bash
uv run invenio rero es snapshot repository create backup /invenio/storage/prod/es-backup

# clean indices
uv run invenio rero es snapshot list backup
uv run invenio rero es snapshot restore backup migration-20250924 --wait
```

```python
from invenio_search import current_search
[t for t in current_search.put_templates()]
```

### Files [sonar-setup-shell]
```bash
# run in sonar-setup-shell
rsync -avr --delete --progress /invenio/storage/files_prod/* /invenio/storage/files/new_files/  --exclude=lost+found --exclude=sonar_prod
```

### DB kerosen
#### sonar copy
```bash
ssh root@sacerdos
./copy_pg.sh

#### export kerosen
```bash
ssh root@kerosen
su - postgres
pg_dump --clean sonar > /database/dump/sonar_prod_20251014.sql
exit
```

#### import sonar dev
```
# run in sonar-db
psql -U sonar sonar < /invenio/storage/backup/dump/sonar_prod_20251014.sql
exit
```

### Correct problems
```bash
uv run /invenio/storage/scripts/correct_sonar.py utils correct-wrong-pids -t doc -v -c
```