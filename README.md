### Hexlet tests and linter status:
[![Actions Status](https://github.com/dezzorden/ai-for-developers-project-386/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/dezzorden/ai-for-developers-project-386/actions)

# Запись на звонок

API-контракт упрощенного сервиса бронирования встреч по мотивам Cal.com.

**Опубликованное приложение:** https://call-booking-4t4v.onrender.com

- Доменная модель и сценарии: [`docs/domain.md`](docs/domain.md)
- Проверка покрытия сценариев: [`docs/api-coverage.md`](docs/api-coverage.md)
- Задача агенту-разработчику: [`docs/agent-task.md`](docs/agent-task.md)
- TypeSpec-спецификация: [`main.tsp`](main.tsp)

Проверка и генерация OpenAPI:

```bash
npm install
npm run typespec:compile
```

Сгенерированный OpenAPI-файл появится в `tsp-output/openapi/openapi.yaml`.

## UI

Frontend находится в отдельном пакете [`frontend`](frontend) и реализован на React, TypeScript, Vite и Mantine. Типы API генерируются из OpenAPI-контракта при каждой сборке.

Установка зависимостей:

```bash
npm install
npm --prefix frontend install
```

По умолчанию frontend подключается к NestJS на `http://127.0.0.1:3000`. Запустите backend и frontend в отдельных терминалах:

```bash
npm run backend:dev
npm run frontend:dev
```

Frontend доступен на `http://localhost:5173`.

Для разработки с Prism вместо NestJS запустите:

```bash
npm run mock
npm run frontend:dev:mock
```

Prism доступен на `http://127.0.0.1:4010`.

Чтобы подключить отдельно запущенный backend, создайте `frontend/.env.local`:

```env
VITE_API_URL=http://127.0.0.1:3000
```

Backend должен реализовывать `main.tsp` и разрешать CORS для адреса frontend. Production-сборка UI выполняется командой `npm run frontend:build`.

## Backend

Backend находится в отдельном пакете [`backend`](backend) и реализован на NestJS. Типы событий и бронирования хранятся в памяти и сбрасываются при перезапуске. По умолчанию API работает на `http://localhost:3000`.

```bash
npm --prefix backend install
npm run backend:dev
```

Для работы frontend с NestJS создайте `frontend/.env.local`:

```env
VITE_API_URL=http://localhost:3000
```

После изменения переменной перезапустите Vite. Доступные настройки backend:

- `PORT` — порт API, по умолчанию `3000`;
- `FRONTEND_ORIGIN` — разрешенные CORS origins через запятую, по умолчанию `http://localhost:5173,http://127.0.0.1:5173`.

Проверки и сборка:

```bash
npm run backend:test
npm run backend:build
```

## Docker

Корневой `Dockerfile` собирает TypeSpec-контракт, frontend и backend в единый production-образ. NestJS раздает SPA и API с одного порта.

```bash
docker build -t call-booking .
docker run --rm -e PORT=8080 -p 8080:8080 call-booking
```

После запуска приложение доступно на `http://localhost:8080`. Контейнер всегда слушает порт из переменной `PORT`.

## Интеграционные тесты

Playwright проверяет полный путь бронирования, обработку занятого слота и создание типа события владельцем. Сценарии описаны в [`docs/integration-scenarios.md`](docs/integration-scenarios.md).

```bash
npx playwright install chromium
npm run e2e
```

Если сервисы не запущены, Playwright поднимет NestJS и Vite автоматически. Локальные процессы на портах `3000` и `5173` будут переиспользованы.

Workflow `.github/workflows/integration.yml` запускает TypeSpec, backend-тесты, frontend-сборку и Playwright при pull request и push в `main`.

## Релизы

Коммиты должны соответствовать Conventional Commits из [`CONTRIBUTING.md`](CONTRIBUTING.md). После push в `main` workflow `.github/workflows/release-please.yml` создает или обновляет release-PR с новой версией и `CHANGELOG.md`.
