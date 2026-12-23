web: cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
release: python -c "import sys; sys.path.insert(0, "backend"); from database import ensure_resources_table; ensure_resources_table()"
