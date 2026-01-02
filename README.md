# منبه الأناشيد والأذكار
# Nasheed & Adhkar Alarm

تطبيق موبايل إسلامي لإنشاء منبهات باستخدام الأناشيد الدينية مع نظام تذكير للأذكار اليومية.

## 🌟 المميزات

- ⏰ منبهات بأناشيد دينية قصيرة
- 📿 تذكيرات للأذكار (صباح، مساء، مخصص)
- 🎵 مكتبة أناشيد مدمجة
- 🔊 تدرج الصوت تلقائياً
- 🌙 الوضع الليلي والفاتح
- 🌐 دعم العربية والإنجليزية
- ☁️ مزامنة سحابية
- 📱 يعمل في الخلفية

## 📁 هيكل المشروع

```
مجلد جديد/
├── nasheed_alarm_app/          # تطبيق Flutter
│   ├── lib/
│   │   ├── main.dart
│   │   ├── core/               # الخدمات والثيمات
│   │   ├── data/               # النماذج والمستودعات
│   │   ├── features/           # الشاشات
│   │   └── l10n/               # الترجمات
│   └── pubspec.yaml
│
└── nasheed_alarm_backend/      # خادم Node.js
    ├── src/
    │   ├── server.js
    │   ├── models/
    │   ├── routes/
    │   └── middleware/
    └── package.json
```

## 🚀 التشغيل

### الخادم الخلفي
```bash
cd nasheed_alarm_backend
npm install
cp .env.example .env
# قم بتعديل ملف .env بإعداداتك
npm run dev
```

### تطبيق Flutter
```bash
cd nasheed_alarm_app
flutter pub get
flutter run
```

## 📋 المتطلبات

- Node.js 18+
- PostgreSQL 14+
- Flutter 3.10+
- Android SDK 33+

## 🔐 API Endpoints

| Method | Endpoint | الوصف |
|--------|----------|-------|
| POST | `/api/auth/register` | تسجيل مستخدم جديد |
| POST | `/api/auth/login` | تسجيل الدخول |
| GET | `/api/alarms` | جلب المنبهات |
| POST | `/api/alarms` | إنشاء منبه |
| GET | `/api/adhkar` | جلب الأذكار |
| GET | `/api/library` | مكتبة الأناشيد |

## 📄 الترخيص

MIT License
