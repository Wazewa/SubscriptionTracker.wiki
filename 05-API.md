> 🗂 Раздел: **API (Backend)** · [Архитектура](06-Архитектура) · [Фронтенд](07-Фронтенд) · [Тестирование](08-Тестирование) · [← На главную](Home)

# Backend — описание API и состояния

## Общая картина

**Backend** — серверная часть системы учёта подписок. Отвечает за **хранение данных**, **аутентификацию**, **бизнес-логику** и **REST API**.

## Архитектура

**Spring Boot 4** + **Java 25** + **PostgreSQL 18**. **Монорепозиторий.**

**Структура — feature-based:**

```text
app/
├── auth/         — регистрация, логин, JWT, VK ID OAuth, смена пароля
├── user/         — entity User и UserIdentity, репозитории, исключения
├── config/       — SecurityConfig, OpenApiConfig
├── security/     — JwtAuthenticationFilter, CurrentUserService
├── exception/    — GlobalExceptionHandler
├── category/     — справочник категорий
├── subscription/ — CRUD подписок
├── dashboard/    — агрегация для дашборда (сводка, категории, списания)
└── dto/response/ — общие DTO (ApiError)
```

**Технологии:**

- Spring Boot 4 — веб, DI, конфигурация
- Spring Security — аутентификация, CORS
- Spring Data JPA + Hibernate — работа с БД
- PostgreSQL 18 — реляционная СУБД
- Flyway — миграции схемы
- JWT (HS512) — генерация и валидация JWT с поддержкой инвалидации через token_version
- BCrypt — хеширование паролей
- springdoc-openapi — Swagger
- MapStruct, Lombok — генерация кода
- Testcontainers — интеграционные тесты с реальной БД
- GitHub Actions — CI пайплайн (сборка, тесты, линтеры)
- Docker (multi-stage, Alpine) — упаковка
- Docker Compose — запуск с postgres
- Nginx — обслуживание Frontend и проксирование API-запросов к Backend
- GitHub Actions — автоматизация CI/CD
- Cloud.ru Artifact Registry — хранение Docker-образов
- Cloud.ru Container Apps — production-развёртывание Backend и Frontend.

## Реализованные эндпоинты

| Метод | Путь | Описание | Auth |
| --- | --- | --- | --- |
| POST | /api/auth/register | Регистрация | Публичный |
| POST | /api/auth/login | Логин (JWT) | Публичный |
| GET | /api/auth/me | Профиль по токену | Bearer |
| GET | /health | Healthcheck | Публичный |
| PATCH | /api/auth/change-password | Изменение пароля | Bearer |
| GET | /api/categories | Категории | Bearer |
| GET | /api/subscriptions/me | Мои подписки | Bearer |
| POST | /api/subscriptions/ | Добавить подписку | Bearer |
| PUT | /api/subscriptions/{id} | Изменить подписку | Bearer |
| DELETE | /api/subscriptions/{id} | Удалить подписку | Bearer |
| GET | /api/dashboard/summary | Сводка расходов за месяц | Bearer |
| GET | /api/dashboard/categories | Расходы по категориям | Bearer |
| GET | /api/dashboard/upcoming | Ближайшие списания | Bearer |

## Формат ошибок

Все ошибки — в едином формате:

```json
{
"timestamp": "2026-10-07T09:21:16Z",
"status": 400,
"message": "Email is required"
}
```

## Интеграция с frontend

Контракт API согласован, интеграция работает.

**Аутентификация:** JWT (HS512). Access-токен живёт 15 минут (JWT_ACCESS_TTL=900). Передаётся в заголовке Authorization: Bearer. На фронте хранится в sessionStorage под ключом subscription-tracker.token.

```json
{
"sub": "user@example.com",
"userId": 1,
"iat": 1759825276,
"exp": 1759826176
}
```

**VK ID (OAuth 2.0):** Поддерживается вход через VK ID (Authorization Code Flow с PKCE). Идентификаторы внешних провайдеров хранятся в отдельной таблице user_identities. Если у VK-пользователя нет email или он занят, генерируется синтетический email вида vk_{id}@vk.local.

## База данных

PostgreSQL 18. В production используется облачная БД Neon. В локальной среде PostgreSQL запускается через Docker Compose.

Миграции Flyway в backend/src/main/resources/db/migration/.

Таблицы:

- users — пользователи: id, email (UNIQUE), password_hash, base_currency, status, token_version, registered_at, updated_at.
- user_identities — связи пользователей с внешними провайдерами аутентификации.
- categories — справочник категорий: id, name_category, description_category.
- subscriptions — подписки: id, user_id (FK), category_id (FK), name, amount (CHECK > 0), currency, period, period_days, next_payment_date, created_at, updated_at, status.
- notifications — уведомления: id, subscription_id (FK), user_id (FK), type, scheduled_at, sent_at, status, error_message.

Связи:

- subscriptions.user_id → users (ON DELETE CASCADE).
- subscriptions.category_id → categories (ON DELETE RESTRICT).
- notifications.subscription_id → subscriptions (ON DELETE CASCADE).

## CI/CD

Для автоматической проверки, сборки и публикации Backend используются GitHub Actions.

Backend CI запускается при push в master, а также при создании или обновлении Pull Request. Выполняет:

1. Получение исходного кода.
2. Настройка JDK 25 (Temurin) и кэша Maven.
3. Настройка доступа к Docker для Testcontainers.
4. Выполнение `mvn clean verify` в каталоге backend.
5. Проверка сборки Docker-образа.

Backend CD запускается автоматически после успешного Backend CI, если исходным событием был push в master. Выполняет:

1. Получение исходного кода проверенного коммита.
2. Авторизация в Cloud.ru Artifact Registry.
3. Настройка Docker Buildx.
4. Сборка Backend Docker-образа.
5. Публикация образа в Artifact Registry.

Для Docker-образа используются два тега:

- `latest` — последняя опубликованная версия;
- SHA коммита — идентификатор конкретной версии исходного кода.

Отдельные линтеры и сканеры безопасности в текущем CI не настроены.

## Production-развёртывание

Backend развёрнут в Cloud.ru Container Apps.

- Docker-образы хранятся в Cloud.ru Artifact Registry.

Для приложения настроен Auto Deployment с отслеживанием тега latest.

После публикации нового образа Cloud.ru автоматически создаёт новую ревизию приложения.

Подключение к Neon PostgreSQL выполняется через переменные окружения.

Production-настройки, включая параметры подключения к БД, JWT и CORS, задаются через переменные окружения.

Проверка работоспособности приложения выполняется через публичный endpoint /health.

## Состояние:

Готово:

- Структура проекта по фичам
- Spring Security + JWT (HS512) + CORS
- Регистрация, логин, /me, смена пароля с инвалидацией JWT
- Интеграция с VK ID (OAuth 2.0 + PKCE)
- Полный CRUD подписок (создание, чтение, обновление, удаление) с проверкой владельца
- Справочник категорий
- Модуль Dashboard: расчет месячных эквивалентов для всех типов периодов (WEEKLY, MONTHLY, YEARLY, CUSTOM), группировка по категориям с порогом, расчет ближайших списаний
- Сквозное логирование (INFO для бизнес-событий, WARN для отказов, ERROR для 500-х)
- Обработка ошибок валидации параметров (ConstraintViolationException) → возврат 400 Bad Request
- Flyway-миграции (5 таблиц)
- Полная OpenAPI (Swagger) документация
- Unit-тесты бизнес-логики (SubscriptionServiceTest, DashboardServiceTest)
- Интеграционные тесты (Auth, VK, Dashboard, Subscriptions) с использованием Testcontainers
- Настроен CI (GitHub Actions): сборка, запуск, тесты, линтеры
- GlobalExceptionHandler + ApiError
- Docker Compose (postgres + backend + frontend)
- Production-база данных PostgreSQL 18 в Neon.
- Production-развёртывание Backend в Cloud.ru Container Apps.
- Автоматизация CI/CD через GitHub Actions.
- Автоматическая сборка и публикация Docker-образов в Cloud.ru Artifact Registry.
- Автоматическое обновление ревизий Backend через Cloud.ru Auto Deployment.
- Настроенный production healthcheck /health.
- Интеграция с production Frontend через Nginx и CORS.
