# Economic Indicators — REST API

Django REST API to create, list, update and delete economic indicators (GDP, inflation, exchange rate, revenue, expenses), with a vanilla JavaScript client that also shows Brazil's current Selic rate from the Central Bank's public API. Built for a university course (Systems Analysis and Development).

![Screenshot](docs/screenshot.png)

## Stack

- **Python** · **Django** · **Django REST Framework** (`ModelViewSet` + router)
- **django-cors-headers**, **Gunicorn**
- **SQLite**
- Frontend in `frontend/`: HTML, CSS and JavaScript (Fetch API)
- External data: [Banco Central do Brasil — Selic series](https://api.bcb.gov.br/dados/serie/bcdata.sgs.1178/dados?formato=json)
- Deployed on Render

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/indicadores/` | List indicators |
| POST | `/api/indicadores/` | Create an indicator (`tipo`, `valor`, `ano`) |
| GET | `/api/indicadores/{id}/` | Get one indicator |
| PUT / PATCH | `/api/indicadores/{id}/` | Update an indicator |
| DELETE | `/api/indicadores/{id}/` | Delete an indicator |

## Running locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
DJANGO_DEBUG=1 python manage.py runserver   # http://127.0.0.1:8000/api/indicadores/
```

## Configuration

| Variable | Required | Description |
|---|---|---|
| `DJANGO_SECRET_KEY` | in production | Django secret key. The server refuses to start without it when `DJANGO_DEBUG` is not `1`. |
| `DJANGO_DEBUG` | no | Set to `1` for local development (debug pages, built-in dev key). Off by default. |

Generate a key with `python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"`.

Frontend:

```bash
cd frontend
python -m http.server 5500          # http://localhost:5500/index.html
```

`frontend/script.js` points `API_URL` at the Render deployment; change it to `http://127.0.0.1:8000/api/indicadores/` to use the local API.

## Project structure

```
indicadores_api/   Django settings and root URLs
orcamentos/        Indicator model, serializer, viewset and routes
frontend/          static client
```
