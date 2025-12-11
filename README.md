# مساعد الباحث العلمي - Academic Research Assistant

## نظرة عامة | Overview

**مساعد الباحث العلمي** هو منصة ذكية متكاملة لإدارة جميع مراحل البحث العلمي، موجهة للباحثين وطلاب الدراسات العليا وأعضاء هيئة التدريس في التخصصات الإنسانية والاجتماعية والشرعية.

يجمع التطبيق بين:
- 📝 محرر أكاديمي عربي متقدم
- 📚 نظام احترافي لإدارة المصادر والتوثيق
- 📊 وحدة تحليل إحصائي شبيهة بـ SPSS
- 🤖 مساعد ذكي مدعوم بالذكاء الاصطناعي

## المزايا الرئيسية | Key Features

### 1. محرر البحث العلمي
- محرر نصوص أكاديمي غني يدعم اللغة العربية كاملاً (RTL)
- إدارة الهوامش والتوثيق داخل النص
- تقسيم البحث إلى فصول ومباحث ومطالب
- حساب عدد الكلمات والصفحات

### 2. إدارة المصادر والمراجع
- تكامل مباشر مع قواعد البيانات الأكاديمية (OpenAlex)
- مولد تلقائي لقوائم المراجع (APA, Chicago, MLA)
- تصدير إلى Word, PDF, BibTeX
- بطاقات تفصيلية لكل مصدر

### 3. التحليل الإحصائي
- بديل SPSS داخل التطبيق
- تحليلات وصفية واستدلالية
- توليد جداول ورسوم بيانية جاهزة
- صياغة تفسيرية مقترحة بالعربية

### 4. المساعد الذكي
- وكيل ذكاء اصطناعي يدير مسار العمل البحثي
- اقتراحات منهجية وتوثيقية
- تعلم ذاتي من أنماط عمل الباحث
- تنبيهات للأخطاء المنهجية

## التقنيات المستخدمة | Tech Stack

### Frontend
- ⚛️ React / Next.js
- 🎨 Tailwind CSS
- 📝 React Quill (Rich Text Editor)
- 📊 Recharts (Data Visualization)
- 🔄 Redux Toolkit (State Management)

### Backend
- 🚀 Node.js / Express
- 🔥 Firebase (Database & Authentication)
- 🤖 Google Gemini AI
- 📖 OpenAlex API

### Mobile
- 📱 Android (Java/Kotlin)
- 🎯 Flutter (Alternative)

## هيكل المشروع | Project Structure

```
research-assistant-app/
├── frontend/
│   ├── web/              # تطبيق الويب
│   └── mobile/           # تطبيق الأندرويد
├── backend/              # الخادم والـ APIs
├── docs/                 # الوثائق
└── shared/               # مكتبات مشتركة
```

## التثبيت والتشغيل | Installation

### المتطلبات الأساسية
- Node.js >= 18.x
- npm أو yarn
- Firebase Account
- Google AI API Key

### خطوات التشغيل

```bash
# استنساخ المستودع
git clone https://github.com/elstohyx/research-assistant-app.git
cd research-assistant-app

# تثبيت الاعتماديات - Frontend
cd frontend/web
npm install

# تثبيت الاعتماديات - Backend
cd ../../backend
npm install

# إعداد متغيرات البيئة
cp .env.example .env
# قم بتحرير ملف .env وإضافة مفاتيح API

# تشغيل Backend
npm run dev

# تشغيل Frontend (في نافذة طرفية أخرى)
cd ../frontend/web
npm run dev
```

## الوثائق | Documentation

- [دليل الإعداد والتثبيت](docs/SETUP.md)
- [البنية المعمارية](docs/ARCHITECTURE.md)
- [وثائق API](docs/API.md)
- [دليل المزايا](docs/FEATURES.md)

## المساهمة | Contributing

نرحب بالمساهمات! يرجى قراءة [دليل المساهمة](CONTRIBUTING.md) قبل تقديم Pull Request.

## الترخيص | License

MIT License - انظر ملف [LICENSE](LICENSE) للتفاصيل

## تواصل معنا | Contact

- **المطور**: د. محمد الصطوحي
- **المؤسسة**: مركز مساعد الباحث العلمي
- **البريد الإلكتروني**: elstohyx@gmail.com

---

<div dir="rtl">

## ملاحظات مهمة

- التطبيق قيد التطوير النشط
- نرحب بالاقتراحات والملاحظات عبر Issues
- للدعم الفني، تواصل عبر البريد الإلكتروني

</div>

---

**Built with ❤️ for Academic Researchers**