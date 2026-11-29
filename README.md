## Дамир Дамбинов — Fullstack-разработчик

**Node.js · NestJS · React · TypeScript · Go** — почти 5 лет коммерческой разработки, из них 3,5 года в финтехе.

Делал CRM для банковских гарантий, страхования и лизинга: больше **55 000 заявок**, интеграции со **Сбером, Ингосстрахом, МТС Банком и Т-Банком**. Люблю задачи на стыке с чужими системами: очереди, повторы, лимиты запросов, вебхуки, — и довожу сервисы до продакшена сам.

Каждый день работаю с ИИ-агентами (Claude Code, Codex): архитектура и контракты — мои, агенты пишут части, я ревьюю и тестирую.

### Проекты

| Проект | Что это | Стек |
|---|---|---|
| [geo-atlas](https://github.com/Nastoiker/FMfcgzQjgzlQXkTsHKKFhzGkHFcVSBrS) | Аналитический кабинет для компаний с филиалами: метрики, отзывы, выгрузка CSV. Запуск одной командой, C4-схемы, ADR | NestJS, React, PostgreSQL, MUI, Docker |
| [construction-crm-test](https://github.com/Nastoiker/construction-crm-test) · [демо](https://nastoiker.github.io/construction-crm-test/) | Мини-CRM «объекты и задачи» с ролями; права на уровне БД (RLS), e2e и security-тесты, CI | React, Supabase, TanStack Query, Playwright |
| [flowing-delivery](https://github.com/Nastoiker/flowing-delivery) | Сервис доставки еды: оформление заказа через сагу и транзакции, загрузка файлов в S3, health-пробы; деплой в Kubernetes (kind локально, k3s на сервере) через GitHub Actions | NestJS, React, PostgreSQL, RabbitMQ, Kubernetes |
| [flowing-short](https://github.com/Nastoiker/flowing-short) | Сервис коротких видео: лента, авторы, события через Kafka | Next.js, NestJS, Prisma, Kafka, Docker Compose |

### Из рабочих задач (код закрытый)
- **Сервис обмена с AmoCRM** — NestJS + NATS + BullMQ, общий ограничитель частоты на Redis: лимит 7 запросов/с держится при нескольких копиях сервиса.
- **ГОСТ-прокси для API Ингосстраха** — Nginx + OpenSSL GOST и клиентские сертификаты, которые Node.js не поддерживает.
- **Приём вебхуков банков** — Fastify: сразу 200, событие в очередь, обработка отдельно с повторами.
- **Сервис поддоменов на Go** — очередь задач в PostgreSQL с блокировками, проверка DNS, автоматический TLS.

### Стек
`TypeScript` `Node.js` `NestJS` `Fastify` `React` `Next.js` `React Query` `Go` `PostgreSQL` `Redis` `BullMQ` `NATS` `Kafka` `RabbitMQ` `Prisma` `TypeORM` `Jest` `Playwright` `Docker` `Kubernetes` `Nginx` `GitLab CI/CD`

### Связаться
Telegram: [@DensyIT](https://t.me/DensyIT) · Открыт к удалённой работе, Москва/Санкт-Петербург — с переездом.
