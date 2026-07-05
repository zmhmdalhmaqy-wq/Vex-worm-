# Arabic AI API

API بسيط يقبل سؤال عربي ويرجع رد عربي.

## طريقة الاستخدام

**GET:**
```
GET /?prompt=ما هي عاصمة مصر
```

**POST (JSON):**
```json
POST /
Content-Type: application/json

{"prompt": "ما هي عاصمة مصر"}
```

**الرد:**
```json
{
  "success": true,
  "prompt": "ما هي عاصمة مصر",
  "answer": "القاهرة هي عاصمة مصر..."
}
```

---

## النشر على Railway

1. ارفع الملفات على GitHub
2. اذهب إلى [railway.app](https://railway.app)
3. New Project → Deploy from GitHub repo
4. اختار الريبو وانتظر الـ deploy
5. اضغط Generate Domain للحصول على اللينك

## النشر على Vercel

1. ارفع الملفات على GitHub
2. اذهب إلى [vercel.com](https://vercel.com)
3. New Project → اختار الريبو
4. Framework Preset: Other
5. Deploy وانتظر اللينك

---

## الملفات المطلوبة
- `app.py` — الكود الرئيسي
- `requirements.txt` — المكتبات
- `Procfile` — لـ Railway
- `vercel.json` — لـ Vercel
- `runtime.txt` — إصدار Python
