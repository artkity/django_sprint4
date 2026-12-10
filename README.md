# API Yatube

REST API для социальной платформы Yatube. API позволяет получать публикации и
группы, создавать и редактировать собственные публикации и комментарии, а
также подписываться на авторов.

## Установка

1. Создайте и активируйте виртуальное окружение:

   ```bash
   python -m venv venv
   source venv/bin/activate
   ```

   В Windows PowerShell используйте `venv\Scripts\Activate.ps1`.
2. Установите зависимости:

   ```bash
   pip install -r requirements.txt
   ```
3. Перейдите в папку `yatube_api`, выполните миграции и запустите сервер:

   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

Документация API доступна по адресу `http://127.0.0.1:8000/redoc/`.

## Аутентификация

Получите JWT-токены запросом:

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{"username": "username", "password": "password"}
```

Передавайте access-токен в заголовке:

```http
Authorization: Bearer <access-token>
```

## Основные эндпоинты

| Метод | URL | Назначение |
| --- | --- | --- |
| GET | `/api/v1/posts/` | Список публикаций |
| POST | `/api/v1/posts/` | Создание публикации |
| GET | `/api/v1/groups/` | Список групп |
| GET/POST | `/api/v1/posts/{post_id}/comments/` | Комментарии публикации |
| GET/POST | `/api/v1/follow/` | Список подписок и новая подписка |
