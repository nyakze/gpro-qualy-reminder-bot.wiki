# Руководство по self-hosting

## Быстрый старт

```bash
git clone https://github.com/nyakze/gpro-qualy-reminder-bot.git
cd gpro-qualy-reminder-bot
python -m venv venv
source venv/bin/activate  # Linux/Mac
pip install -r requirements.txt
cp .env.example .env
# Отредактируйте .env с TELEGRAM_BOT_TOKEN, GPRO_API_TOKEN и ADMIN_USER_ID
python bot.py
```

## Технологический стек

- Python 3.12+ с Aiogram 3.x
- GPRO API (требуется аутентификация)
- `python-dotenv` для `TELEGRAM_BOT_TOKEN`
- `zoneinfo` (встроенный) для работы с часовыми поясами с автоматическим переходом на летнее время
- `rapidfuzz` для нечеткого поиска часовых поясов
- `asyncio` для параллельных уведомлений

## Конфигурация

**.env** (создайте из `.env.example`):
```env
TELEGRAM_BOT_TOKEN=your_bot_token_here # получите у @botfather
GPRO_API_TOKEN=your_gpro_api_token # получите здесь https://app.gpro.net/apiaccess
ADMIN_USER_ID=your_telegram_id # для использования админских команд
```

## Структура файлов

```
gpro-qualy-reminder-bot/
├── bot.py                      # Главная точка входа Aiogram бота
├── config.py                   # Конфигурация окружения
├── i18n_setup.py               # Настройка i18n middleware
├── utils.py                    # Общие утилиты (флаги, форматирование)
├── gpro_calendar.py            # Интеграция с API GPRO и кэширование
├── timezone_utils.py           # Конвертация часовых поясов и поиск
├── AGENTS.md                   # Документация архитектуры для помощи ИИ
├── infra/                      # Инфраструктура бота (логирование, сигналы, runner)
│   ├── __init__.py
│   ├── logging.py              # Настройка JSON-логирования
│   ├── signals.py              # Обработчики сигналов и корректного завершения
│   └── runner.py               # Проверка уведомлений с восстановлением
├── middleware/                 # Middleware Aiogram
│   ├── user_profile.py         # Автообновление профиля пользователя при взаимодействиях
│   └── rate_limit.py           # Ограничение частоты с прогрессивными штрафами
├── handlers/                   # Обработчики команд и коллбэков
│   ├── __init__.py            # Инициализация роутера
│   ├── commands.py            # Пользовательские команды (/start, /status, /calendar, /notify)
│   ├── admin_commands.py      # Админские команды (/update, /users, /weather и т.д.)
│   ├── callbacks.py           # Обработчики взаимодействий с кнопками
│   ├── states.py              # Обработчики состояний FSM
│   └── onboarding.py          # Процесс онбординга новых пользователей
├── notifications/              # Система уведомлений
│   ├── __init__.py            # Экспорты модуля
│   ├── user_data.py           # Персистентность данных пользователя
│   ├── validation.py          # Валидация пользовательских уведомлений
│   ├── sender.py              # Функции отправки уведомлений
│   ├── checker.py             # Главный цикл уведомлений
│   ├── history.py             # Управление историей уведомлений
│   ├── timing.py              # Интервалы проверок и утилиты времени
│   ├── users/                 # Управление данными пользователей
│   ├── checks/                # Отдельные функции проверки уведомлений
│   ├── senders/               # Функции отправки уведомлений
│   └── utils/                 # Утилиты уведомлений
├── locales/                    # i18n переводы (12 языков)
│   └── {gb,ru,br,it,es,fr,nl,bg,cz,in,ua,pt}/messages.ftl
├── requirements.txt            # Python зависимости
├── .env.example               # Переименуйте в .env и заполните свои данные
├── timezone-info.json         # Метаданные часовых поясов (автозагрузка)
├── users_data.json            # Настройки пользователей (автогенерация)
├── gpro_calendar.json         # Кэш календаря текущего сезона (автогенерация)
├── next_season_calendar.json  # Кэш календаря следующего сезона (автогенерация)
├── notify_history.json        # История уведомлений (автогенерация)
└── .gitignore                 # Правила git ignore
```

## Развертывание (Ubuntu/Systemd)

```bash
sudo tee /etc/systemd/system/gpro.service > /dev/null <<EOF
[Unit]
Description=GPRO Telegram Bot
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/gpro-qualy-reminder-bot
Environment=PATH=/home/ubuntu/gpro-qualy-reminder-bot/venv/bin
ExecStart=/home/ubuntu/gpro/venv/bin/python bot.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable gpro
sudo systemctl start gpro
sudo journalctl -u gpro -f --output=cat
```

## Разработка

### Настройка окружения

```bash
python -m venv venv
source venv/bin/activate
cp .env.example .env
pip install -r requirements.txt
```

### Запуск бота

```bash
# Запуск бота (главная точка входа)
python bot.py

# Запуск с отладочным логированием
python bot.py -v

# Остановка существующего процесса
pkill -f bot.py

# Проверка, запущен ли бот
pgrep -f bot.py
ps aux | grep bot.py

# Форматирование и линтинг
black .
ruff check --fix .

# Просмотр логов
tail -f gpro_bot.log
journalctl -u gpro -f --output=cat  # если развернуто
```

### Админские команды (в Telegram боте)

```bash
/update        # Обновить календарь
/update soft   # Мягкое обновление (сохранить статус квалификации пользователей)
/updatetz      # Обновить данные часовых поясов
/weather       # Получить погоду
/weather force # Принудительное обновление погоды
/users         # Список пользователей
/user USER_ID  # Просмотр деталей пользователя
/userstats     # Статистика пользователей
/deleteuser ID # Удалить пользователя
/welcomealert  # Переключить уведомления о новых пользователях
/backup        # Резервная копия настроек
```

### Тестовые команды

```bash
/notify        # Отправить тестовое уведомление (любой пользователь может использовать для тестирования)
```

**Примечание:** Проект включает 311 pytest тестов, покрывающих все основные функции.

## Файлы данных

Бот создает несколько JSON-файлов для хранения данных:

### `users_data.json`
Содержит все настройки и предпочтения пользователей:
- ID пользователя (ключ)
- Настройки языка (ui_lang, gpro_lang)
- Часовой пояс
- Номер группы
- Режим сайта (classic/app)
- Предпочтения уведомлений
- Пользовательское время уведомлений
- Активные отложенные напоминания
- Статус завершения квалификации

**Формат файла:**
```json
{
  "123456789": {
    "ui_lang": "gb",
    "gpro_lang": "pi",
    "timezone": "Europe/London",
    "group": "R42",
    "website_mode": "classic",
    "notifications": {
      "72h": true,
      "48h": true,
      "24h": true,
      "2h": true,
      "10min": true,
      "opens_soon": true,
      "quali_results": true,
      "race_replay": true,
      "race_live": true,
      "race_results": true,
      "new_season_reminder": true

    },
    "custom_notifications": [
      {"hours_before": 20, "enabled": true}
    ],
    "active_snoozes": {...},
    "completed_quali": 5
  }
   }
```

### `gpro_calendar.json`
Кэш календаря гонок текущего сезона:
- Данные гонок для всех 17 гонок
- Время закрытия квалификации
- Прогнозы погоды (когда доступны)
- Информация о трассах

**Формат файла:**
```json
{
 "1": {
    "quali_close": "2026-01-17T17:30:00",
    "track": "Barcelona GP (Spain)",
    "date": "2026-01-17T19:00:00",
    "group": "Pro",
    "weather": {
      "q1Weather": "Cloudy",
      "q1WeatherTransl": "Cloudy",
      "q1Temp": 44,
      "q1Hum": 71,
      "q2Weather": "Partially Cloudy",
      "q2WeatherTransl": "Partially cloudy",
      "q2Temp": 44,
      "q2Hum": 62,
      "raceQ1TempLow": 44,
      "raceQ1TempHigh": 49,
      "raceQ1HumLow": 61,
      "raceQ1HumHigh": 70,
      "raceQ1RainPLow": 0,
      "raceQ1RainPHigh": 0,
      "raceQ2TempLow": 45,
      "raceQ2TempHigh": 48,
      "raceQ2HumLow": 59,
      "raceQ2HumHigh": 66,
      "raceQ2RainPLow": 10,
      "raceQ2RainPHigh": 20,
      "raceQ3TempLow": 44,
      "raceQ3TempHigh": 48,
      "raceQ3HumLow": 56,
      "raceQ3HumHigh": 64,
      "raceQ3RainPLow": 0,
      "raceQ3RainPHigh": 0,
      "raceQ4TempLow": 43,
      "raceQ4TempHigh": 47,
      "raceQ4HumLow": 55,
      "raceQ4HumHigh": 62,
      "raceQ4RainPLow": 20,
      "raceQ4RainPHigh": 40
    }
}
```

### `next_season_calendar.json`
Календарь следующего сезона (когда опубликован GPRO) — тот же формат, что и `gpro_calendar.json`

### `timezone-info.json`
Метаданные часовых поясов для нечеткого поиска (загружены с Geoapify)
- Идентификаторы часовых поясов IANA
- Названия городов на нескольких языках
- Правила UTC смещения

**Примечание:** Этот файл должен быть зафиксирован в репозитории для офлайн-функциональности.

## Рекомендации по резервному копированию

Бот включает автоматическую двойную систему резервного копирования. Внутренние резервные копии можно отключить через `CLASSIC_BACKUP_ENABLED=false` в config.py для предотвращения избыточности, если вы используете внешние cron-резервные копии.

### Двойная система резервного копирования

Бот включает автоматическую двойную систему резервного копирования:
- **Telegram Backup**: Отправляет `users_data.json` админам, включившим его (воскресенье 2:00 UTC)
- **Классический Backup**: Создает локальные резервные файлы в папке `backup/` (четверг 2:00 UTC)

Обе резервные копии обрабатывают только `users_data.json` (другие файлы можно восстановить из API).

### Конфигурация резервного копирования

#### Telegram Backup (на админа)
Каждый админ может включать/выключать Telegram-резервные копии независимо через меню `/backup`:
- По умолчанию: ВЫКЛ для каждого админа
- Включить кнопкой "Telegram Backup: Enable" в меню `/backup`
- Резервная копия отправляется в воскресенье в 2:00 UTC включенным админам

#### Конфигурация классического резервного копирования
Отредактируйте `config.py`, чтобы изменить параметры резервного копирования:

| Параметр | По умолчанию | Описание |
|-----------|---------|-------------|
| `CLASSIC_BACKUP_ENABLED` | `true` | Включить/выключить классические резервные копии |
| `CLASSIC_BACKUP_DAY` | `3` (четверг) | День недели (0=понедельник, 6=воскресенье) или `None` для ежедневного |
| `BACKUP_HOUR` | `2` AM | Час дня в UTC (0-23) |
| `CLASSIC_BACKUP_RETENTION_COUNT` | `4` | Количество хранимых резервных копий |

Для ежедневного классического резервного копирования установите `CLASSIC_BACKUP_DAY=None` в вашем `.env` файле:
```bash
# В файле .env - для ЕЖЕДНЕВНЫХ классических резервных копий:
CLASSIC_BACKUP_DAY=None  # Запускать каждый день
# Или установить конкретный день: 0=понедельник, 1=вторник, ..., 6=воскресенье
```

Для ежедневных Telegram-резервных копий установите `TELEGRAM_BACKUP_DAY=None` в вашем `.env` файле:
```bash
# В файле .env:
TELEGRAM_BACKUP_DAY=None  # Ежедневные Telegram резервные копии
CLASSIC_BACKUP_ENABLED=true # Включить/выключить классическое резервное копирование
```

Примечание: И `CLASSIC_BACKUP_DAY`, и `TELEGRAM_BACKUP_DAY` можно установить в файле `.env`. Установите `None` для ежедневных резервных копий или 0-6 для конкретных дней.

### Внешние резервные копии на основе Cron (альтернатива)

Настройте cron для резервного копирования файлов данных вместо использования внутренних резервных копий:

```bash
# Резервное копирование каждый день в 2:00
0 2 * * * tar -czf /backups/gpro-bot-$(date +\%Y\%m\%d).tar.gz /home/ubuntu/gpro-qualy-reminder-bot/*.json
```

Для отключения внутренних резервных копий при использовании cron:
```bash
# Добавьте в файл .env:
CLASSIC_BACKUP_ENABLED=false
```

Это предотвращает избыточность с cron-резервными копиями.

### Ручное резервное копирование
```bash
# Резервное копирование всех файлов данных
cp users_data.json users_data.json.backup
cp gpro_calendar.json gpro_calendar.json.backup
cp next_season_calendar.json next_season_calendar.json.backup
```

### Облачное резервное копирование
Рассмотрите синхронизацию резервных файлов с облачным хранилищем:
- AWS S3 / Backblaze B2
- Google Drive / Dropbox
- Ваш сервер резервного копирования

## Устранение неполадок

### Бот не запускается

**Ошибка: `ModuleNotFoundError` или `ImportError`**
```bash
# Решение: Установить зависимости
source venv/bin/activate
pip install -r requirements.txt
```

**Ошибка: `TELEGRAM_BOT_TOKEN not found`**
```bash
# Решение: Создать файл .env
cp .env.example .env
# Отредактируйте .env с вашими токенами
nano .env
```

**Ошибка: Бот не отвечает**
```bash
# Проверить, запущен ли бот
ps aux | grep bot.py

# Проверить логи
tail -f gpro_bot.log

# Перезапустить бот
pkill -f bot.py
python bot.py
```

### Уведомления не отправляются

**Проверить, работает ли проверка уведомлений:**
```bash
# Искать активность проверки в логах
tail -f gpro_bot.log | grep -i "check\|notification"
```

**Проверить настройки уведомлений пользователя:**
```bash
# Проверить данные пользователя
cat users_data.json | jq 'to_entries | .[] | select(.key == "USER_ID")'
```

**Проверить календарь гонок:**
```bash
# Проверить, существуют ли данные календаря
cat gpro_calendar.json | jq '. | length'
```

### Погода не получается

**Тест получения погоды:**
```bash
# Отправить команду /weather в Telegram (только админ)
# Или проверить логи на ошибки погоды
tail -f gpro_bot.log | grep -i "weather"
```

**Проверить токен GPRO API:**
```bash
# Проверить файл .env
cat .env | grep GPRO_API_TOKEN
```

### Поиск часового пояса не работает

**Обновить данные часовых поясов:**
```bash
# Отправить команду /updatetz в Telegram (только админ)
# Или запустить вручную
python -c "from timezone_utils import download_timezone_data, load_timezone_search_index; import asyncio; asyncio.run(download_timezone_data()); load_timezone_search_index()"
```

### Высокое использование памяти

**Перезапустить бот:**
```bash
pkill -f bot.py
python bot.py
```

**Проверить количество пользователей:**
```bash
cat users_data.json | jq '. | length'
```

### Календарь гонок устарел

**Обновить календарь:**
```bash
# Отправить команду /update в Telegram (только админ)
# Или проверить, действителен ли API токен
curl -H "Authorization: YOUR_TOKEN" https://gpro.net/gb/backend/api/v2/Calendar
```

## Обновление календаря и данных часовых поясов

### Обновления календаря
```bash
# Через Telegram (рекомендуется)
/update          # Обновить календарь
/update soft     # Мягкое обновление (сохранить статус квалификации пользователей)
```

### Данные часовых поясов
```bash
# Через Telegram
/updatetz        # Загрузить и перестроить индекс поиска часовых поясов
```

### Ручные обновления
```python
# В Python REPL
import asyncio
from gpro_calendar import update_calendar
asyncio.run(update_calendar())

from timezone_utils import download_timezone_data, load_timezone_search_index
asyncio.run(download_timezone_data())
load_timezone_search_index()
```

## Мониторинг

### Скрипт проверки работоспособности
```bash
#!/bin/bash
# gpro-healthcheck.sh

# Проверить, запущен ли процесс бота
if pgrep -f "bot.py" > /dev/null; then
    echo "✅ Процесс бота запущен"
else
    echo "❌ Процесс бота НЕ запущен"
    exit 1
fi

# Проверить файл логов
if [ -f "gpro_bot.log" ]; then
    echo "✅ Файл логов существует"
    echo "📊 Размер лога: $(du -h gpro_bot.log | cut -f1)"
else
    echo "❌ Файл логов отсутствует"
fi

# Проверить файлы данных
for file in users_data.json gpro_calendar.json; do
    if [ -f "$file" ]; then
        echo "✅ $file существует ($(du -h $file | cut -f1))"
    else
        echo "❌ $file отсутствует"
    fi
done
```

### Просмотр недавней активности
```bash
# Недавние уведомления
tail -f gpro_bot.log | grep "notification sent"

# Новые пользователи
tail -f gpro_bot.log | grep "NEW user"

# Ошибки
tail -f gpro_bot.log | grep "\[ERR\]"
```

Бот использует двойное логирование:
- **Консоль**: Читаемый человеком цветной вывод с временными метками
- **Файл**: JSON формат для парсинга/анализа

### Ограничение частоты
Бот включает middleware для ограничения частоты для предотвращения ограничений Telegram API:
- Начальный уровень: 15 запросов в минуту
- После превышения: 10 запросов в минуту
- После второго нарушения: 5 запросов в минуту
- Состояние сохраняется в `users_data.json`

```bash
python bot.py           # INFO уровень и выше в консоли
python bot.py -v        # DEBUG уровень и выше в консоли
```

Пример вывода в консоль:
```
╔════════════════════════════════════════════════════════╗
║                 GPRO Bot - Starting...                 ║
╠════════════════════════════════════════════════════════╣
║           Users:   4 │ Races: 17 │ Admins:  2          ║
║            Timezones:598 │ i18n: 12 languages          ║
╚════════════════════════════════════════════════════════╝

📊 Log file: /home/ubuntu/gproa/gpro_bot.log (0.1 MB)
📊 Log rotation: 1 MB per file, 5 backups

[18:10:00] [INF] Starting GPRO Bot
[18:10:00] [WRN] Timezone search index not available
[18:10:00] [ERR] Failed to send notification to user 12345: timeout
```

Настройки ротации логов определены в `infra/logging.py`:
- `LOG_MAX_BYTES`: 1 MB
- `LOG_BACKUP_COUNT`: 5 файлов
