# codo1

الموقع الرسمي لـ codo + نظام استقبال الطلبات ولوحة المتابعة وبوت تيليجرام.

## البنية

- `index.html` — الموقع (تصدير ثابت من مشروع codo، مع نافذة الطلب المدمجة).
- `order.html` / `order.css` / `order.js` — خطوات الطلب (تحليل النشاط).
- `dashboard.html` / `dashboard.js` / `dashboard.css` — متابعة الطلب: رابط الطلب نفسه أو دخول المسؤول.
- `api/app.py` — الـ API وبوت تيليجرام (Vercel serverless).
- `_next/`, `brand/`, `projects/`, `audio/` — أصول الموقع.

## متغيرات البيئة المطلوبة

| المتغير | الوظيفة |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | توكن البوت من BotFather |
| `TELEGRAM_CHAT_ID` | شات المسؤول اللي بيوصله الطلبات |
| `TELEGRAM_WEBHOOK_SECRET` | سر بيتحقق منه الويبهوك (Telegram secret token) |
| `ADMIN_PASSWORD` | كلمة مرور لوحة الطلبات |
| `KV_REST_API_URL` / `KV_REST_API_TOKEN` | Upstash Redis (Vercel KV) — التخزين |
| `SUPABASE_URL` / `SUPABASE_KEY` | بديل للتخزين (جدول `codo_kv`) |
| `GEMINI_API_KEY` | اختياري لتحليل أقوى (فيه تحليل محلي بديل) |

بدون مخزن بيانات (KV أو Supabase) الموقع بيرفض يستقبل طلبات بدل ما يكتب على `/tmp`.

## التخزين

`Store` في `api/app.py` بيشتغل بالترتيب: Upstash Redis REST (Vercel KV) ← Supabase ← ملف JSON محلي (للتطوير فقط).
على Vercel من غير أي واحد منهم: `GET /api/health` بيقول `storage: "none"` والطلبات بترجع 503.

## الـ API

- `POST /api/submit-order` — عام، محدود المعدل، بيرجع `order_id` و`dashboard_url`.
- `GET /api/order/<id>?t=<token>` — الطلب صاحبه بس (توكن الطلب) أو المسؤول.
- `POST /api/order/<id>/update-status`, `DELETE /api/order/<id>` — مسؤول فقط.
- `POST /api/admin/login` / `logout` / `GET /api/admin/session` / `GET /api/admin/orders`.
- `POST /api/telegram-webhook` — بيتحقق من `X-Telegram-Bot-Api-Secret-Token`.
- `POST /api/setup-webhook` — مسؤول فقط، بيعيد تسجيل الويبهوك بالسر.
- `GET /api/health`, `GET /api/config`.

## التشغيل محليًا

```bash
pip install -r requirements.txt
ADMIN_PASSWORD=... TELEGRAM_BOT_TOKEN=... TELEGRAM_CHAT_ID=... python api/app.py
```
