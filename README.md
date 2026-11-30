# HR Mini App

Telegram Mini App для учёта рабочего времени сотрудников (интерфейс на узбекском языке).
Работает в связке с ботом `@hr_boshqaruv_bot` и отдельным backend API (FastAPI-подобный, авторизация через `Authorization: tma <initData>`).

## Роли и экраны

| Роль | Вкладки |
| --- | --- |
| **Ishchi** (сотрудник) | Bugun (приход/уход/обед по GPS), Tarix (60 дней), Ta'til (заявки на отпуск), Profil |
| **Admin** | Мониторинг за день, сотрудники (создание, инвайт-код, KPI, индивидуальный график), отпуска, Excel-отчёт, правка посещаемости, должности, графики |
| **Superadmin** | Дашборд, все вкладки админа + филиалы (координаты и радиус), админы, настройки уведомлений |

## Запуск

Это один статический файл `index.html` — его можно разместить на любом статическом хостинге (GitHub Pages, Cloudflare Pages) и указать URL в BotFather как Web App.

Адрес API задаётся так (до подключения `index.html`):

```html
<script>window.HRBOT_API_URL = "https://your-api.example.com";</script>
```

Если переменная не задана, используется адрес по умолчанию из кода (временный туннель `trycloudflare.com`, который меняется при каждом перезапуске).

## Используемые endpoint'ы

- `GET /api/me`, `GET /api/lookup/{branches|positions|schedules}`
- `/api/attendance/*` — today, history, checkin (lat/lon/accuracy), checkout, lunch_out, lunch_in
- `/api/leave`, `/api/leave/my`
- `/api/admin/*` — monitoring, workers (+ kpi, invite, custom_schedule), leaves/review, report, attendance (+ edit)
- `/api/superadmin/*` — stats, branches, positions, schedules, admins, settings

## Безопасность фронтенда

Все данные с сервера (имена, причины отпуска, заметки, названия филиалов) экранируются функцией `esc()` перед вставкой в HTML, а аргументы в `onclick` передаются через `jsArg()`. При добавлении новых экранов используйте эти функции.
