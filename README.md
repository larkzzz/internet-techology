# TaskFlow API

REST API для управления задачами команды на FastAPI, PostgreSQL 16, SQLAlchemy 2 и Alembic. Запускается через Docker Compose.

## Запуск

```bash
cp .env.example .env   # при желании поменяйте пароль
docker compose up --build
```

При старте контейнер `api` дожидается готовности PostgreSQL, применяет миграции (`alembic upgrade head`) и запускает Uvicorn.

- API: http://localhost:8000
- Swagger UI: http://localhost:8000/docs
- Проверка здоровья: http://localhost:8000/health

Остановка с сохранением данных:

```bash
docker compose down
```

Полный сброс вместе с volume базы:

```bash
docker compose down -v
```

## Ресурсы

Для `users`, `projects`, `labels`, `tasks`, `comments`:

| Метод | URL | Код |
|---|---|---|
| `GET` | `/v1/{resource}` | 200 |
| `GET` | `/v1/{resource}/{id}` | 200 / 404 |
| `POST` | `/v1/{resource}` | 201 / 409 / 422 |
| `PATCH` | `/v1/{resource}/{id}` | 200 / 404 / 409 / 422 |
| `DELETE` | `/v1/{resource}/{id}` | 204 / 404 / 409 |

Фильтры: `GET /v1/tasks?project_id=1&status=open`, `GET /v1/comments?task_id=1`.

Правила удаления: задачи удаляются вместе с проектом, комментарии вместе с задачей. При удалении пользователя или метки поле `assignee_id` / `label_id` у задачи становится `NULL`. Пользователя с комментариями удалить нельзя (`409`).

## Примеры запросов

```bash
curl http://localhost:8000/health
```

```bash
curl -X POST http://localhost:8000/v1/users \
  -H "Content-Type: application/json" \
  -d '{"email": "alice@example.com", "display_name": "Alice"}'
```

```bash
curl -X POST http://localhost:8000/v1/projects \
  -H "Content-Type: application/json" \
  -d '{"name": "API course", "description": "Учебный проект"}'
```

```bash
curl -X POST http://localhost:8000/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"project_id": 1, "assignee_id": 1, "title": "Сделать CRUD", "priority": "high"}'
```

```bash
curl -X PATCH http://localhost:8000/v1/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}'
```

```bash
curl "http://localhost:8000/v1/tasks?project_id=1&status=done"
```

## Миграции

Внутри контейнера:

```bash
docker compose exec api alembic current
docker compose exec api alembic downgrade base
docker compose exec api alembic upgrade head
```

Локально (PostgreSQL должен быть доступен, `DATABASE_URL` берётся из окружения или `.env`):

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL=postgresql+psycopg2://taskflow:taskflow@localhost:5432/taskflow
alembic upgrade head
uvicorn app.main:app --reload
```

## Логирование

TaskFlow использует стандартный модуль Python [`logging`](https://docs.python.org/3.12/howto/logging.html). [`logging.Logger`](https://docs.python.org/3.12/library/logging.html#logger-objects) — это объект из этого модуля, а не отдельная библиотека. `get_logger()` возвращает именованный логгер (`taskflow.api`, `taskflow.crud` и др.). В [`app/logging_config.py`](app/logging_config.py) общий логгер `taskflow` задаёт порог, `StreamHandler` отправляет записи в stdout, а форматтер оформляет их как текст или JSON.

Логи пишутся в stdout (`docker compose logs -f api`) и настраиваются переменными окружения в `.env`:

| Переменная | Значения | По умолчанию |
|---|---|---|
| `LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL` (регистр не важен) | `INFO` |
| `LOG_FORMAT` | `text` — для чтения человеком, `json` — одна JSON-строка на запись | `text` |

Что пишется на каждом уровне:

| Уровень | Число | События |
|---|---|---|
| `DEBUG` | 10 | чтение записи, параметры фильтров списков, изменяемые поля в PATCH, успешный `/health` |
| `INFO` | 20 | старт и остановка API, каждый HTTP-запрос (метод, путь, код, время), создание / изменение / удаление записей |
| `WARNING` | 30 | запись не найдена (404), конфликт с БД (409), ошибка валидации (422) |
| `ERROR` | 40 | необработанное исключение: `logger.exception()` пишет стектрейс, клиент получает `500` без подробностей |
| `CRITICAL` | 50 | `/health` не может подключиться к базе (503) |

`LOG_LEVEL` — минимальный уровень вывода: при `INFO` скрыт только `DEBUG`, при `DEBUG` видны все пять. `NOTSET` (0) у дочерних логгеров означает наследование порога, а не отдельную серьёзность события.

Обычный HTTP-лог не записывает тело запроса или строку параметров. Стектрейсы могут содержать детали исключений: не публикуйте их без проверки.

### Как показать все пять уровней

Запустите из корня проекта (на Windows можно заменить `python` на `py`). Команда использует форматтер TaskFlow, но не запускает API и не требует базы данных или Docker:

```bash
python -c "from app.logging_config import get_logger, setup_logging
setup_logging('DEBUG')
logger = get_logger('demo')
logger.debug('Detailed diagnostics')
logger.info('Operation completed')
logger.warning('Resource not found')
logger.error('Operation failed')
logger.critical('Database unavailable')"
```

```text
2026-11-06 18:12:00,486 DEBUG    taskflow.demo: Detailed diagnostics
2026-11-06 18:12:00,486 INFO     taskflow.demo: Operation completed
2026-11-06 18:12:00,486 WARNING  taskflow.demo: Resource not found
2026-11-06 18:12:00,486 ERROR    taskflow.demo: Operation failed
2026-11-06 18:12:00,486 CRITICAL taskflow.demo: Database unavailable
```

Для просмотра реальных событий задайте `LOG_LEVEL=DEBUG` в `.env`, примените настройку командой `docker compose up -d api` и откройте `docker compose logs -f api`. Запрос к `/health` при доступной БД даст `DEBUG` и `INFO`, а запрос за несуществующей задачей — `WARNING`. Сценарии `ERROR` и `CRITICAL` имитируются в [интеграционных тестах](tests/integration/test_logging.py).

## CI

GitHub Actions (`.github/workflows/ci.yml`) запускается на каждый push и pull request и состоит из трёх джоб:

| Джоба | Инструмент | Что проверяет |
|---|---|---|
| Style | [ruff](https://docs.astral.sh/ruff/) | форматирование (`ruff format --check`) и правила стиля: PEP 8, порядок импортов, именование (`ruff check`) |
| Static analysis | [mypy](https://mypy-lang.org/) `--strict` | типы во всём коде `app/` и `alembic/env.py` |
| Tests | pytest + PostgreSQL 16 | все тесты и 100% покрытие кода |

Те же проверки локально:

```bash
pip install -r requirements-dev.txt
ruff format --check . && ruff check .
mypy
pytest
```

## Тесты

Тесты написаны на pytest и разделены на четыре группы:

| Папка | Маркер | Что проверяет |
|---|---|---|
| `tests/unit` | `unit` | Pydantic-схемы, `crud`, настройки и сессию БД на моках, без PostgreSQL |
| `tests/integration` | `integration` | все эндпоинты через `TestClient` на реальной БД: коды 200/201/204/404/409/422, фильтры, каскады |
| `tests/db` | `db` | миграции (upgrade/downgrade, совпадение с моделями, offline-режим), типы колонок, `UNIQUE`, `CHECK`, `CASCADE` / `SET NULL` / `RESTRICT` прямо в PostgreSQL |
| `tests/e2e` | `e2e` | полный сценарий из задания по HTTP на запущенном Uvicorn |

Покрытие кода `app/` и `alembic/` (включая ветвления) обязано быть 100%, иначе `pytest` завершится с ошибкой.

Тесты используют отдельную базу `taskflow_test` (создаётся автоматически) и откажутся запускаться, если имя базы не оканчивается на `_test`, поэтому данные из основной базы не пострадают.

Запуск в Docker одной командой:

```bash
docker compose --profile test run --rm --build tests
```

Только одна группа:

```bash
docker compose --profile test run --rm --build tests pytest -m unit --no-cov
```

E2E против уже запущенного `docker compose up` API:

```bash
docker compose --profile test run --rm --build -e E2E_BASE_URL=http://api:8000 tests pytest tests/e2e --no-cov
```

Локально (нужен PostgreSQL на `localhost:5432`):

```bash
pip install -r requirements-dev.txt
export TEST_DATABASE_URL=postgresql+psycopg2://taskflow:taskflow@localhost:5432/taskflow_test
pytest
```

## Структура

```text
app/
  main.py        # приложение, /health, подключение роутеров
  config.py      # настройки из окружения
  database.py    # engine, сессии, Base
  models.py      # ORM-модели
  schemas.py     # Pydantic-схемы запросов и ответов
  crud.py        # общие операции: 404, PATCH, обработка конфликтов БД (409)
  routers/       # users, projects, labels, tasks, comments
alembic/versions/0001_initial_schema.py
tests/
  unit/ integration/ db/ e2e/
```
