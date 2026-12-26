# Yongo — Веб-платформа студии разработки с CMS и CRM

> **English Summary:** Full-stack business website, CMS, and lightweight CRM built with **Next.js 16 (App Router + Server Actions), React 19, TypeScript, Tailwind CSS v4, Drizzle ORM, and SQLite**. Includes public service/portfolio pages, lead & order intake forms, and a protected owner dashboard.

Современный сайт-витрина веб-разработчика с собственной встроенной CMS/CRM-панелью управления услугами, заявками, заказами, страницами и доступом.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-SQLite-C5F74F)

## Демо и скриншоты

![Yongo Demo](docs/screenshots/demo.gif)

| Главная страница | Админ-панель (CMS + CRM) |
| :---: | :---: |
| ![Главная](docs/screenshots/desktop-home.png) | ![Админка](docs/screenshots/desktop-dashboard.png) |

| Каталог услуг | Форма обсуждения задачи |
| :---: | :---: |
| ![Услуги](docs/screenshots/desktop-services.png) | ![Заказ](docs/screenshots/desktop-order.png) |

| Мобильная версия |
| :---: |
| ![Мобильная](docs/screenshots/mobile-home.png) |

## Ключевые возможности
- Тёмный неоновый интерфейс с адаптивной вёрсткой, кастомными шрифтами (`Unbounded`, `Manrope`) и SEO (`sitemap.ts`, `robots.ts`).
- Публичные разделы: главная, каталог услуг, кейсы, блог, форма брифа/заказа.
- Защищённая консоль владельца `/dashboard`: управление услугами, заявками, заказами, страницами, задачами (Todo), блогом и инвайт-ссылками.
- Хранение данных в SQLite (`better-sqlite3` + `drizzle-orm`), скрипты резервного копирования (`backup-sqlite.mjs`) и SMTP-уведомления (Nodemailer).
- Встроенные smoke- и security-тесты.

## Архитектура

```mermaid
flowchart TB
  Browser[Клиент · Desktop / Mobile] --> Next[Next.js 16 App Router]
  Next --> Public[Публичный сайт · /, /services, /work, /order]
  Next --> Admin[Админка · /dashboard]
  Public --> Actions[Server Actions + Zod Validation]
  Admin --> Actions
  Actions --> Drizzle[Drizzle ORM]
  Drizzle --> DB[(SQLite · better-sqlite3)]
  Actions -.-> Mail[Nodemailer · опционально]
```

## Локальный запуск

```bash
cp .env.example .env.local
# Укажите OWNER_EMAIL, OWNER_PASSWORD (от 12 символов) и SITE_URL=http://localhost:3000

yarn install
yarn dev
```

После запуска:
- Публичный сайт: `http://localhost:3000`
- Админ-панель: `http://localhost:3000/dashboard/login`

## Статус
Готов к продакшн-развёртыванию (Docker / Node.js), проверен локально.

---

## Подробная документация проекта

### Yongo

Публичный сайт разработчика: каталог услуг, заказ без оплаты, блог, CMS/CRM и закрытый брифинг для руководителей. Next.js 16, React 19, SQLite, тёмная glass-витрина.

План и ограничения: [`docs/development-plan.md`](docs/development-plan.md).

Подготовка к production, журнал исправлений, миграция и оставшиеся задачи: [`docs/production-security.md`](docs/production-security.md).

## Локально

Нужны Node 22 и Yarn 4 (`corepack enable`).

```bash
cp .env.example .env.local
# смените OWNER_EMAIL и OWNER_PASSWORD (12–256 символов)
yarn
yarn dev
```

Откройте [http://localhost:3000](http://localhost:3000). Админка: `/dashboard/login`.

```bash
yarn lint
yarn test:security
yarn build
yarn backup
```

`yarn backup` создаёт снимок SQLite и `storage/` в `data/backups/`, проверяет БД и хранит 7 завершённых снимков. На VPS настройте ежедневный запуск и зашифрованную копию вне сервера. Восстановление описано в production-инструкции.

Пароль существующего владельца меняется через `yarn owner:password owner@example.com` (скрытый ввод, отзыв всех сессий), а не изменением `.env.local`. Bootstrap из env выполняется только при пустой таблице users.

## Почта

Заявка и заказ сначала пишутся в SQLite. Письмо владельцу — побочный эффект.

Если `SMTP_HOST` пустой, в логе будет `SMTP не настроен, запись уже в БД.` Запись не теряется.

## Docker / VPS

Это файловая SQLite-база. Нужен сервер с диском, не serverless.

```bash
mkdir -p data storage
sudo chown 1001:1001 data storage
cp .env.example .env.local
# SITE_URL=https://ваш-домен
# OWNER_PASSWORD — не example-значение
docker compose up --build -d
```

Порт 3000 доступен только на loopback. Настройте HTTPS через reverse proxy; примеры Nginx находятся в `deploy/nginx/`. После настройки приватного proxy, перезаписывающего `X-Real-IP`, установите `TRUST_PROXY=1`. Cookie `Secure` включается при `NODE_ENV=production`.

Manrope и Unbounded поставляются локальными Fontsource-пакетами: сборка и браузер не запрашивают Google Fonts.

Неиспользованные приглашения действуют 7 дней; принятый доступ — до отзыва. Uploads черновиков/архивов не выдаются анониму, закрытых черновиков — менеджеру. При смене канала public/internal вложения нужно загрузить заново.

## Postgres позже

DAL уже отделён (`src/data/*`). Смена драйвера Drizzle на `postgres` не требует новой CMS. Пока локально и на одном VPS достаточно SQLite + бэкап файла.

## Чего нет в этой версии

Онлайн-оплата, кабинет клиента, Nest.js и отдельный редактор кейсов в CMS.

## Портфолио

Три кейса доступны на `/work/[slug]`. Тексты, добавление скриншотов и безопасное обновление существующих шаблонов описаны в [`docs/portfolio.md`](docs/portfolio.md).
