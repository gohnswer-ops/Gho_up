# إعداد البناء النهائي — Ghost Caffee 7.7.6

هذه الحزمة مبنية على مصدر Ghost Caffee 7.7.6 الموجود في أرشيف المشروع السابق، مع تثبيت إعدادات البناء التي استُخدمت في مسار GitHub Actions الناجح.

## الإصدارات المثبتة
- Android Gradle Plugin: 8.7.3
- Kotlin Android: 2.0.21
- Kotlin Compose Compiler Plugin: 2.0.21
- Gradle على GitHub Actions: 8.9
- JDK: 17
- Java/Kotlin bytecode target: 11
- compileSdk / targetSdk: 35
- minSdk: 24

## البناء
1. ارفع محتويات هذا المجلد إلى جذر مستودع GitHub، بحيث يظهر `settings.gradle` مباشرة في الصفحة الرئيسية.
2. افتح تبويب Actions.
3. شغّل `Ghost Caffee Android Build` عبر Run workflow، أو ادفع Commit إلى فرع `main`.
4. بعد نجاح العملية، نزّل `GhostCaffee-7.7.6-Debug-APK` من قسم Artifacts.

## ملاحظات مهمة
- ملف Workflow يستخدم `gradle :app:assembleDebug --stacktrace` مباشرة؛ لا يستدعي `./gradlew` لأن حزمة المصدر لا تحتوي على سكربت Gradle Wrapper.
- تم تفعيل Kotlin وCompose في وحدة `app` حتى لا يُنتج APK دون تضمين `MainActivity`.
- لم تُعدّل قواعد Firebase أو إعدادات الاتصال أو بيانات قاعدة البيانات ضمن تجهيز إعدادات البناء.
- هذه حزمة أساس 7.7.6 جاهزة للبناء، وليست ادعاءً بأن جميع الميزات المذكورة في خطة التطوير الكبيرة قد نُفذت.
- لم يُنفّذ بناء فعلي داخل بيئة إنشاء هذه الحزمة؛ التحقق هنا ساكن من بنية الملفات وإعداداتها. يبقى تأكيد البناء النهائي عبر GitHub Actions.
