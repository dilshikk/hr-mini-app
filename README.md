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

Проект состоит из двух статических файлов: `index.html` и `config.js`. Их можно разместить на любом статическом хостинге (GitHub Pages, Cloudflare Pages) и указать URL в BotFather как Web App.

## Адрес сервера (базы данных приходов и уходов)

Адрес backend API задаётся **только** в `config.js`:

```js
window.HRBOT_API_URL = "https://your-api.example.com";
```

- Когда меняется туннель `trycloudflare.com` (при каждом перезапуске), правьте одну строку в `config.js` — `index.html` трогать не нужно.
- Слэш в конце адреса допустим, он убирается автоматически.
- Если адрес пустой, приложение покажет экран «Server manzili ko'rsatilmagan».
- Для постоянной работы рекомендуется именованный Cloudflare Tunnel или собственный домен вместо временного `trycloudflare.com`.

## Ошибки соединения

Если сервер недоступен (нет интернета, туннель выключен, ответ 502/503/504/530), при запуске показывается экран «Ulanish xatosi» с кнопкой **Qayta urinish** (повторить), вместо совета перезапустить бота через /start.

## Используемые endpoint'ы

- `GET /api/me`, `GET /api/lookup/{branches|positions|schedules}`
- `/api/attendance/*` — today, history, checkin (lat/lon/accuracy), checkout, lunch_out, lunch_in
- `/api/leave`, `/api/leave/my`
- `/api/admin/*` — monitoring, workers (+ kpi, invite, custom_schedule), leaves/review, report, attendance (+ edit)
- `/api/superadmin/*` — stats, branches, positions, schedules, admins, settings

## Безопасность фронтенда

Все данные с сервера (имена, причины отпуска, заметки, названия филиалов) экранируются функцией `esc()` перед вставкой в HTML, а аргументы в `onclick` передаются через `jsArg()`. При добавлении новых экранов используйте эти функции.
