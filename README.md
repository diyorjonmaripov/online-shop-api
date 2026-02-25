# 🛍️ Online Shop

Online Shop — Django asosida yaratilgan elektron tijorat (e-commerce) web ilova. 
Loyiha foydalanuvchilarga mahsulotlarni ko‘rish, savatga qo‘shish va buyurtma berish imkonini beradi.

---

## 📌 Loyiha haqida

Ushbu loyiha Django framework yordamida ishlab chiqilgan va quyidagi ilovalardan tashkil topgan:

- `users` — foydalanuvchilar (ro‘yxatdan o‘tish, login, profil)
- `products` — mahsulotlar
- `categories` — mahsulot kategoriyalari
- `cart` — savat tizimi
- `orders` — buyurtmalar
- `comments` — mahsulot izohlari
- `core` — asosiy sozlamalar
- `shared` — umumiy komponentlar

---

## 🚀 Asosiy imkoniyatlar

- ✅ Foydalanuvchi ro‘yxatdan o‘tishi va tizimga kirishi
- ✅ Mahsulotlarni ko‘rish va kategoriyalar bo‘yicha filtrlash
- ✅ Savatga mahsulot qo‘shish va o‘chirish
- ✅ Buyurtma berish
- ✅ Mahsulotlarga izoh qoldirish
- ✅ Admin panel orqali mahsulot va buyurtmalarni boshqarish

---

## 🧰 Texnologiyalar

- Python 3.x
- Django
- SQLite (default)/ PostgreSQL

---

## ⚙️ O‘rnatish

### 1️⃣ Repozitoriyani klonlash

```bash
    git clone https://github.com/diyorjonmaripov0808-debug/online_shop.git
    cd online_shop_api
```

### 2️⃣ Virtual muhit yaratish

```bash
    python -m venv venv 
```

Windows:
```bash
    venv\Scripts\activate
```

Linux / Mac:
```bash
    source venv/bin/activate
```

### 3️⃣ Kutubxonalarni o‘rnatish

```bash
    pip install -r requirements.txt
```

### 4️⃣ .env fayl yaratish
Project root (manage.py joyi) da .env fayl yarating:

```bash
    # Django maxfiy kalit va debug
    SECRET_KEY=django-insecure-xxxxxxxxxxxx
    DEBUG=True
    ALLOWED_HOSTS=127.0.0.1,localhost
    
    # Database sozlamalari (default SQLite)
    DB_ENGINE=django.db.backends.sqlite3
    DB_NAME=db.sqlite3
    
    # PostgreSQL sozlamalari (agar ishlatmoqchi bo‘lsangiz)
    # DB_ENGINE=django.db.backends.postgresql
    # DB_NAME=online_shop
    # DB_USER=postgres
    # DB_PASSWORD=secret
    # DB_HOST=localhost
    # DB_PORT=5432
    
    # Email sozlamalari
    EMAIL_HOST_USER=your_email@gmail.com
    EMAIL_HOST_PASSWORD=your_email_password
    DEFAULT_FROM_EMAIL=your_email@gmail.com
    
    # JWT token muddati
    JWT_ACCESS_LIFETIME=2   # hours
    JWT_REFRESH_LIFETIME=1  # days

```

### 5️⃣ Migratsiya qilish
```bash
    python manage.py migrate
```

### 6️⃣ Serverni ishga tushirish

```bash
    python manage.py runserver
```

Brauzerda oching:

```
    http://127.0.0.1:8000/
```

---

## 🔐 Admin panel

Admin yaratish:

```bash
    python manage.py createsuperuser
```

Admin panel manzili:

```
    http://127.0.0.1:8000/admin/
```

---

## 📁 Loyiha strukturasi

```
online_shop/
│
├── core/
├── users/
├── products/
├── categories/
├── cart/
├── orders/
├── comments/
├── shared/
│
└── manage.py
```

---

## 🤝 Contribution

1. Fork qiling
2. Yangi branch yarating
3. O‘zgartirish kiriting
4. Pull request yuboring

---

⭐ Agar loyiha foydali bo‘lsa, repositoryga star bosishni unutmang!