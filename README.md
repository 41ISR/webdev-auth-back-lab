# Маркетплейс: деплой API

## Вы не форкаете этот код, вы просто берете его и деплоите не изменяя исходники

_API будет доступно по адресу `https://api2.<sub>.kitek-pg.ru/api/...`_

## Часть 1. Подготовка

### 1.1. Что должно быть готово

Проверьте, что на сервере есть всё необходимое:

- `api2.<sub>.kitek-pg.ru` резолвится на этот сервер, порты 80/443 открыты. Проверьте через `dig +short <sub>.kitek-pg.ru`
- В SWAG `api2` может уже быть в `SUBDOMAINS`, если нет - добавьте

Дальше `<sub>` — это ваш сабдомен.

### 1.2. Клонирование репозитория

Репозиторий клонируется под именем `webdev-auth-back-lab`. Переименуйте папку в `marketplace-api`: compose и инструкция ниже используют это имя.

1. Перейдите в `/srv/app`.
2. Склонируйте репозиторий под именем `webdev-auth-back-lab`.
3. Переименуйте папку в `marketplace-api`.
4. Перейдите в неё.

```bash
cd /srv/app
git clone <repo-url>
mv webdev-auth-back-lab marketplace-api
cd marketplace-api
```

---

## Часть 2. Файлы приложения

### 2.1. `Dockerfile`

1. Создайте файл `Dockerfile` в корне `marketplace-api`.
2. Скопируйте в него код:

```dockerfile
FROM node:22-bookworm-slim AS deps

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev && npm cache clean --force


FROM node:22-bookworm-slim AS runtime

ENV NODE_ENV=production \
    PORT=3001 \
    DATA_DIR=/app/data

WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY package.json index.js entrypoint.sh ./

COPY database.json ./seed/database.json

RUN chmod +x entrypoint.sh \
    && mkdir -p /app/data \
    && chown -R node:node /app \
    && ln -s /app/data/database.json /app/database.json

USER node

EXPOSE 3001

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 3001) + '/api/stats').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

ENTRYPOINT ["./entrypoint.sh"]
CMD ["node", "index.js"]
```


### 2.2. `entrypoint.sh`

1. Создайте файл `entrypoint.sh` в корне `marketplace-api`.
2. Скопируйте в него код:

```sh
#!/bin/sh
set -eu

if [ ! -s /app/data/database.json ]; then
    cp /app/seed/database.json /app/data/database.json
fi

exec "$@"
```

### 2.3. Каталог для базы

1. Перейдите в `/srv/app/marketplace-api`.
2. Создайте каталог `data`.
3. Если каталог создан от другого пользователя, смените владельца на UID 1000.

```bash
cd /srv/app/marketplace-api
mkdir -p data
sudo chown -R 1000:1000 data   # только если нужно
```

Контейнер работает от пользователя `node` (UID 1000). Каталог `data` должен быть доступен ему на запись.

---

## Часть 3. Общий compose

### 3.1. Сервис `marketplace-api`

Откройте `/srv/app/docker-compose.yml`.

**Что нужно сделать:**

1. Добавьте сервис `marketplace-api`.
2. Подключите его к сети `api2`.

```yaml
services:
    # ... существующий swag и остальные сервисы ...

    marketplace-api:
        build:
            context: ./marketplace-api
            dockerfile: Dockerfile
        image: marketplace-api:latest
        container_name: marketplace-api
        restart: unless-stopped
        environment:
            NODE_ENV: production
        volumes:
            - ./marketplace-api/data:/app/data
        networks:
            - api2
```

**Важно:**

- `container_name: marketplace-api` должен совпадать с `$upstream_app` в конфиге SWAG.
- `ports` для API не нужны: наружу смотрит только SWAG.
- `volumes` обязателен, иначе база будет жить в слое контейнера и пропадёт при пересоздании.

### 3.2. Сеть `api2`

**Что нужно сделать:**

1. Добавьте сеть `api2` в топ-левел `networks`.
2. Добавьте `api2` в `networks` сервиса `swag`.
3. Проверьте, что compose валиден.

```yaml
services:
    swag:
        # ... остальное без изменений ...
        networks:
            - app1
            - api1
            - api2 # <-- добавить

networks:
    app1:
        name: app1
    api1:
        name: api1
    api2: # <-- добавить
        name: api2
```

Проверьте конфиг:

```bash
cd /srv/app
docker compose config
```

### 3.3. Сертификат

**Что нужно сделать:**

1. Откройте `/srv/app/docker-compose.yml`.
2. Проверьте `SUBDOMAINS` в `swag.environment`.
3. У вас там должен быть api2 в списке сабдоменов.

```yaml
- URL=ivanov.kitek-pg.ru
- SUBDOMAINS=app1,api1,api2
```

---

## Часть 4. Конфиг SWAG

### 4.1. Создание файла

**Что нужно сделать:**

1. Если файл `api2.subdomain.conf` уже существует, удалите его:

```bash
rm -f /srv/app/swag/nginx/proxy-confs/api2.subdomain.conf
```

2. Создайте файл `/srv/app/swag/nginx/proxy-confs/api2.subdomain.conf` (например, через `nano`).
3. Скопируйте в него код:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name api2.*;

    include /config/nginx/ssl.conf;

    client_max_body_size 0;

    location /api/ {
        proxy_hide_header Access-Control-Allow-Origin;
        proxy_hide_header Access-Control-Allow-Methods;
        proxy_hide_header Access-Control-Allow-Headers;

        add_header Access-Control-Allow-Origin  "*" always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;

        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;

        set $upstream_app marketplace-api;
        set $upstream_port 3001;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }
}
```

---

## Часть 5. Запуск и проверка

### 5.1. Запуск

**Что нужно сделать:**

1. Перейдите в `/srv/app`.
2. Соберите образ и запустите сервисы.
3. Перезапустите SWAG, чтобы nginx подхватил новый конфиг.
4. Проверьте статус контейнеров и логи API.

```bash
cd /srv/app
docker compose up -d --build marketplace-api
docker compose restart swag
```

```bash
docker compose ps
docker compose logs -f marketplace-api
```

Ожидаемо: `marketplace-api` в статусе `Up (healthy)`, в логах `🚀 Marketplace API running on http://localhost:3001`.

### 5.2. Проверка API

**Что нужно сделать:**

1. Проверьте статистику, в любом терминале или в браузере сделайте запрос

```bash
curl -i "https://api2.%SUBDOMAIN%.kitek-pg.ru/api/stats"
```

## Backend

_Апи развернуто по адресу `https://api.kitek-pg.ru/api/marketplace`_

Этот проект представляет собой REST API для маркетплейса, где пользователи могут создавать карточки товаров на продажу и делать ставки на товары других пользователей.

## Описание API

### Аутентификация

API использует JWT токены для аутентификации. После регистрации или входа вы получите токен, который нужно передавать в заголовке `Authorization: Bearer <token>` для защищенных эндпоинтов.

---

## Публичные эндпоинты (не требуют аутентификации)

### 1. Регистрация пользователя
**POST** `/api/auth/register`

Создает новую учетную запись пользователя.

**Тело запроса:**
```json
{
  "username": "testuser",
  "password": "password123",
  "email": "test@example.com"
}
```

**Ответ (успех):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

**Возможные ошибки:**
- `400` - Неверные данные (имя пользователя < 3 символов, пароль < 6 символов)
- `409` - Пользователь с таким именем уже существует

### 2. Вход в систему
**POST** `/api/auth/login`

Авторизация существующего пользователя.

**Тело запроса:**
```json
{
  "username": "testuser",
  "password": "password123"
}
```

**Ответ (успех):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

**Возможные ошибки:**
- `400` - Не указано имя пользователя или пароль
- `401` - Неверное имя пользователя или пароль

### 3. Получение всех товаров
**GET** `/api/items`

Возвращает список всех товаров, отсортированных по дате создания (новые первые).

**Ответ:**
```json
[
  {
    "id": 1,
    "title": "Ноутбук Dell",
    "description": "Игровой ноутбук в отличном состоянии",
    "price": 50000,
    "userId": 1,
    "username": "testuser",
    "status": "active",
    "imageUrl": "https://example.com/laptop.jpg",
    "createdAt": "2025-10-07T16:45:52.058Z",
    "highestBid": 55000,
    "bidCount": 3
  }
]
```

### 4. Получение одного товара
**GET** `/api/items/:id`

Возвращает товар по его идентификатору.

**Ответ:**
```json
{
  "id": 1,
  "title": "Ноутбук Dell",
  "description": "Игровой ноутбук в отличном состоянии",
  "price": 50000,
  "userId": 1,
  "username": "testuser",
  "status": "active",
  "imageUrl": "https://example.com/laptop.jpg",
  "createdAt": "2025-10-07T16:45:52.058Z",
  "highestBid": 55000,
  "bidCount": 3
}
```

**Возможные ошибки:**
- `400` - Некорректный идентификатор товара
- `404` - Товар не найден

### 5. Получение ставок на товар
**GET** `/api/items/:id/bids`

Возвращает все ставки на конкретный товар, отсортированные по дате (новые первые).

**Ответ:**
```json
[
  {
    "id": 1,
    "amount": 55000,
    "userId": 2,
    "username": "buyer1",
    "createdAt": "2025-10-07T17:00:00.000Z"
  },
  {
    "id": 2,
    "amount": 52000,
    "userId": 3,
    "username": "buyer2",
    "createdAt": "2025-10-07T16:55:00.000Z"
  }
]
```

### 6. Статистика платформы
**GET** `/api/stats`

Возвращает общую статистику платформы.

**Ответ:**
```json
{
  "totalItems": 15,
  "totalUsers": 8,
  "totalBids": 42,
  "activeItems": 12,
  "totalValue": 750000,
  "averageItemPrice": 25000
}
```

---

## Защищенные эндпоинты (требуют JWT токен)

### 1. Получение информации о текущем пользователе
**GET** `/api/auth/me`

**Заголовки:**
```
Authorization: Bearer <your-jwt-token>
```

**Ответ:**
```json
{
  "id": 1,
  "username": "testuser",
  "email": "test@example.com",
  "createdAt": "2025-10-07T16:22:34.688Z"
}
```

### 2. Создание товара
**POST** `/api/items`

**Заголовки:**
```
Authorization: Bearer <your-jwt-token>
```

**Тело запроса:**
```json
{
  "title": "iPhone 14",
  "description": "Новый iPhone 14 в идеальном состоянии, все аксессуары в комплекте",
  "price": 80000,
  "imageUrl": "https://example.com/iphone.jpg"
}
```

**Ответ (успех):**
```json
{
  "id": 5,
  "title": "iPhone 14",
  "description": "Новый iPhone 14 в идеальном состоянии, все аксессуары в комплекте",
  "price": 80000,
  "imageUrl": "https://example.com/iphone.jpg",
  "userId": 1,
  "username": "testuser",
  "status": "active",
  "highestBid": null,
  "bidCount": 0,
  "createdAt": "2025-10-07T18:00:00.000Z"
}
```

**Возможные ошибки:**
- `400` - Не указано название товара или описание
- `400` - Не указана цена или цена <= 0
- `400` - Название слишком длинное (> 100 символов)
- `400` - Описание слишком длинное (> 1000 символов)
- `401` - Не указан токен аутентификации
- `403` - Недействительный токен

### 3. Удаление товара
**DELETE** `/api/items/:id`

Удаляет товар. Можно удалить только свой товар и только если на него нет ставок.

**Заголовки:**
```
Authorization: Bearer <your-jwt-token>
```

**Ответ (успех):**
```json
{
  "success": true,
  "message": "Item deleted"
}
```

**Возможные ошибки:**
- `403` - Нет прав на удаление этого товара
- `404` - Товар не найден
- `400` - Нельзя удалить товар, на который уже есть ставки

### 4. Создание ставки на товар
**POST** `/api/items/:id/bids`

Создает ставку на товар. Ставка должна быть выше текущей максимальной ставки или начальной цены.

**Заголовки:**
```
Authorization: Bearer <your-jwt-token>
```

**Тело запроса:**
```json
{
  "amount": 85000
}
```

**Ответ (успех):**
```json
{
  "id": 10,
  "itemId": 5,
  "userId": 2,
  "username": "buyer1",
  "amount": 85000,
  "createdAt": "2025-10-07T18:30:00.000Z"
}
```

**Возможные ошибки:**
- `400` - Не указана сумма ставки или сумма <= 0
- `400` - Ставка должна быть выше текущей максимальной ставки
- `400` - Нельзя делать ставку на свой товар
- `400` - Товар не доступен для торгов
- `404` - Товар не найден

### 5. Получение моих ставок
**GET** `/api/bids/my`

Возвращает все ставки текущего пользователя.

**Заголовки:**
```
Authorization: Bearer <your-jwt-token>
```

**Ответ:**
```json
[
  {
    "id": 10,
    "amount": 85000,
    "itemId": 5,
    "itemTitle": "iPhone 14",
    "createdAt": "2025-10-07T18:30:00.000Z",
    "isWinning": true
  },
  {
    "id": 8,
    "amount": 45000,
    "itemId": 3,
    "itemTitle": "Macbook Air",
    "createdAt": "2025-10-07T17:15:00.000Z",
    "isWinning": false
  }
]
```

---

## Структура данных

### Пользователь (User)
```json
{
  "id": 1,
  "username": "testuser",
  "email": "test@example.com",
  "password": "hashed_password",
  "createdAt": "2025-10-07T16:22:34.688Z"
}
```

### Товар (Item)
```json
{
  "id": 1,
  "title": "Название товара",
  "description": "Описание товара",
  "price": 50000,
  "imageUrl": "https://example.com/image.jpg",
  "userId": 1,
  "username": "seller",
  "status": "active",
  "highestBid": 55000,
  "bidCount": 3,
  "createdAt": "2025-10-07T16:45:52.058Z"
}
```

### Ставка (Bid)
```json
{
  "id": 1,
  "itemId": 1,
  "userId": 2,
  "username": "buyer",
  "amount": 55000,
  "createdAt": "2025-10-07T17:00:00.000Z"
}
```

---

## Коды ошибок

- `200` - Успешный запрос
- `201` - Ресурс создан
- `400` - Неверный запрос (некорректные данные)
- `401` - Не авторизован (требуется токен)
- `403` - Доступ запрещен (недействительный токен или нет прав)
- `404` - Ресурс не найден
- `409` - Конфликт (например, пользователь уже существует)
- `500` - Внутренняя ошибка сервера

---

## Примеры использования

### Полный цикл работы с API:

1. **Регистрация:**
```bash
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "seller1", "password": "password123", "email": "seller1@test.com"}'
```

2. **Создание товара:**
```bash
curl -X POST http://localhost:3001/api/items \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -d '{
    "title": "Игровая клавиатура",
    "description": "Механическая клавиатура с RGB подсветкой",
    "price": 5000,
    "imageUrl": "https://example.com/keyboard.jpg"
  }'
```

3. **Создание ставки:**
```bash
curl -X POST http://localhost:3001/api/items/1/bids \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer BUYER_TOKEN_HERE" \
  -d '{"amount": 5500}'
```

4. **Получение всех товаров:**
```bash
curl -X GET http://localhost:3001/api/items
```

5. **Получение одного товара:**
```bash
curl -X GET http://localhost:3001/api/items/1
```

# Как сдавать

- Создайте форк репозитория в организации 41ISP с названием webdev-6-вашафамилия
- Используя ветку wip сделайте задание
- Зафиксируйте изменения в вашем репозитории
- Когда документ будет готов - создайте пул реквест из ветки wip (вашей) на ветку main (тоже вашу) и укажите меня (ktkv419) как reviewer

Не мержите сами коммит, это сделаю я после проверки задания
