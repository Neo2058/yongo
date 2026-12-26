# Yongo — система удалённой отчётности между разработчиком и руководителями проектов

> **English Summary:** Remote reporting system between the developer and project managers, built with **Next.js 16 (App Router + Server Actions), React 19, TypeScript, Tailwind CSS v4, Drizzle ORM, and SQLite**. The owner invites managers with one-time links, publishes a closed work journal (stages, images, video and audio), and receives the tasks managers send from the briefing. The same app includes the public pages, service catalog, and lead and order forms.

Yongo — система удалённой отчётности между мной, разработчиком, и руководителями проектов. Я приглашаю руководителя одноразовой ссылкой, он задаёт пароль и входит в закрытый брифинг: читает рабочий журнал с этапами работ, схемами, видео и аудио и отправляет мне задачу. Задача попадает в todo панели владельца, где я веду её статус и могу начать из неё запись в журнал. Там же я управляю доступом руководителей, заявками и заказами с публичных форм.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-SQLite-C5F74F)

## Демо и скриншоты

![Yongo Demo](docs/screenshots/demo.gif)

| Главная страница | Панель владельца |
| :---: | :---: |
| ![Главная](docs/screenshots/desktop-home.png) | ![Админка](docs/screenshots/desktop-dashboard.png) |

| Каталог услуг | Форма обсуждения задачи |
| :---: | :---: |
| ![Услуги](docs/screenshots/desktop-services.png) | ![Заказ](docs/screenshots/desktop-order.png) |

| Мобильная версия |
| :---: |
| ![Мобильная](docs/screenshots/mobile-home.png) |

## Ключевые возможности
- **Приглашения и доступ.** Владелец создаёт для руководителя одноразовую ссылку, которая действует 7 дней. По ней руководитель задаёт пароль и дальше входит через `/gate`. Доступ действует до отзыва; при отзыве руководитель отключается, а его сессии закрываются. Неверный токен выглядит как 404.
- **Закрытый журнал.** Владелец публикует записи об этапах работ с изображениями, видео и аудио. Приглашённые руководители читают опубликованные записи в `/briefing`. Запись журнала можно начать из задачи руководителя: заголовок и текст подставляются автоматически.
- **Задачи от руководителей.** В брифинге руководитель отправляет задачу, и она появляется в todo владельца. Владелец видит автора, открывает задачу целиком, ставит статус «новая», «в работе» или «выполнена», архивирует выполненные и удаляет архивные.
- **Роли.** Владелец работает в `/dashboard`. Руководитель видит только брифинг: админка для него отвечает 404.
- **Заявки и заказы.** Формы `/contact` и `/order` сохраняют обращения в базу. Владелец меняет их статусы и архивирует завершённые. Оплаты нет.
- **Публичные страницы.** Главная, каталог услуг, кейсы и блог. Владелец редактирует блог, страницы `/work` и `/about` и услуги из той же панели.
- Тёмный адаптивный интерфейс, локальные шрифты (`Unbounded`, `Manrope`) и SEO (`sitemap.ts`, `robots.ts`).
- Хранение данных в SQLite (`better-sqlite3` + `drizzle-orm`), резервное копирование (`backup-sqlite.mjs`) и необязательные SMTP-уведомления (Nodemailer).
- Встроенные smoke- и security-тесты.

## Архитектура

```mermaid
flowchart TB
  Visitor[Посетитель · публичные страницы и формы] --> Next[Next.js 16 App Router]
  Manager[Руководитель проекта · приглашение, /gate, /briefing] --> Next
  Owner[Разработчик · владелец] --> Next
  Next --> Public[Публичный сайт · /, /services, /work, /order]
  Next --> Briefing[Брифинг руководителя · журнал и отправка задач]
  Next --> Admin[Панель владельца · журнал, todo, доступ, заказы]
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
- Панель владельца: `http://localhost:3000/dashboard/login`
- Вход руководителя: `http://localhost:3000/gate` (после активации приглашения)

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
