# Migration workflow steps
## # v1.11.0 --> v1.12.0

![alt](url)DB migration 9 -> 17 ???

### Alembic
```bash
poetry run invenio alembic upgrade
poetry run invenio rero es index update-mapping
```