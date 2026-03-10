# ⚡ POSTFLOW — AI SMM Platform

> Автоматизована платформа для управління соціальними мережами на основі штучного інтелекту. Підключаєте соцмережі та AI-асистентів — система сама генерує контент-план, зображення, відео і публікує їх автоматично. Вам залишається лише читати коментарі та переглядати аналітику.

---

## 🎯 Що робить POSTFLOW

1. **Підключаєте** свої сторінки в соцмережах через API
2. **Підключаєте** AI-асистентів (ChatGPT, Claude, Gemini, DALL-E тощо)
3. **Описуєте** бізнес, ціль та аудиторію — AI генерує кілька варіантів контент-стратегій
4. **Обираєте** найкращу стратегію
5. **AI автоматично** генерує тексти, зображення та відео для 30 постів
6. **Система сама публікує** пости в оптимальний час
7. **Ви бачите** коментарі з усіх платформ в одному місці та аналітику

---

## ✨ Можливості

| Модуль | Опис |
|--------|------|
| 🔌 Підключення | 10 соцмереж + 6 AI-асистентів через API |
| 🤖 AI Планування | Генерація 3 варіантів контент-стратегії від різних AI |
| 🎨 AI Медіа | Автоматична генерація зображень (DALL-E, Midjourney) та відео (Sora) |
| 📅 Контент-план | 30 постів з оптимальним розкладом публікацій |
| 💬 Коментарі | Всі платформи в одному командному центрі + AI відповіді |
| 📊 Аналітика | Охоплення, залученість, найкращий час — з реальних API |
| 📱 Telegram-бот | Сповіщення про нові коментарі прямо в месенджер |

---

## 📱 Підтримувані соціальні мережі

| Платформа | API | Публікації | Коментарі | Аналітика |
|-----------|-----|-----------|-----------|-----------|
| Instagram | Meta Graph API | ✅ Фото, Reels, Stories | ✅ | ✅ |
| Facebook | Meta Graph API | ✅ Пости, Відео | ✅ | ✅ |
| Telegram | Bot API | ✅ Повідомлення, Медіа | ✅ | ✅ |
| LinkedIn | LinkedIn API v2 | ✅ Пости, Статті | ✅ | ✅ |
| TikTok | TikTok API | ✅ Відео | ✅ | ✅ |
| X / Twitter | Twitter API v2 | ✅ Твіти, Треди | ✅ | ✅ |
| YouTube | YouTube Data API v3 | ✅ Відео, Shorts | ❌ | ✅ |
| Pinterest | Pinterest API v5 | ✅ Піни | ❌ | ✅ |
| Snapchat | Marketing API | ⚠️ Потрібна верифікація | ❌ | ⚠️ |
| Reddit | Reddit API (PRAW) | ✅ Пости | ✅ | ❌ |

---

## 🤖 Підтримувані AI-асистенти

| AI | Модель | Для чого | Статус API |
|----|--------|----------|-----------|
| ChatGPT | GPT-4o | Тексти, стратегії, аналіз | ✅ Публічний |
| Claude | Claude 3.5 Sonnet | Копірайтинг, брендовий голос | ✅ Публічний |
| Gemini | Gemini 1.5 Pro | Тренди, мультимедіа | ✅ Публічний |
| DALL-E 3 | DALL-E 3 | Генерація зображень | ✅ Через OpenAI |
| Midjourney | v6.1 | Художні зображення | ⚠️ Закрита бета |
| Sora | Sora | Генерація відео | ⚠️ Обмежений доступ |

---

## 🚀 Швидкий старт

### 1. Клонуйте репозиторій

```bash
git clone https://github.com/yourname/postflow.git
cd postflow
```

### 2. Встановіть залежності

```bash
# Backend
npm install

# або Python
pip install -r requirements.txt
```

### 3. Налаштуйте змінні середовища

```bash
cp .env.example .env
```

Заповніть `.env` файл:

```env
# OpenAI
OPENAI_API_KEY=sk-proj-...

# Anthropic
ANTHROPIC_API_KEY=sk-ant-api03-...

# Google / Gemini
GOOGLE_API_KEY=AIzaSy...

# Instagram / Facebook (Meta Graph API)
META_ACCESS_TOKEN=EAABsbCS...
META_INSTAGRAM_ACCOUNT_ID=17841400...
META_PAGE_ID=123456789...

# Telegram Bot
TELEGRAM_BOT_TOKEN=7123456789:AAF...
TELEGRAM_CHANNEL_ID=@mychannel

# LinkedIn
LINKEDIN_ACCESS_TOKEN=AQX...
LINKEDIN_ORG_ID=urn:li:organization:12345678

# X / Twitter
TWITTER_API_KEY=xvz1evFS...
TWITTER_API_SECRET=L8qq9PZyRg...
TWITTER_ACCESS_TOKEN=794504...
TWITTER_ACCESS_SECRET=PnpF...

# YouTube
YOUTUBE_API_KEY=AIzaSy...
YOUTUBE_CHANNEL_ID=UCxxxxxx...

# Pinterest
PINTEREST_ACCESS_TOKEN=pina_...

# Reddit
REDDIT_CLIENT_ID=abc123...
REDDIT_CLIENT_SECRET=xyz987...
REDDIT_USERNAME=u/myaccount
REDDIT_PASSWORD=...

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/postflow

# Redis (для черги публікацій)
REDIS_URL=redis://localhost:6379
```

### 4. Запустіть міграції

```bash
npm run migrate
# або
python manage.py migrate
```

### 5. Запустіть сервер

```bash
# Development
npm run dev

# Production
npm run build && npm start
```

Відкрийте браузер: `http://localhost:3000`

---

## 🏗️ Архітектура

```
postflow/
├── frontend/               # HTML/JS інтерфейс (або React/Next.js)
│   ├── index.html          # Головна сторінка
│   ├── js/
│   │   ├── setup.js        # Підключення платформ
│   │   ├── wizard.js       # AI планування
│   │   ├── calendar.js     # Контент-план
│   │   ├── comments.js     # Командний центр
│   │   └── analytics.js    # Аналітика
│   └── css/
│
├── backend/
│   ├── api/
│   │   ├── social/         # Інтеграції з соцмережами
│   │   │   ├── instagram.js
│   │   │   ├── facebook.js
│   │   │   ├── telegram.js
│   │   │   ├── linkedin.js
│   │   │   ├── tiktok.js
│   │   │   ├── twitter.js
│   │   │   ├── youtube.js
│   │   │   ├── pinterest.js
│   │   │   └── reddit.js
│   │   ├── ai/             # AI-асистенти
│   │   │   ├── openai.js   # GPT-4o + DALL-E 3
│   │   │   ├── claude.js   # Anthropic Claude
│   │   │   ├── gemini.js   # Google Gemini
│   │   │   └── sora.js     # OpenAI Sora (відео)
│   │   ├── scheduler/      # Планування публікацій
│   │   │   ├── queue.js    # Bull Queue + Redis
│   │   │   └── optimizer.js # AI-оптимізація часу
│   │   └── webhooks/       # Вебхуки від платформ
│   │       ├── instagram.js
│   │       ├── facebook.js
│   │       └── telegram.js
│   │
│   ├── services/
│   │   ├── content-plan.js # Генерація контент-плану
│   │   ├── media-gen.js    # Генерація зображень/відео
│   │   ├── publisher.js    # Автопублікація
│   │   ├── analytics.js    # Збір аналітики
│   │   └── notifier.js     # Telegram-сповіщення
│   │
│   ├── models/             # База даних
│   │   ├── Post.js
│   │   ├── Platform.js
│   │   ├── Comment.js
│   │   └── Analytics.js
│   │
│   └── cron/               # Планувальник задач
│       ├── publish.js      # Автопублікація за розкладом
│       ├── analytics.js    # Збір статистики кожну годину
│       └── comments.js     # Перевірка нових коментарів
│
├── telegram-bot/           # Telegram-бот для сповіщень
│   └── bot.js
│
├── .env.example
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Технічний стек

### Frontend
- Vanilla HTML/CSS/JS (поточна демо-версія)
- або **Next.js 14** + **TypeScript** для production

### Backend
- **Node.js** + **Express** або **Fastify**
- або **Python** + **FastAPI**

### База даних
- **PostgreSQL** — основні дані (пости, платформи, аналітика)
- **Redis** — черга публікацій (Bull Queue)

### Черга задач
- **Bull Queue** (Node.js) або **Celery** (Python)
- Автопублікація в заданий час
- Збір аналітики по розкладу

### Деплой
- **Docker** + **Docker Compose**
- або **Railway**, **Render**, **Heroku**

---

## 📋 Як отримати API ключі

### Instagram / Facebook
1. Відкрийте [developers.facebook.com](https://developers.facebook.com)
2. Створіть додаток: `My Apps → Create App → Business`
3. Додайте `Instagram Graph API`
4. В `Graph API Explorer` запросіть: `instagram_basic, pages_show_list, instagram_manage_comments`
5. Скопіюйте `Access Token` та `Instagram Business Account ID`

### Telegram
1. Знайдіть `@BotFather` в Telegram
2. Надішліть `/newbot` і вкажіть ім'я
3. Скопіюйте `Bot Token`
4. Додайте бота як **адміністратора** каналу

### OpenAI (GPT-4o + DALL-E 3)
1. Відкрийте [platform.openai.com](https://platform.openai.com)
2. `API Keys → Create new secret key`
3. Поповніть баланс у `Settings → Billing`

### Anthropic (Claude)
1. Відкрийте [console.anthropic.com](https://console.anthropic.com)
2. `API Keys → Create Key`
3. Ключ формату: `sk-ant-api03-...`

### Google Gemini
1. Відкрийте [aistudio.google.com](https://aistudio.google.com)
2. `Get API Key → Create API Key`
3. Ключ формату: `AIzaSy...`

### YouTube
1. Відкрийте [console.cloud.google.com](https://console.cloud.google.com)
2. Увімкніть `YouTube Data API v3`
3. `Credentials → Create → API Key`

### LinkedIn
1. Відкрийте [linkedin.com/developers](https://www.linkedin.com/developers)
2. Створіть додаток та підключіть `Share on LinkedIn`
3. Пройдіть OAuth і отримайте `Access Token`

### X / Twitter
1. Відкрийте [developer.twitter.com](https://developer.twitter.com)
2. Подайте заявку на Developer Account
3. `Projects → New App → Keys and Tokens`
4. ⚠️ Безкоштовний план: 1500 твітів/місяць

---

## 🔄 Як працює автопублікація

```
Контент-план (30 постів)
        ↓
  Bull Queue (Redis)
        ↓
  Планувальник перевіряє кожну хвилину
        ↓
  Час публікації настав?
        ↓
  AI генерує фінальний текст (якщо потрібно)
        ↓
  AI генерує зображення (DALL-E / Midjourney)
        ↓
  Публікується на всіх обраних платформах
        ↓
  Telegram-бот: "✅ Пост опубліковано"
        ↓
  Збір статистики через 1 / 6 / 24 години
```

---

## 💬 Як працює система коментарів

```
Новий коментар в Instagram / Facebook / Telegram
        ↓
  Webhook → Backend отримує подію
        ↓
  Зберігається в PostgreSQL
        ↓
  Telegram-бот надсилає сповіщення:
  "💬 @user: Де можна купити?
   📌 Пост: 🚀 Знайомтесь!
   🔗 [Відкрити пост]"
        ↓
  Користувач відповідає через:
  - Веб-інтерфейс POSTFLOW
  - Або прямо в Telegram-боті
        ↓
  AI пропонує варіант відповіді
        ↓
  Відповідь публікується через API платформи
```

---

## 📊 Збір аналітики

POSTFLOW автоматично збирає з кожної платформи:

- **Підписники** — динаміка приросту
- **Охоплення** — кожного поста та загальне
- **Лайки, коментарі, шери** — engagement rate
- **CTR** — клікабельність посилань
- **Найкращий час** — AI аналізує і рекомендує

Дані оновлюються кожну **1 годину** через cron-задачу.

---

## 🐳 Docker

```bash
# Запуск через Docker Compose
docker-compose up -d

# Зупинка
docker-compose down
```

`docker-compose.yml`:

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file: .env
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: postflow
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  worker:
    build: .
    command: npm run worker
    env_file: .env
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
```

---

## ⚠️ Важливі примітки

### Обмеження API
| Платформа | Безкоштовний ліміт | Платний |
|-----------|-------------------|---------|
| OpenAI GPT-4o | Pay-as-you-go | ~$5 / 1M токенів |
| OpenAI DALL-E 3 | Pay-as-you-go | $0.04 / зображення |
| Gemini | 15 RPM / 1M токенів/день | від $3.50 / 1M токенів |
| Meta (IG + FB) | 200 запитів/год | Безкоштовно |
| Twitter/X | 1500 твітів/міс | $100/міс (Basic) |
| YouTube | 10,000 одиниць/день | Безкоштовно |
| Pinterest | 200 пінів/день | Безкоштовно |

### Платформи з обмеженим API
- **Midjourney** — API у закритій беті, альтернатива: DALL-E 3
- **Sora** — API не публічний, альтернативи: Runway ML, Pika.art, Kling AI
- **Snapchat** — потрібна верифікація бізнес-акаунту

### Безпека
- Ніколи не зберігайте API ключі в коді — використовуйте `.env`
- Додайте `.env` до `.gitignore`
- Для production використовуйте секрети платформи (Railway, Vercel, AWS Secrets Manager)

---

## 🗺️ Roadmap

- [x] Frontend прототип (HTML/JS)
- [x] Інструкції підключення всіх 10 соцмереж
- [x] Wizard генерації контент-плану
- [ ] Backend на Node.js / Python
- [ ] Реальна інтеграція Meta Graph API
- [ ] Реальна інтеграція Telegram Bot API
- [ ] Черга публікацій (Bull Queue + Redis)
- [ ] Вебхуки для коментарів в реальному часі
- [ ] Інтеграція OpenAI для генерації текстів
- [ ] Інтеграція DALL-E 3 для зображень
- [ ] Telegram-бот для сповіщень
- [ ] PostgreSQL + збереження постів
- [ ] Дашборд аналітики з реальними даними
- [ ] Mobile-версія (React Native або PWA)
- [ ] Multi-tenant (кілька клієнтів / акаунтів)

---

## 🤝 Внесок у проект

1. Форкніть репозиторій
2. Створіть гілку: `git checkout -b feature/my-feature`
3. Зробіть зміни і закомітьте: `git commit -m 'feat: add my feature'`
4. Запуште: `git push origin feature/my-feature`
5. Відкрийте Pull Request

---

## 📄 Ліцензія

MIT License — дивіться [LICENSE](LICENSE) файл.

---

<div align="center">

Зроблено з ⚡ та 🤖

**POSTFLOW** — публікуй розумно, ростіть швидко

</div>
