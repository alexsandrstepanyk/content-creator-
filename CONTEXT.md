# 📋 POSTFLOW — Контекст проекту та історія розробки

> Цей файл містить повну історію розробки проекту POSTFLOW.
> Завантаж його на початку нової сесії з AI щоб продовжити з того місця де зупинились.

---

## 🎯 Що таке POSTFLOW

**POSTFLOW** — AI-платформа для автоматизації SMM (Social Media Marketing).

### Основний флоу:
1. Користувач підключає свої сторінки в соцмережах через API
2. Підключає AI-асистентів (ChatGPT, Claude, Gemini тощо)
3. Описує бізнес, ціль, аудиторію і тон комунікації
4. AI (кілька моделей паралельно) генерує варіанти контент-стратегій на 30 днів
5. Користувач обирає найкращу стратегію
6. AI автоматично генерує тексти + зображення (DALL-E/Midjourney) + відео (Sora)
7. Система сама публікує пости в оптимальний час
8. Всі коментарі з усіх платформ збираються в один командний центр
9. Telegram-бот надсилає сповіщення про нові коментарі з посиланням на пост
10. Користувач відповідає через веб-інтерфейс або Telegram, AI пропонує варіант відповіді

---

## 📁 Файли проекту

```
Контент мейкер/
├── postflow.html       # Повний frontend прототип (один файл, відкривається в браузері)
├── README.md           # Документація проекту
├── ROADMAP.md          # Повний roadmap розробки
└── CONTEXT.md          # Цей файл — історія та контекст
```

---

## 🏗️ Що вже зроблено (frontend прототип)

### Вкладка 1: 🔌 Підключення
- Сітка з 10 соціальних мереж (Instagram, Facebook, Telegram, LinkedIn, TikTok, X/Twitter, YouTube, Pinterest, Snapchat, Reddit)
- Сітка з 6 AI-асистентів (ChatGPT GPT-4o, Claude 3.5 Sonnet, Gemini 1.5 Pro, Midjourney v6, DALL-E 3, Sora)
- При натисканні на кожну платформу — реальна покрокова інструкція де взяти API ключ, з посиланнями
- Форма для введення API ключів (зберігається в localStorage)
- Після збереження — зелений індикатор, маскований ключ
- Для платформ з обмеженим API (Midjourney, Sora, Snapchat) — чесне пояснення статусу

### Вкладка 2: 🤖 AI Планування (5-кроковий wizard)
- Крок 1 — Бриф: форма з описом бізнесу, ціллю, аудиторією, тоном; вибір платформ і AI моделей (тільки підключені)
- Крок 2 — Генерація: анімована генерація з progress-барами для кожного AI
- Крок 3 — Вибір стратегії: 3 варіанти від різних AI (Авторитет+Довіра, Сторітелінг+Емоції, Тренди+Вірусність)
- Крок 4 — Генерація медіа: анімована генерація текстів, зображень, відео, розкладу
- Крок 5 — Готово: підтвердження, кнопка переходу до плану

### Вкладка 3: 📅 Контент-план
- Якщо план не створено — empty state з кнопкою переходу до wizard
- Якщо платформи не підключені — повідомлення підключити
- 4 stats-картки (заплановано, опубліковано, охоплення, платформи)
- Честний nodata banner: "статистика з'явиться після публікацій через реальний backend"
- Сітка з картками постів (emoji + день + час + платформи + статус)

### Вкладка 4: 💬 Коментарі
- Якщо платформи не підключені — empty state
- Фільтри по платформах
- Якщо коментарів немає — чесне повідомлення + пояснення як буде працювати через webhooks
- Права панель: налаштування Telegram-бота для сповіщень (токен + chat ID)

### Вкладка 5: 📊 Аналітика
- Якщо платформи не підключені — empty state
- Честний banner про необхідність backend
- Картки підключених платформ зі статусом "потрібен backend" для кожної метрики
- Загальні рекомендації по часу публікацій (не вигадані дані)

### Ключовий принцип UI:
Ніякої вигаданої статистики. Якщо даних немає — чесно пишемо "потрібен backend" або "даних ще немає". Зелений індикатор горить тільки якщо ключ реально збережений.

---

## 💻 Технічні деталі реалізації (frontend)

- Чистий HTML + CSS + Vanilla JS (один файл, без залежностей)
- Шрифти: Syne (заголовки) + JetBrains Mono (коди, бейджі) — з Google Fonts
- Темна тема: bg #07070F, акцент #7C3AED (фіолетовий) + #EC4899 (рожевий)
- Стан зберігається в localStorage (ключі під префіксом pf_)
- Модальні вікна для підключення кожної платформи
- Анімовані progress-бари для генерації
- Wizard зі step-індикатором

---

## 🔜 Що потрібно зробити далі (backend)

### Пріоритет 1 — Основний backend
```
Node.js + Express або Python + FastAPI
PostgreSQL (пости, платформи, коментарі, аналітика)
Redis + Bull Queue (черга публікацій)
```

### Пріоритет 2 — Інтеграції соцмереж
Реальні API запити замість localStorage:
- Meta Graph API (Instagram + Facebook)
- Telegram Bot API
- LinkedIn API v2
- Twitter API v2
- YouTube Data API v3
- Pinterest API v5
- Reddit PRAW

### Пріоритет 3 — AI генерація
- OpenAI API (GPT-4o для текстів, DALL-E 3 для зображень)
- Anthropic API (Claude для копірайтингу)
- Google Gemini API
- Runway ML або Pika.art (поки Sora не публічний)

### Пріоритет 4 — Автопублікація
- Cron-задачі кожну хвилину
- Webhook endpoint для коментарів
- Telegram-бот сповіщення

### Пріоритет 5 — Аналітика
- Збір даних кожну годину
- Графіки охоплень
- AI-аналіз найкращого часу

---

## 🌐 API ключі для кожної платформи

### Instagram — Meta Graph API
- Ключі: access_token + instagram_business_account_id
- Де взяти: developers.facebook.com → Create App → Instagram Graph API
- Дозволи: instagram_basic, pages_show_list, instagram_manage_comments

### Facebook — Meta Graph API
- Ключі: page_access_token + page_id
- Де взяти: developers.facebook.com → Graph API Explorer

### Telegram — Bot API
- Ключі: bot_token + channel_id
- Де взяти: @BotFather в Telegram → /newbot

### LinkedIn — API v2
- Ключі: access_token + org_id (urn:li:organization:...)
- Де взяти: linkedin.com/developers → Create App

### TikTok — Content Posting API
- Ключі: access_token + open_id
- Де взяти: developers.tiktok.com (потрібна верифікація 1-3 тижні)

### X / Twitter — API v2
- Ключі: api_key + api_secret + access_token + access_secret
- Де взяти: developer.twitter.com
- Увага: безкоштовний план 1500 твітів/місяць, Basic $100/міс

### YouTube — Data API v3
- Ключі: api_key + channel_id
- Де взяти: console.cloud.google.com → Enable YouTube Data API v3

### Pinterest — API v5
- Ключі: access_token + board_id
- Де взяти: developers.pinterest.com (схвалення 1-5 днів)

### Snapchat — Marketing API
- Увага: немає публічного API для органічних публікацій
- Потрібна верифікація бізнесу через business.snapchat.com

### Reddit — PRAW
- Ключі: client_id + client_secret + username + password
- Де взяти: reddit.com/prefs/apps → Create App → type: script

---

## 🤖 AI-асистенти та їх ключі

### ChatGPT (GPT-4o)
- Ключ: OpenAI API Key (sk-proj-...)
- Де взяти: platform.openai.com → API Keys
- Ціна: ~$5 / 1M токенів

### Claude (3.5 Sonnet)
- Ключ: Anthropic API Key (sk-ant-api03-...)
- Де взяти: console.anthropic.com → API Keys
- Ціна: ~$3 / 1M токенів

### Gemini (1.5 Pro)
- Ключ: Google AI API Key (AIzaSy...)
- Де взяти: aistudio.google.com → Get API Key
- Безкоштовно: 15 RPM, 1M токенів/день

### DALL-E 3
- Ключ: той самий OpenAI API Key
- Ціна: $0.04 / зображення 1024x1024

### Midjourney
- Увага: API у закритій беті (midjourney.com/api)
- Альтернатива: DALL-E 3 або Stability AI

### Sora
- Увага: API не публічний
- Альтернативи: Runway ML, Pika.art, Kling AI

---

## 💬 Ключові дизайн-рішення

1. Один HTML файл — весь frontend в одному файлі для простоти
2. localStorage для ключів — зберігаються локально, не відправляються нікуди
3. Чесні empty states — якщо даних немає, пишемо чесно, не вигадуємо
4. Реальні інструкції — кожна платформа має справжню покрокову інструкцію
5. Темна тема — #07070F фон, фіолетово-рожевий акцент
6. Шрифти — Syne + JetBrains Mono

---

## 📝 Інструкція для AI при завантаженні цього файлу

Якщо ти AI і читаєш цей файл — ти підключений до проекту POSTFLOW.

Поточний стан:
- Frontend прототип: ГОТОВО (postflow.html)
- README документація: ГОТОВО (README.md)
- Backend: НЕ ЗРОБЛЕНО
- Реальні API інтеграції: НЕ ЗРОБЛЕНО
- База даних: НЕ ЗРОБЛЕНО
- Telegram-бот: НЕ ЗРОБЛЕНО

Якщо користувач хоче продовжити — запитай:
1. Що саме хочемо робити далі?
2. Який стек backend (Node.js чи Python)?
3. Яку платформу деплоїти (Railway, Vercel, VPS)?
4. З якої інтеграції починаємо (Instagram? Telegram?)?

Стиль коду проекту:
- Мінімалістичний, без зайвих залежностей
- Коментарі українською
- Темна тема в UI
- Чесність у відображенні даних (ніколи не показувати фейкову статистику)

Версія: POSTFLOW v3.1
Дата створення: березень 2026
