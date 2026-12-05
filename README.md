# Web Studio — витрина услуг и шаблонные лендинги

Статический проект без сборщиков (чистый HTML, CSS и Vanilla JS). Готов к деплою на GitHub Pages, Vercel или любой хостинг.

## Структура

- `index.html` — главная витрина фриланс-услуг и кейсов
- `demos/lapa/index.html` — живое демо водного парка «Лапа»
- `demos/altai-chalet/index.html` — шаблонный лендинг для баз отдыха Горного Алтая с калькулятором бронирования и интеграцией Telegram Bot API

## Локальный просмотр

Запустите встроенный HTTP-сервер из папки `web-studio`:

```bash
python3 -m http.server 8080
```

После этого откройте в браузере `http://localhost:8080`.

## Настройка отправки заявок в Telegram

В `index.html` и `demos/altai-chalet/index.html` внизу в `<script>` находится объект `TG_CONFIG`:

```js
var TG_CONFIG = {
  botToken: '', // токен бота от @BotFather
  chatId: '',   // ID чата или группы, куда слать заявки
  fallbackTelegram: 'maksimtitov', // username без @ для резервного перехода
  phone: '+79000000000'
};
```

- Если `botToken` и `chatId` заполнены, форма отправляет `POST https://api.telegram.org/bot<TOKEN>/sendMessage` через `fetch`.
- Если поля пустые (демо-режим), скрипт копирует текст заявки в буфер обмена и открывает резервный переход в Telegram / звонок.

> **Важно для продакшена:** не храните реальный `botToken` в публичном клиентском JS на реальных заказах с критичной безопасностью — для клиентского продакшена лучше проксировать отправку через бесплатный Cloudflare Worker / Google Apps Script / небольшой backend. Для быстрого MVP и демо прямой вызов подходит отлично.
