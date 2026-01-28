# 🚀 levUp

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat&logo=python)
![Django](https://img.shields.io/badge/Django-5.0-green?style=flat&logo=django)
![DRF](https://img.shields.io/badge/DRF-3.14-red?style=flat&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=flat&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker)

**levUp** — bu yuqori yuklamali (high-load) tizimlar uchun mo'ljallangan, kengayuvchan (scalable) Backend arxitekturasi namunasi.

Ushbu loyiha shunchaki funksionallik emas, balki **Django** va **Django REST Framework (DRF)** yordamida "Enterprise-level" sifat standartlarini, **Ma'lumotlar bazasi optimizatsiyasi** va toza kod (**Clean Architecture**) prinsiplarini namoyish etish uchun yaratilgan.

## 🏗 System Design & Architecture

Loyiha mikroservislarga oson ajratilishi mumkin bo'lgan **modulli arxitektura** asosida qurilgan. Tizimning ma'lumotlar oqimi va komponentlararo bog'liqligi quyidagicha:

```mermaid
graph TD
    Client[Client / Frontend] -->|REST API| LB[Nginx / Load Balancer]
    LB -->|Proxy| API[Django Gunicorn]

    subgraph "Application Layer"
        API -->|Read/Write| Cache[(Redis Cache)]
        API -->|Async Tasks| Queue[Celery Worker]
    end

    subgraph "Data Persistence Layer"
        API -->|ORM Queries| PrimaryDB[(PostgreSQL Primary)]
        Queue -->|Background Jobs| PrimaryDB
    end

    classDef box fill:#f9f9f9,stroke:#333,stroke-width:2px;
    class Client,LB,API,Cache,Queue,PrimaryDB box
```
Arxitektura tamoyillari:

 Separation of Concerns: Biznes logika (Services/Selectors) va API qatlami (Views/Serializers) bir-biridan qat'iy ajratilgan.

 Fat Model, Thin View: Barcha biznes qoidalari Modellar yoki Servis qatlamlarida joylashgan.

 Asinxronlik: Og'ir vazifalar (email yuborish, hisobot shakllantirish) HTTP so'rovni bloklamaslik uchun Celery orqali fonga o'tkazilgan.

⚡ Performance & Database Optimization

Ushbu loyihada ma'lumotlar bazasi bilan ishlashda ilg'or optimizatsiya usullari qo'llanilgan:

 N+1 Muammosi yechimi:

   select_related (JOIN) va prefetch_related (Additional Query) metodlari barcha tegishli joylarda qo'llanilgan.

 Indexing Strategy:

   Qidiruv va filtrlash ko'p bo'ladigan ustunlar uchun B-Tree va GIN (matnli qidiruv uchun) indekslar yaratilgan.

 Advanced Aggregation:

  Murakkab hisob-kitoblar Python xotirasida emas, DB darajasida Annotate, Aggregate va Window Functions yordamida bajariladi.

  Query Analysis:

   Loyihada django-silk va django-debug-toolbar yordamida sekin so'rovlar doimiy monitoring qilinadi.

🛠 Texnologik Stack

Kategoriya	Texnologiya	Izoh
Core	Python 3.11, Django 5.0	Zamonaviy sintaksis va typing
API	Django REST Framework	Serializers, ViewSets, Routers
Database	PostgreSQL	Partitioning & Indexing applied
Caching	Redis	API Response caching & Throttling
Async Tasks	Celery & Celery Beat	Background jobs & Scheduling
Container	Docker & Docker Compose	Izolyatsiya qilingan muhit
Docs	Drf-Spectacular (Swagger)	OpenAPI 3.0 standarti
📦 O'rnatish va Ishga tushirish

Loyihani Docker yordamida osongina ishga tushirish mumkin.

1. Repozitoriyni yuklab olish
Bash

```git clone [https://github.com/sukhrob-coder/levUp.git](https://github.com/username/levUp.git)
cd levUp```

2. Muhit o'zgaruvchilarini sozlash

Namunaviy fayldan .env yarating:
Bash

```cp .env.example .env```

3. Docker konteynerlarini ishga tushirish
Bash

```docker-compose up -d --build```

4. Dastlabki sozlamalar

Migratsiya va superuser yaratish:
Bash

```docker-compose exec web python manage.py migrate
docker-compose exec web python manage.py createsuperuser```

📚 API Hujjatlari (Documentation)

Loyiha ishga tushgandan so'ng, API endpointlar bilan tanishish uchun:

    Swagger UI: http://localhost:8000/api/schema/swagger-ui/

    Redoc: http://localhost:8000/api/schema/redoc/

🧪 Testing

Kod ishonchliligini ta'minlash uchun Pytest ishlatilgan.
Bash

# Testlarni ishga tushirish
```docker-compose exec web pytest```

# Coverage hisobotini ko'rish
```docker-compose exec web pytest --cov=.```

📂 Loyiha Tuzilmasi
Plaintext

levUp/
├── config/             # Loyiha sozlamalari (Settings, WSGI, ASGI)
├── apps/               # Asosiy ilovalar (Domain Driven Design elementlari)
│   ├── users/          # Foydalanuvchi boshqaruvi
│   ├── core/           # Umumiy utillitlar va abstrakt modellar
│   └── orders/         # Biznes logika ilovalari
├── requirements/       # Kutubxonalar ro'yxati
├── docker-compose.yml  # Docker orkestratsiyasi
└── manage.py

🤝 Hissa qo'shish (Contribution)

Ushbu loyiha ochiq manbali. Takliflar va Pull Requestlar mamnuniyat bilan qabul qilinadi.

    Fork qiling.

    Yangi branch oching: git checkout -b feature/AmazingFeature.

    O'zgarishlarni commit qiling: git commit -m 'Add AmazingFeature'.

    Push qiling: git push origin feature/AmazingFeature.

    Pull Request oching.
