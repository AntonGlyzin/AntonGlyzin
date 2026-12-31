# Антон Глызин

**Python Backend Developer · интеграции · PostgreSQL · автор open-source-библиотек**

Разрабатываю серверные Python-сервисы и интеграции с оборудованием, оптимизирую тяжёлые SQL-запросы и разбираю production-инциденты. С февраля 2023 года работаю с корпоративной системой безопасности ESM (СКУД, видеоаналитика, инциденты, пропуска).

В open-source самостоятельно проектирую инфраструктурные библиотеки: SQL-билдер без ORM **CORMless**, отказоустойчивую ZeroMQ-шину **Mail Pigeon** и микрофреймворк для обучения AI-агентов **Neuro Evolution**. Также развиваю практический курс **AI Engineering** о локальных LLM, RAG и агентах.

---

## Стек

- **Backend:** Python 3, Asyncio, Multiprocessing, Django/DRF, FastAPI, REST API, WebSockets
- **Базы данных:** PostgreSQL, SQL, Redis, SQLAlchemy, Alembic
- **Интеграции:** ZeroMQ / JSON-RPC, ONVIF, Zabbix, Wireshark
- **Инфраструктура:** Docker / Docker Compose, Linux, Git, GitLab CI, Apache, Nginx
- **Качество:** pytest / unittest, code review, регрессионные тесты
- **Дополнительно:** JavaScript, Vue.js, Django Channels, Wagtail CMS, C++/Qt, PyTorch, Gymnasium
- **AI/LLM:** локальный инференс (llama.cpp, Vulkan), LangChain, FAISS, BM25, sentence-transformers, FastAPI, Docker
- **ИИ в разработке:** OpenCode, агентные пайплайны, декомпозиция задач, тесты и ревью изменений

---

## Open-source проекты

### CORMless — объектный построитель SQL-запросов без ORM

Библиотека для построения сложных SQL-запросов в объектном стиле без описания моделей. Подходит для задач, где классический ORM избыточен, но писать сырой SQL неудобно и небезопасно.

- объектное представление `SELECT`, `JOIN`, `WHERE`, `GROUP BY`, `HAVING` и SQL-функций;
- синхронный и асинхронный API, поддержка PostgreSQL и SQLite;
- кеширование in-memory и в Redis с инвалидацией по тегам таблиц;
- параметризованные запросы для защиты от SQL-инъекций.

**Стек:** `Python 3.9+`, `asyncio`, `asyncpg`, `psycopg2`, `aiosqlite`, `redis`.

[Документация](https://query-tables.readthedocs.io/ru/latest/) · [Репозиторий](https://github.com/AntonGlyzin/query_tables) · [PyPI](https://pypi.org/project/query-tables/)

### Mail Pigeon — отказоустойчивая ZeroMQ-шина

Асинхронная клиент-серверная библиотека для обмена сообщениями между сервисами через ZeroMQ. При обрыве связи сообщения накапливаются в файловой очереди и отправляются после восстановления соединения.

- доставка at-least-once: подтверждения получения и повторная отправка из очереди;
- автоматический failover сервера переадресации;
- CurveZMQ для аутентификации канала и опциональная HMAC-аутентификация сообщений;
- файловая очередь на стороне клиента.

**Стек:** `Python 3.9+`, `PyZMQ`, `asyncio`, `cryptography`, `anyio`.

[Документация](https://mail-pigeon.readthedocs.io/ru/stable/) · [Репозиторий](https://github.com/AntonGlyzin/mail_pigeon) · [PyPI](https://pypi.org/project/mail-pigeon/)

### Neuro Evolution — микрофреймворк для обучения AI-агентов

Микрофреймворк для обучения агентов в средах Gymnasium с помощью нейроэволюции — сочетания генетического алгоритма и нейронных сетей. Проект о проектировании многопроцессного desktop-приложения с неблокирующим интерфейсом.

- собственный диспетчер подпроцессов-сервисов (`Frontend`, `Backend`, `CPU-bound tasks`) и асинхронная очередь задач;
- динамическая регистрация окружений Gymnasium;
- UI на wxPython не блокируется во время обучения;
- сборка Windows-приложения через PyInstaller и GitHub Actions.

**Стек:** `Python 3.11`, `PyTorch`, `Gymnasium`, `DEAP`, `wxPython`, `Multiprocessing`.

[Документация](https://antonglyzin.github.io/neuro_evolution/) · [Репозиторий](https://github.com/AntonGlyzin/neuro_evolution) · [Релизы](https://github.com/AntonGlyzin/neuro_evolution/releases)

### AI Engineering — практический курс по локальным LLM

Курс и набор запускаемых примеров: от локального инференса LLM до агентного RAG-сервиса. Модель работает на видеокарте через llama.cpp/Vulkan, без облака и API-ключей.

- урок 00 по подготовке окружения: установка, запуск `llama-server`, `check_env.py`;
- базовый и продвинутый RAG: чанкинг, эмбеддинги, FAISS, гибридный поиск BM25 + вектор, реранкинг и оценка качества;
- управление параметрами LLM и логированием; агенты с function calling и ReAct-циклом;
- деплой на FastAPI и в Docker с метриками; оптимизация: квантование, LoRA/QLoRA, A/B-сравнение;
- финальный проект: агентный RAG-сервис с ответами по документам.

**Стек:** `Python 3.10+`, `llama.cpp (Vulkan)`, `Qwen2.5-3B`, `LangChain`, `FAISS`, `BM25`, `sentence-transformers`, `FastAPI`, `Docker`.

[Репозиторий](https://github.com/AntonGlyzin/ai-engineering) · [Программа и быстрый старт](https://github.com/AntonGlyzin/ai-engineering#-быстрый-старт)

### manager_services — веб-консоль управления сервисами с RAG и AI-агентом

Локальный «менеджер сервисов»: единая веб-консоль на FastAPI для наблюдения за сервисами, сбора их логов и разбора инцидентов с помощью RAG и LLM-агента.

- три режима сервисов: `managed` (процесс запускает консоль), `external` (health-check по URL) и `push` (heartbeat и логи от сервиса через `manager_client.py`);
- сбор логов без правки кода: `sitecustomize.py` через `PYTHONPATH` превращает plain-text stdout/stderr в JSONL;
- RAG-конвейер: чанкинг → эмбеддинги e5 → гибридный поиск (BM25 + вектор, RRF) → cross-encoder-реранкинг → оценка на golden set; модели работают локально на CPU;
- AI Worker: очередь инцидентов в SQLite с claim/lease/fencing, агентный цикл с инструментами (логи, RAG, статус, перезапуск); LLM — OpenCode Go, DeepSeek API или локальный `llama-server`;
- веб-консоль: дашборд процессов и логов, CRUD сервисов, плагины, фоновые задачи, настройки, SQLAdmin, `/health`, `/ready`, `/metrics`, `/stats`;
- наблюдаемость и эксплуатация: Sentry, Prometheus, Telegram-уведомления, авто-инциденты, аудит действий, защита Host/Origin/токеном, Docker и сборка Windows exe (PyInstaller).

**Стек:** `Python`, `FastAPI`, `SQLAlchemy 2.0`, `SQLite`, `Alembic`, `Jinja2`, `sentence-transformers`, `FAISS`, `BM25`, `Docker`.

[Репозиторий](https://github.com/AntonGlyzin/manager_services) · [Документация](https://github.com/AntonGlyzin/manager_services/tree/main/docs)

---

## Другие проекты

| Проект | Описание | Стек |
| --- | --- | --- |
| [Puzzle](https://github.com/AntonGlyzin/puzzle-chats) ([frontend](https://github.com/AntonGlyzin/portfolio-puzzle)) | Full-stack платформа для разработчиков: портфолио, блог, чат и уведомления в реальном времени. | Django/DRF, Django Channels, PostgreSQL, Vue 3 |
| [FastShop](https://github.com/AntonGlyzin/back_fastshop) | Экспериментальный гибрид FastAPI (API для покупателей) и Django Admin (управление) в одном приложении. | FastAPI, Django, PostgreSQL, SQLAlchemy, Docker |
| [Sportsite](https://github.com/AntonGlyzin/wagtail-sportsite) | Лендинг с блогом на Wagtail CMS: StreamField, мультиязычность, комментарии, Firebase Storage. | Django, Wagtail CMS, PostgreSQL, Docker |
| [MyShopBot](https://github.com/AntonGlyzin/myshopbot) | Магазин в Telegram: каталог, корзина, оформление заказов; управление диалогом через FSM. | Python, pyTelegramBotAPI, SQLAlchemy, Alembic, SQLite |

---

## Как я работаю

В коммерческой разработке прохожу путь от анализа проблемы и поиска узкого места до согласования решения с архитектором, реализации и проверки на реальном сценарии. При отсутствии стендов отлаживаю интеграции по логам и сетевым дампам Wireshark. В open-source самостоятельно проектирую API, протоколы и внутреннюю архитектуру библиотек.

Использую ИИ-агентов как инструмент, а не замену инженерному контролю: правила проекта, декомпозиция задач, тесты и ревью изменений.

Мой процесс работы с ИИ-агентами оформлен в публичной обезличенной конфигурации [**opencode-pipeline**](https://github.com/AntonGlyzin/opencode-pipeline) (10 агентов, 5 команд, 8 навыков): оркестратор ведёт стадии и журнал задачи, но сам не правит код; «готово» подтверждается свежим выводом тестов и линтера; права агентов ограничены предохранителями.

---

## Контакты

- **Email:** [tosha.glyzin@mail.ru](mailto:tosha.glyzin@mail.ru)
- **Telegram:** [@tosha_glyzin](https://t.me/tosha_glyzin)
- **Хабр:** [habr.com/ru/users/Antony_Glyzin](https://habr.com/ru/users/Antony_Glyzin/)
- **VK:** [vk.com/tosha.glyzin](https://vk.com/tosha.glyzin)
