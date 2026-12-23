# Backend

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

The API runs at http://127.0.0.1:8000 and its documentation at http://127.0.0.1:8000/docs.

On Render: root directory `backend`, build command `pip install -r requirements.txt`, start command `uvicorn app:app --host 0.0.0.0 --port $PORT`.
