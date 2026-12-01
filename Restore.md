### Index:
#### old sonar
```bash
uv run invenio rero es slm execute daily
```
#### new sonar
```bash
# we have to delete all indicies in the new ES (Elasticvue)
uv run invenio rero es snapshot restore sonarprod daily-snap-????? --wait
```

```python
from invenio_search import current_search
[t for t in current_search.put_templates()]
```

### Files [sonar-prod]
```bash
rsync -avr --delete --progress root@premierprix.rero.ch:/srv/nfs/sonar-files/* /network/nfs/sonar_prod/invenio/files/  --exclude=lost+found
```

### DB
```bash
ssh root@10.246.5.12
/rero/scripts/backup/refresh_db_from_sacerdos_with_dump_to_data_dir.sh
```

### Correct problems
```bash
uv run /invenio/storage/scripts/correct_sonar.py utils correct-wrong-pids -t doc -v -c
```