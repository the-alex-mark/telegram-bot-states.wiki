Реализует состояния бота для мессенджера «**Telegram**».

<br>

## Установка

```bash
composer require the_alex_mark/telegram-bot-states
```

<br>

Публикация ресурсов:
```bash

# Миграции
php artisan vendor:publish --provider="ProgLib\Telegram\Providers\TelegramStatesServiceProvider" --tag="migrations"

# Файлы локализации
php artisan vendor:publish --provider="ProgLib\Telegram\Providers\TelegramStatesServiceProvider" --tag="translations"
```