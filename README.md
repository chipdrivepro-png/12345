# DropTime v3 — Paywall + Game

Эта версия добавляет **страницу платного входа** перед игрой:
- Кнопка «Купить доступ» (дальше подключается Telegram Payments: openInvoice с createInvoiceLink).
- «Активировать код» (демо-валидация: `VIP-XXXX` → 30 дней, `DEMO` → 24 часа).
- «Демо 10 секунд» — вход без сохранения доступа.
- После успешной оплаты/кода доступ хранится локально (`droptime_access_until`).

## Подключение реальной оплаты в Telegram
1. В @BotFather подключи провайдера (`/setpaymentprovider`).
2. На сервере (или через прямой API) вызывай `createInvoiceLink`:
   - `title`, `description`, `payload`, `currency`, `prices`.
3. Подставь ссылку в параметр `invoice` веб‑приложения, либо передавай её из бота и вызывай `Telegram.WebApp.openInvoice(link)`.
4. По статусу `paid` выдай доступ (`grantAccess(30)`).

## Деплой
1. Залей `index.html` в GitHub Pages.
2. В BotFather: `/setmenubutton` → Web App → вставь URL.
3. Запуск: `https://t.me/<BOT_USERNAME>?startapp`.
