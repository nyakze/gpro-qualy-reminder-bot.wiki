# Разработка

## Архитектура

Бот использует Aiogram 3.x с фоновым процессом проверки уведомлений:

### Компоненты

**Главный процесс:**
- Обработчики Telegram бота и API опрос
- Маршрутизация команд и коллбэков
- Управление состояниями FSM для онбординга
- Middleware для автообновления профиля пользователя

**Цикл проверки (фоновая задача):**
- Мониторинг времени гонок и отправка уведомлений
- Адаптивные интервалы проверки на основе близости гонки
- Получение и кэширование данных о погоде
- Восстановление после ошибок и логика повторных попыток

**FSM (Конечный автомат):**
- Хранение состояний в памяти (Redis не требуется)
- Обработка процесса онбординга (язык → группа → часовой пояс)
- Очистка состояния после завершения процесса

### Ключевые модули

```
bot.py                  → Главная точка входа приложения
config.py               → Конфигурация окружения и валидация
i18n_setup.py           → Настройка интернационализации с Fluent
utils.py                → Общие утилитарные функции

gpro_calendar.py        → Интеграция с API GPRO и управление календарем
  → Получает календарь гонок, данные офиса и погоду
  → Кэширует данные в JSON файлы
  → Обрабатывает аутентификацию API и восстановление после ошибок

timezone_utils.py       → Конвертация часовых поясов и нечеткий поиск
  → Поддерживает названия городов, аббревиатуры и UTC смещения
  → Обрабатывает автоматический переход на летнее время
  → Использует метаданные часовых поясов Geoapify

infra/                  → Инфраструктурные компоненты
  └── __init__.py
  └── runner.py         → Проверка уведомлений с восстановлением
  └── signals.py        → Обработчики сигналов для корректного завершения
  └── logging.py        → Структурированное логирование (консоль + JSON)

middleware/             → Middleware Aiogram
  └── user_profile.py   → Автообновление профиля пользователя при взаимодействиях
  └── rate_limit.py     → Ограничение частоты с прогрессивными штрафами
  └── rate_limit.py     → Ограничение частоты с прогрессивными штрафами

handlers/               → Обработчики команд и коллбэков
  └── __init__.py       → Настройка роутера и импорты модулей
  └── commands.py       → Пользовательские команды (/start, /status, /calendar, /next, /settings)
  └── admin_commands.py → Админские команды (/update, /users, /weather, /updatetz и т.д.)
  └── onboarding.py     → Процесс онбординга новых пользователей
  └── states.py         → Состояния FSM для онбординга
  └── callbacks/        → Обработчики коллбэк-запросов
      └── __init__.py
      └── main_menu.py      → Взаимодействия главного меню
      └── notifications.py  → Управление предпочтениями уведомлений
      └── race_status.py    → Взаимодействия статуса гонки и погоды
      └── settings.py       → Управление настройками

notifications/          → Система уведомлений
  └── __init__.py       → Экспорты главного модуля
  └── checker.py        → Главный цикл проверки уведомлений
  └── history.py        → Управление историей уведомлений
  └── timing.py         → Интервалы проверок и утилиты времени
  └── validation.py     → Валидация ввода для пользовательских уведомлений
  └── users/           → Управление данными пользователей
  └── checks/          → Отдельные функции проверки уведомлений
  └── senders/         → Функции отправки уведомлений
  └── utils/           → Утилиты уведомлений

locales/                → i18n переводы (12 языков)
  └── gb/              → English (GB)
  └── ru/              → Русский
  └── br/              → Бразильский португальский
  └── it/              → Итальянский
  └── es/              → Испанский
  └── fr/              → Французский
  └── nl/              → Нидерландский
  └── bg/              → Болгарский
  └── cz/              → Чешский
  └── in/              → Хинди
  └── ua/              → Украинский
  └── pt/              → Португальский

tests/                 → Тестовый набор Pytest (217 тестов)
  └── conftest.py      → Общие фикстуры и конфигурация
  └── test_calendar.py  → Тесты парсинга календаря и обработки API
  └── test_timezone_utils.py → Тесты часовых поясов и обработки перехода на летнее время
  └── test_timing.py   → Тесты расчета времени уведомлений
  └── test_utils.py    → Тесты утилитарных функций
  └── test_validation.py → Тесты валидации ввода
```

### Поток данных

```
GPRO API → gpro_calendar.py → race_calendar (в памяти)
                                    ↓
                           gpro_calendar.json (кэш)

Telegram → Handlers → Middleware → FSM/Database
                                    ↓
                           users_data.json (персистентность)

Checker Loop → Sender → Bot API → Уведомления
```

## Интеграция с API

Бот использует бэкенд API GPRO для получения данных календаря, офиса и практики:

### GPRO Calendar API

Получает данные календаря гонок, включая даты гонок, информацию о трассах и время закрытия квалификации.

```http
GET https://gpro.net/gb/backend/api/v2/Calendar
Authorization: YOUR_GPRO_API_TOKEN
```

**Формат ответа:**

См.: https://api.gpro.net/#tag/Season/operation/GetCalendar

**Использование в коде:**
```python
from gpro_calendar import fetch_calendar_from_api

calendar_data = await fetch_calendar_from_api()
```

### GPRO Office API

Используется для обнаружения, когда открывается квалификация (запускается после завершения гонки).

```http
GET https://gpro.net/gb/backend/api/v2/office
Authorization: YOUR_GPRO_API_TOKEN
```

**Формат ответа:**

См.: https://api.gpro.net/#tag/Manager-Resources/operation/Office

**Использование в коде:**
```python
from gpro_calendar import fetch_office_from_api

office_data = await fetch_office_from_api()
# Проверить, открыта ли квалификация для текущей гонки
```

### GPRO Practice API

Получает данные прогноза погоды для предстоящей гонки.

```http
GET https://gpro.net/gb/backend/api/v2/Practice
Authorization: YOUR_GPRO_API_TOKEN
```

**Формат ответа:**

См.: https://api.gpro.net/#tag/Race-Preparation/operation/GetPracticeQ1

**Использование в коде:**
```python
from gpro_calendar import fetch_weather_from_api

weather_data = await fetch_weather_from_api(race_id)
if weather_data:
    # Сохранить в race_calendar для последующего использования
    race_calendar[race_id]["weather"] = weather_data
```

### GPRO RaceReplay API

Проверяет, была ли рассчитана гонка и доступен ли повтор (критично для финала сезона).

```http
GET https://gpro.net/gb/backend/api/v2/RaceReplay
Authorization: YOUR_GPRO_API_TOKEN
```

**Формат ответа:**

См.: https://api.gpro.net/#tag/Race/operation/GetRaceReplay

**Использование в коде:**
```python
from gpro_calendar import check_race_replay_api

race_is_calculated = await check_race_replay_api(race_id)
if race_is_calculated:
    # Повтор гонки теперь доступен
```

### Кэширование

- **Данные календаря**: Кэшируются в `gpro_calendar.json` и `next_season_calendar.json`
- **Данные погоды**: Кэшируются в памяти в словаре `race_calendar`
- **Инвалидация кэша**: Вручную через команды `/update` и `/updatetz`

### Конфигурация токена API

Требуется в файле `.env`:
```env
GPRO_API_TOKEN=your_token_here
```

Получите ваш токен на: https://app.gpro.net/apiaccess

## Добавление функций

### Добавить новую команду

1. Откройте `handlers/commands.py`
2. Создайте обработчик с декоратором:
```python
@router.message(Command("mycommand"))
async def cmd_mycommand(message: Message, state: FSMContext, i18n: I18nContext):
    await state.clear()
    # Ваша логика здесь
    await message.answer("Response message", parse_mode="HTML")
```
3. Роутер уже зарегистрирован в `bot.py`

### Добавить новый обработчик коллбэков

1. Откройте `handlers/callbacks.py`
2. Создайте обработчик с фильтром:
```python
@router.callback_query(F.data.startswith("myprefix_"))
async def callback_myaction(callback_query: CallbackQuery, state: FSMContext, i18n: I18nContext):
    await callback_query.answer()
    # Ваша логика здесь
    await callback_query.message.edit_text("Updated message")
```

### Добавить новый тип уведомления

1. Обновите `notifications/checker.py`:
   - Добавьте логику времени, когда запускать
   - Добавьте в цикл проверок

2. Обновите `notifications/sender.py`:
   - Создайте функцию форматирования сообщения
   - Добавьте логику отправки

3. Обновите `locales/*/messages.ftl`:
   - Добавьте ключи перевода для текста уведомления

### Добавить новую опцию настроек

1. Откройте `handlers/callbacks/settings.py`
2. Добавьте кнопку в клавиатуру настроек
3. Создайте обработчик коллбэка
4. Обновите схему данных пользователя, если необходимо

## Руководства по стилю кода

### Импорты
```python
# Стандартная библиотека
import logging
from datetime import datetime

# Сторонние
from aiogram.types import Message
from aiogram_i18n import I18nContext

# Локальные
from gpro_calendar import race_calendar
from handlers import router
```

### Типизация
```python
def format_user_link(user_id: int, username: str | None, first_name: str | None) -> str:
    ...

async def cmd_status(message: Message, bot, state: FSMContext, i18n: I18nContext) -> None:
    ...
```

### Обработка ошибок
```python
try:
    result = await some_api_call()
except SpecificError as e:
    logger.error(f"API error: {e}")
    await message.answer("Error message")
```

### Логирование
```python
# Структурированное логирование
log_structured(logging.INFO, "notification sent", user_id=user_id, race_id=race_id)

# Простое логирование
logger.info(f"User {user_id} registered")
logger.error(f"Failed to send notification: {e}")
```

## Тестирование

Проект включает комплексный набор тестов pytest с **311 тестами**, покрывающими все основные функции.

### Организация тестов

```
tests/
├── conftest.py              # Фикстуры pytest и конфигурация
├── test_calendar.py         # Календарь и обработка API (30+ тестов)
├── test_timezone_utils.py  # Часовые пояса и переход на летнее время (30+ тестов)
├── test_timing.py          # Расчеты времени уведомлений (20+ тестов)
├── test_utils.py           # Утилитарные функции (35+ тестов)
└── test_validation.py       # Валидация ввода (35+ тестов)
```

### Покрытие тестами

| Модуль | Тесты | Покрытие |
|--------|-------|----------|
| `gpro_calendar.py` | 30+ | Парсинг дат, конвертация времени гонок, сериализация календаря, переходы сезонов |
| `timezone_utils.py` | 30+ | Валидация часовых поясов, переходы на летнее время, парсинг UTC смещения, нечеткий поиск |
| `notifications/timing.py` | 20+ | Интервалы проверок, время проверок API, время календаря гонок |
| `utils.py` | 35+ | Форматирование стран/флагов, отображение групп, маппинг языков, сериализация данных пользователя |
| `notifications/validation.py` | 35+ | Валидация групп, парсинг ввода времени, валидация пользовательских уведомлений |
| `test_history.py` | 15+ | История уведомлений, дедупликация, 30-дневное хранение |
| `test_quali_checks.py` | 25+ | Проверки уведомлений квалификации |
| `test_race_checks.py` | 25+ | Проверки статуса и повторов гонок |
| `test_user_notifications.py` | 25+ | Предпочтения пользовательских уведомлений и отправка |

### Запуск тестов

```bash
# Запустить все тесты
python -m pytest tests/ -v

# Запустить один файл тестов
python -m pytest tests/test_timezone_utils.py -v

# Запустить один класс тестов
python -m pytest tests/test_validation.py::TestGroupValidation -v

# Запустить один тест
python -m pytest tests/test_validation.py::TestGroupValidation::test_valid_elite_group -v

# Запустить с покрытием
python -m pytest tests/ --cov=.

# Запустить в фоне и следить
python -m pytest tests/ -v --tb=short
```

### Тестовые фикстуры

`conftest.py` предоставляет общие фикстуры:

- `sample_race_calendar` — Мок календаря гонок с 2 гонками
- `sample_user_data` — Мок данных пользователя с 2 пользователями
- `mock_api_response_races` — Мок ответа API GPRO
- `summer_datetime` / `winter_datetime` — Datetime для тестирования перехода на летнее время
- `mock_timezone_search_index` — Мок индекса поиска часовых поясов
- `mock_i18n` — Мок контекста i18n

### Категории тестов

#### Тесты календаря (`test_calendar.py`)
- Парсинг дат (стандартный, ISO, названия месяцев, порядковые, плейсхолдеры)
- Конвертация времени гонок (CET/CEST в UTC)
- Парсинг ответа API календаря
- Логика перехода сезонов
- JSON сериализация

#### Тесты часовых поясов (`test_timezone_utils.py`)
- Валидация названий часовых поясов
- Обработка перехода на летнее время (Северное/Южное полушарие)
- Парсинг UTC смещения (положительное, отрицательное, полчаса)
- Нечеткий поиск часовых поясов (названия городов, аббревиатуры, переведенные названия)
- Конвертация часового пояса пользователя

#### Тесты времени (`test_timing.py`)
- Нормальные/быстрые интервалы проверок
- Константы времени проверок API
- Форматирование времени до квалификации
- Функции времени календаря гонок

#### Тесты утилит (`test_utils.py`)
- Конвертация кода страны в эмодзи флага
- Форматирование флага названия трассы
- Форматирование отображения группы
- Маппинг кодов языков
- Сериализация данных пользователя
- Форматирование DateTime

#### Тесты валидации (`test_validation.py`)
- Валидация групп (Elite, Master, Pro, Amateur, Rookie с диапазонами номеров)
- Парсинг ввода времени (часы, минуты, дни, комбинированный, русский, португальский, испанский форматы)
- Валидация пользовательского времени уведомления

### Написание новых тестов

```python
"""Тесты для нового модуля"""

import pytest
import sys
import os

sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__))))

class TestNewFeature:
    """Тестовый класс для новой функции"""

    def test_feature_behavior(self):
        """Тест специфического поведения"""
        from module import function

        result = function(input)
        assert result == expected
```

### Ручное тестирование

```bash
# Запустить бота в подробном режиме
python bot.py -v

# Тест уведомления (только админ)
/weather

# Тест обновления календаря (только админ)
/update
```

### Тестирование времени уведомлений

```bash
# Проверить активность проверки
tail -f gpro_bot.log | grep "check\|notification"

# Принудительный тест конкретной гонки
# Отредактируйте gpro_calendar.json, чтобы установить тестовое время
# Перезапустите бот, чтобы загрузить изменения
```

### Тестирование поиска часовых поясов

```python
# В Python REPL
from timezone_utils import search_timezone
search_timezone("london")
search_timezone("UTC+3")
search_timezone("EST")
```

## Отладка

### Просмотр данных пользователя
```bash
# Просмотр конкретного пользователя
cat users_data.json | jq 'to_entries | .[] | select(.key == "USER_ID")'

# Просмотр всех пользователей
cat users_data.json | jq '. | length'
cat users_data.json | jq 'keys'

# Подсчет по часовым поясам
cat users_data.json | jq '. | group_by(.timezone) | map({tz: .[0].timezone, count: length})'
```

### Просмотр данных календаря
```bash
# Просмотр всех гонок
cat gpro_calendar.json | jq

# Просмотр конкретной гонки
cat gpro_calendar.json | jq '."1"'

# Просмотр гонки с погодой
cat gpro_calendar.json | jq '."1" | .weather'
```

### Проверка истории уведомлений
```bash
# Просмотр истории уведомлений (если сохранена)
cat notify_history.json | jq
```

## Распространенные паттерны

### Создание inline-клавиатуры
```python
keyboard = InlineKeyboardMarkup(
    inline_keyboard=[
        [InlineKeyboardButton(text="Option 1", callback_data="opt1")],
        [InlineKeyboardButton(text="Option 2", callback_data="opt2")],
    ]
)
await message.answer("Choose:", reply_markup=keyboard)
```

### Отправка уведомления пользователю
```python
from notifications import send_quali_notification
await send_quali_notification(bot, user_id, race_id, race_data, "48h", i18n)
```

### Получение данных пользователя
```python
from notifications import get_user_status
status, was_new = get_user_status(user_id)
```

### Обновление данных пользователя
```python
from notifications import save_users_data, users_data
users_data[user_id]["setting"] = value
save_users_data()
```

### Форматирование времени гонки
```python
from utils import format_race_time
local_time = format_race_time(race_data["quali_close"], user_timezone)
```

## Примечания по развертыванию

### Переменные окружения
Обязательные переменные `.env`:
- `TELEGRAM_BOT_TOKEN` — От @botfather
- `GPRO_API_TOKEN` — От https://app.gpro.net/apiaccess
- `ADMIN_USER_ID` — Ваш Telegram ID (через запятую для нескольких)

### Сервис Systemd
См. Руководство по self-hosting для конфигурации сервиса systemd.

### Ротация логов
Настройки в `infra/logging.py`:
- `LOG_MAX_BYTES = 1 * 1024 * 1024` (1 МБ на файл)
- `LOG_BACKUP_COUNT = 5` (5 ротирующих файлов)

### Redis не требуется
Бот использует in-memory хранилище FSM. Установка Redis не требуется.

## Участие в проекте

1. Следуйте руководствам по стилю кода (используйте `black` и `ruff`)
2. Добавляйте типизацию к новым функциям
3. Логируйте соответственно (INFO для нормальных операций, ERROR для сбоев)
4. Тщательно тестируйте изменения
5. Обновляйте переводы при изменениях UI
