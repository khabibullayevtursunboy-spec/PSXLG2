# Psixologiya Telegram boti

## Render'ga joylash

Bot Telegram bilan long polling orqali ishlaydi. Render'da **Web Service** sifatida ishga tushirish uchun `render.yaml` tayyorlangan (free plan) va bot ichida kichik health-check server bor (`/health`).

1. GitHub repozitoriyni Render'ga ulang va Blueprint sifatida `render.yaml` faylini tanlang.
2. Render so'raganda `TELEGRAM_BOT_TOKEN` va `GROQ_API_KEY` qiymatlarini kiriting. `ADMIN_ID` ixtiyoriy; admin funksiyalari kerak bo'lsa, Telegram foydalanuvchi ID raqamingizni kiriting.
3. Deploy qiling. Ishga tushirish buyrug'i `npm start`; Node.js 22 ishlatiladi.

Muhim:
- Faqat **1 ta instance** ishlating. Bir xil bot tokeni bilan bir nechta polling jarayoni Telegram'da `409 Conflict` xatosi beradi.
- Render free web service uxlab qolishi mumkin; doimiy ishlashi uchun Background Worker (Starter) yoki ping/monitoring kerak bo'ladi.

`GROQ_MODEL`, `BLOCK_DURATION_MS`, `DAILY_TIME_DEFAULT`, `STICKER_PACK`, `SEND_STICKERS` va `TZ` qiymatlari `render.yaml` ichida sozlangan. Ularni Render xizmatining Environment bo'limida o'zgartirish mumkin. `.env` faylini Render'ga yuklamang — maxfiy kalitlarni faqat Render Environment Variables orqali kiriting.

## Lokal ishga tushirish

1. `.env.example` faylidan `.env` nusxa oling.
2. `TELEGRAM_BOT_TOKEN` va `GROQ_API_KEY` ni to'ldiring.
3. `npm start` buyrug'ini bajaring.
