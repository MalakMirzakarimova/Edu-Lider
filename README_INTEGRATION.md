# EDU LIDER — frontend/backend lokal integratsiya (demo)

## 1) Backendni ishga tushirish
Oldingi backend starter arxivini oching. Shu papkada terminal ochib:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Admin kalitini belgilang (faqat lokal sinov uchun ham o‘zgartiring):
```bash
# macOS/Linux
export EDU_LIDER_ADMIN_KEY='o‘zingiz_tanlagan_uzun_kalit'
# Windows PowerShell
$env:EDU_LIDER_ADMIN_KEY='o‘zingiz_tanlagan_uzun_kalit'
```

```bash
uvicorn app.main:app --reload
```

## 2) Frontendni ochish
`frontend/index.html` faylini ikki marta bosib oching. Agar brauzer `file://` orqali API so‘rovlarini bloklasa, frontend papkasida alohida terminal ochib:

```bash
python -m http.server 5500
```

So‘ng `http://127.0.0.1:5500` manzilini oching.

## 3) Sinash tartibi
1. Demo email va kamida 10 belgili sinov paroli bilan akkaunt yarating.
2. Profil sahifasida ma’lumotni yangilang.
3. Premium bo‘limidan reja tanlang — tanlov backenddagi SQLite bazaga yoziladi.
4. Mock testdan tur tanlang va so‘rov yuboring — 40 000 UZS qiymatli yozuv bazaga tushadi.
5. Profil sahifasida testlar tarixini ko‘ring.

## Muhim
- Frontend API manzili `http://127.0.0.1:8000` qilib belgilangan.
- Bu lokal demo, haqiqiy deployment emas.
- Backendning demo_session_id mexanizmi production autentifikatsiya emas. Hozirgi prototipda user ID endpointlarda ishlatilgani uchun ommaviy foydalanishga yaroqli emas.
- To‘lov provayderi ulanmagan va hech qanday pul olinmaydi.
- Production uchun professional xavfsizlik tekshiruvi, token/session autentifikatsiyasi, server-side ruxsat tekshiruvi, HTTPS, rate limiting, maxfiylik talablari va ota-ona/vasiy roziligi kerak.
