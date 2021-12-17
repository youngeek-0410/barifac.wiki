## migrate
```bash
export PYTHONPATH=/home/ubuntu/barifac/fastapi
cd fastapi/app/db/
poetry run alembic upgrade head
```

## gunicorn
```bash
cd fastapi
poetry run gunicorn app.main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```