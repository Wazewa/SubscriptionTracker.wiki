# Архитектура и API

**Frontend: Таисия Тонких · Полина Петрова. Обновлено 09.12.2026.**

[Приёмка](Приёмка) · [Фронтенд](07-Фронтенд)

## Состав приложения

**Пользователь → React/TypeScript → nginx /api → Spring Boot → PostgreSQL.** Backend также обращается к почтовому сервису; локально письма принимает Mailpit.

Vite собирает frontend, nginx отдаёт страницы и проксирует запросы. Доступ к данным и проверку владельца записи выполняет backend. JWT текущей вкладки хранится в sessionStorage. SMTP-паролей и прямого доступа к базе в frontend нет.

[Архитектура команды](06-Архитектура) · [Контракт API](05-API) · [Docker Compose](https://github.com/Wazewa/SubscriptionTracker/blob/master/docker-compose.yml)

## Подключённые операции

| Назначение | Запросы frontend |
| --- | --- |
| Регистрация и вход | POST /api/auth/register, POST /api/auth/login, POST /api/auth/vk |
| Профиль и смена пароля | GET /api/auth/me, PATCH /api/auth/change-password |
| Подписки и категории | GET /api/categories; GET /api/subscriptions/me; POST /api/subscriptions; PUT и DELETE /api/subscriptions/{id} |
| Аналитика расходов | GET /api/dashboard/summary?month=YYYY-MM, /api/dashboard/categories?month=YYYY-MM, /api/dashboard/upcoming |
| Уведомления и оплата | GET /api/notifications; POST /api/subscriptions/{id}/confirm-payment |
| Восстановление пароля | POST /api/auth/forgot-password; POST /api/auth/reset-password/validate; POST /api/auth/reset-password |

Закрытые операции используют Bearer-сессию. Регистрация, вход и восстановление доступны без неё. Ошибки сервера показываются сообщением с возможностью повторить действие; повторная отправка во время запроса блокируется. Устаревшие ответы после ухода со страницы игнорируются.

## Контракт восстановления пароля

| Операция | Тело | Результат |
| --- | --- | --- |
| Запрос письма | {email} | 202 — запрос принят; 400 — неверный ввод; 429 — лимит. |
| Проверка ссылки | {token} | 204 — ссылка действительна; 400 — недействительна; 429 — лимит. Проверка не расходует токен. |
| Новый пароль | {token,newPassword} | 204 — пароль изменён, переход ко входу. Подтверждение пароля проверяется в форме. |

Ответ 202 не подтверждает доставку письма: отправка выполняется отдельно на backend. Сервер не отправляет письмо для неизвестного аккаунта или аккаунта без пароля. Пароль и токен восстановления приложением не сохраняются в браузерные хранилища и не логируются.

## Запуск

[README](https://github.com/Wazewa/SubscriptionTracker/blob/master/README.md) и [.env.example](https://github.com/Wazewa/SubscriptionTracker/blob/master/.env.example) содержат настройки запуска. Из корня подготовленного проекта: docker compose up -d --build.

- Приложение: http://localhost:3000 .
- Локальный Swagger: http://localhost:8080/swagger-ui/index.html при опубликованном порте backend.
- Локальные письма: http://localhost:8025 .

Публичный Swagger и версию серверного API перед финальной проверкой указывает backend-лид. Доработки frontend №123, №155 и №156 ещё не опубликованы; их зависимости перечислены в [Релизе](Приемка-Релиз).
