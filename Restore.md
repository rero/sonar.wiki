### Index [sonar-copy]:
```bash
# we have to delete all indicies in the new ES (Elasticvue)
uv run invenio rero es snapshot restore sonarprod daily-snap-????? --wait
```

```python
from invenio_search import current_search
[t for t in current_search.put_templates()]
```

### Files [sonar-copy]
```bash
time \
rsync -av --delete --whole-file --info=progress2 /network/nfs/sonar_prod/invenio/files/ /network/nfs/sonar_copy/invenio/files/; \
rm /network/nfs/sonar_copy/invenio/files/sonar_prod; \
touch /network/nfs/sonar_copy/invenio/files/sonar_copy
````

### DB [10.246.5.12]
```bash
ssh root@10.246.5.12
/rero/scripts/backup/refresh_db_from_sacerdos_with_dump_to_data_dir.sh
```

### Correct problems
```bash
uv run /invenio/nfs/sonar_common/scripts/correc.py utils correct-wrong-pids -t doc -v -c
```