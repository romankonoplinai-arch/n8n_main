# Telegram Bot - Railway Deployment

## Быстрый деплой в один клик

### Шаг 1: Подготовка
1. Зарегистрируйтесь на [Railway.app](https://railway.app)
2. Подключите свой GitHub аккаунт

### Шаг 2: Создание репозитория
1. Создайте новый репозиторий на GitHub
2. Загрузите туда все файлы проекта:
   - `server.js`
   - `package.json`
   - `railway.json`
   - `.nvmrc`

### Шаг 3: Деплой на Railway
1. Откройте [Railway Dashboard](https://railway.app/dashboard)
2. Нажмите "New Project"
3. Выберите "Deploy from GitHub repo"
4. Выберите ваш репозиторий
5. Railway автоматически определит Node.js проект

### Шаг 4: Добавление переменных окружения
В настройках проекта на Railway добавьте переменные:
- `TELEGRAM_BOT_TOKEN` - ваш токен от @BotFather
- `ADMIN_USER_ID` - ваш Telegram ID (можно получить от @userinfobot)

### Шаг 5: Получение URL
1. После деплоя Railway автоматически создаст публичный URL
2. Скопируйте его (например: `https://your-app.up.railway.app`)

### Шаг 6: Настройка вебхука
Выполните в браузере или через curl:
```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://your-app.up.railway.app/webhook
```

Замените:
- `<YOUR_BOT_TOKEN>` на ваш токен
- `your-app.up.railway.app` на ваш URL от Railway

## Готово! 🎉

Бот работает на Railway с автоматическими обновлениями при пуше в GitHub.

## Полезные команды

### Проверка статуса вебхука
```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getWebhookInfo
```

### Удаление вебхука (если нужно)
```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/deleteWebhook
```

## Мониторинг
- Логи доступны в Railway Dashboard
- Автоматический перезапуск при сбоях
- Бесплатный план: 500 часов в месяц

## Переменные окружения
- `TELEGRAM_BOT_TOKEN` - обязательно
- `ADMIN_USER_ID` - обязательно
- `PORT` - устанавливается автоматически Railway
