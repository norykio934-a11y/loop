# تطبيق دائرة (LOOP) — حزمة بناء Android APK

## محتويات الحزمة
- `index.html` — التطبيق الكامل مربوطاً بمشروع Firebase (`loop-66f9b`) مع دعم الدخول الأصلي بـ Google + البريد الإلكتروني، حفظ الجلسة تلقائياً، رقم الهاتف، زر «مهتم»، الاستفسارات، الدوائر، وغرف الاتفاق والإشعارات الفورية.
- `.github/workflows/build-android-apk.yml` — ملف GitHub Actions لبناء ملف الـ APK تلقائياً.
- `package.json` و `capacitor.config.json` — إعدادات Capacitor 6 وهوية التطبيق (`com.loop.daira`).
- `icon.png` — أيقونة التطبيق جاهزة ويتم تركيبها تلقائياً داخل الـ APK.
- `firestore.rules` — قواعد حماية قاعدة البيانات (انسخها وانشرها في Firestore Rules).

## خطوات استخراج الـ APK وتشغيل الدخول
1. أنشئ مستودع جديد على GitHub وارفع كل الملفات التي بداخل هذه الحزمة (مع التأكد من وجود `.github/workflows/build-android-apk.yml`).
2. ادخل تبويب **Actions** في GitHub ← شغّل **Build Daira Android APK** ← حمّل ملف `Daira-Android-APK` بعد انتهاء البناء.
3. في **Firebase Console** (`loop-66f9b`):
   - فعّل **Email/Password** و **Google** من **Authentication ← Sign-in method** (البريد يعمل فوراً في الـ APK دون أي ملفات إضافية).
   - لتفعيل **دخول Google الأصلي داخل الـ APK**:
     1. من **Project Settings ← Your apps** أضف تطبيق Android باسم الحزمة `com.loop.daira`.
     2. انسخ بصمة **SHA-1** التي يطبعها GitHub Actions تلقائياً في سجل خطوة `Print Debug Keystore SHA-1` وأضفها لتطبيق Android في Firebase.
     3. حمّل ملف `google-services.json` وارفعه في جذر المستودع بجانب `index.html` ثم أعد تشغيل الـ Workflow.
