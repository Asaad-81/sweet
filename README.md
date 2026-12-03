# حلويات Sweets — نظام إدارة محل حلويات ومقهى

تطبيق ويب بصفحة HTML واحدة: المبيعات والفواتير، المخزون، المشتريات، المصروفات، التقارير، والإعدادات.
البيانات وتسجيل الدخول على **Firebase** (Firestore + Authentication)، والاستضافة على **GitHub Pages** مجانًا.

## الملفات

| الملف | الوظيفة |
| --- | --- |
| `index.html` | التطبيق كاملًا (واجهة + منطق) |
| `firebase-config.js` | إعدادات مشروعك في Firebase (تعدّله أنت) |
| `firestore.rules` | قواعد الحماية: من يقرأ ومن يكتب |
| `firebase.json` | اختياري، للنشر بأداة Firebase CLI |
| `manifest.json` | بيانات التثبيت كتطبيق (الاسم، الألوان، الأيقونات) |
| `sw.js` | يحفظ ملفات التطبيق ليفتح بسرعة ويعمل مع ضعف الإنترنت |
| `icons/` | أيقونات التطبيق للهاتف والمتصفح |
| `img/banner.jpg` | صورة الواجهة |

بدون إعدادات Firebase يفتح التطبيق في **وضع تجريبي** والبيانات لا تُحفظ، فتقدر تجرّبه مباشرة.

## الإعداد خطوة بخطوة

### 1) مشروع Firebase
1. ادخل [console.firebase.google.com](https://console.firebase.google.com) وأنشئ مشروعًا جديدًا.
2. **Build > Authentication > Get started** ثم فعّل **Email/Password**.
3. **Build > Firestore Database > Create database** واختر موقعًا قريبًا (مثل `europe-west` أو `me-central`)، وابدأ بـ Production mode.
4. **Firestore > Rules**: الصق محتوى `firestore.rules` واضغط **Publish**.
5. **Project settings > General > Your apps > Web (</>)**: سجّل تطبيق ويب وانسخ قيم `firebaseConfig` إلى `firebase-config.js`.

### 2) حسابك كصاحب المحل
1. **Authentication > Users > Add user**: أضف بريدك وكلمة مرور، وانسخ الـ **User UID**.
2. **Firestore > Start collection**: اسم المجموعة `staff`، ومعرّف المستند = الـ UID، وأضف حقلًا:
   `role` (string) = `owner`
3. لكل موظف (كاشير): أضفه في Authentication، ثم مستند في `staff` بمعرّفه و `role` = `staff`.

> أي شخص ليس له مستند في `staff` يقدر يسجّل دخول لكنه لا يرى ولا يكتب أي بيانات.

### 3) الرفع على GitHub
1. أنشئ مستودعًا جديدًا في [github.com](https://github.com/new) (مثل `halawiyati`).
2. ارفع الملفات: **Add file > Upload files**، أو من الطرفية:
   ```bash
   git init
   git add .
   git commit -m "حلوياتي: النسخة الأولى"
   git branch -M main
   git remote add origin https://github.com/USERNAME/halawiyati.git
   git push -u origin main
   ```
3. **Settings > Pages**: اختر `Deploy from a branch` ثم `main` و `/ (root)`.
   الرابط يصير: `https://USERNAME.github.io/halawiyati/`
4. ارجع لـ Firebase: **Authentication > Settings > Authorized domains** وأضف `USERNAME.github.io`.

### 4) أول تشغيل
- ادخل بحسابك، ثم من **المخزون** اضغط «إضافة أصناف تجريبية للبدء» أو أضف أصنافك.
- من **الإعدادات** اكتب اسم المحل ورقمه ونسبة الضريبة (5% في عُمان، أو 0 إن لم تكن مسجّلًا).

## بنية البيانات (Firestore)

| المجموعة | المحتوى |
| --- | --- |
| `items` | الأصناف: `name, type (raw/product), unit, qty, min, cost, price, icon` |
| `sales` | الفواتير: `no, date, time, lines[], sub, disc, rate, vat, total, ts` |
| `purchases` | المشتريات: `sup, date, lines[], total, ts` (الحفظ يزيد المخزون) |
| `expenses` | المصروفات: `type, date, amount, note, ts` |
| `settings/shop` | `name, phone, addr, vat, cur` |
| `counters/invoice` | آخر رقم فاتورة (`n`)، يُحدَّث بـ transaction لتجنّب تكرار الأرقام بين أكثر من كاشير |
| `staff/{uid}` | `role: owner | staff` |

## ملاحظات
- **يعمل بدون إنترنت مؤقتًا**: Firestore يحفظ نسخة محلية ويزامن عند رجوع الاتصال.
- البيع يخصم الكمية من مخزون المنتج، والمشتريات تضيف للمخزون وتحدّث تكلفة الوحدة.
- الطباعة تطبع الفاتورة فقط (مناسبة لطابعات الفواتير 80 مم من إعدادات الطباعة في المتصفح).
- قيم `firebase-config.js` ليست أسرارًا، ويجوز رفعها على GitHub. الحماية تأتي من `firestore.rules`.

## التثبيت كتطبيق على الجوال
- **أندرويد (Chrome):** افتح الرابط ← قائمة ⋮ ← «تثبيت التطبيق»، أو زر «تثبيت التطبيق» في الإعدادات.
- **آيفون (Safari):** زر المشاركة ← «إضافة إلى الشاشة الرئيسية».
- **الكمبيوتر (Chrome / Edge):** أيقونة التثبيت في شريط العنوان.
