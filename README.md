# Redis Practices — FastAPI и Redis

Учебный API для практики базовых команд Redis через HTTP. Цель — понять работу клиента Redis, хранение ключей и значений, а также запуск приложения и базы в Docker Compose.

## Что реализовано сейчас

| HTTP-маршрут | Команды Redis |
|---|---|
| `GET /pr1/ping` | PING |
| `GET /pr1/set-get` | SET, GET |
| `GET /pr1/del-exists` | EXISTS, DEL |

Маршруты второго и третьего примера изменяют один демонстрационный ключ. Это учебные примеры, а не дизайн production REST API. Остальные структуры Redis и очистка БД пока не реализованы отдельными маршрутами.

## Стек

Python 3.12 (Docker), FastAPI, redis-py, Redis 7, Uvicorn, Docker Compose.

## Запуск в Docker

Требуются Docker и Docker Compose:

```bash
git clone https://github.com/Vegas30/redis_practices.git
cd redis_practices
docker compose up --build
```

Compose поднимает Redis (6379) и API (8000). Откройте [Swagger UI](http://127.0.0.1:8000/docs) и последовательно вызовите три маршрута. Redis хранит данные в именованном volume.

Примеры проверок:

```bash
curl http://127.0.0.1:8000/pr1/ping
curl http://127.0.0.1:8000/pr1/set-get
curl http://127.0.0.1:8000/pr1/del-exists
```

Остановить контейнеры: `docker compose down` (данные volume не удаляются).

## Структура

```text
app/main.py                   FastAPI-приложение
app/core/redis.py             подключение Redis
app/services/redis_service.py сервис строковых команд
app/routers/practice01.py     учебные эндпоинты
Dockerfile / docker-compose.yml
```

## Дальнейшее развитие

TTL, списки, множества, хеши, sorted sets, кэширование и rate limiting — направления следующих практик, а не уже реализованные возможности. В текущей версии нет автоматических тестов. Используйте изолированную локальную среду; Redis опубликован на порту 6379 без production-защиты.
