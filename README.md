### Привет! Я Егор - QA Engineer 👋

Занимаюсь ручным тестированим (Web, REST API, БД, кэш и инфраструктура). Развиваю собственный тестовый стенд с микросервисной архитектурой, провожу локализацию дефектов и документирую артефакты тестирования.

---

#### 🛠 Стек и инструменты
* **API & Трафик:** REST API, HTTP/HTTPS, JSON, Swagger (OpenAPI), Postman, Chrome DevTools, Charles Proxy
* **Базы данных и Кэш:** PostgreSQL (SQL: `SELECT`, `JOIN`, `GROUP BY`, проверка целостности данных), DBeaver, Redis, Redis Insight
* **Инфраструктура и ОС:** Linux (CLI, SSH, systemd, cron), Docker, Docker Compose, Nginx, Tailscale
* **Тест-дизайн и документация:** Чек-листы, баг-репорты, техники тест-дизайна (BVA, классы эквивалентности), Git, Markdown

---

#### ⚔️ Главный пет-проект: [QA Arena (v1.3.0)](https://github.com/Desfegold/qa-arena)
Интерактивный тестовый стенд в стиле RPG для отработки полного цикла тестирования связки **Frontend → Backend API → PostgreSQL → Redis**:
* **Стек стенда:** Python (FastAPI), PostgreSQL, Redis, Nginx, Docker Compose.
* **Что реализовано и протестировано:**
  * Регистрация и JWT-авторизация пользователей, управление персонажами и слотами экипировки.
  * Поиск и закрытие уязвимостей бизнес-логики (IDOR при доступе к чужим сущностям, валидация граничных значений `422` vs `400`, каскадная очистка БД и кэша сессий в Redis при удалении).
  * Сквозные проверки в DevTools (Network, Local Storage), DBeaver и Redis Insight.

---

#### 📫 Связаться со мной
* **Telegram:** `@ego_law`
