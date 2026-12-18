# Doc Fit — نسخة أندرويد (TWA)

الموقع https://docfit-yousef.surge.sh جاهز كـ PWA (manifest + أيقونات + service worker)، ودي حزمة تحويله لـ APK حقيقي عبر TWA (Trusted Web Activity) — نفس فكرة تطبيق تويتر/تليجرام على أندرويد: التطبيق بيفتح الموقع في وضع ملء الشاشة من غير شريط متصفح، وبيتحدث أوتوماتيك مع كل نشر.

## الطريقة الأسهل (من غير ما تنصّب حاجة)
1. ارفع مجلد `android` على GitHub (ريبو جديد).
2. افتح تبويب Actions → «Build Doc Fit APK» → Run workflow.
3. لما يخلص، نزّل الـ artifact «docfit-apk» — جواه `app-release-signed.apk` جاهز للتثبيت على الموبايل.

المفتاح (keystore) بيتولد تلقائيًا في الـ workflow. لو عايز تحتفظ بمفتاح ثابت للتحديثات، حوّل `android.keystore` لـ base64 وحطه في secret اسمه `KEYSTORE_BASE64`.

## الطريقة المحلية (على جهاز فيه Android SDK)
```bash
npm i -g @bubblewrap/cli
bubblewrap init --manifest twa-manifest.json
cd app && bubblewrap build
```
هيطلع `app-release-signed.apk` — ثبّته على الموبايل.

## ملاحظات
- packageId: `app.docfit.yousef`
- المفتاح المحلي في `android.keystore` (alias: docfit، الباسورد: docfit123) — غيّره لو حبيت.
- عشان تختفي شريط العناوين تمامًا لازم digital asset links على الدومين (`/.well-known/assetlinks.json`) — بيتولد من `bubblewrap build` وبتحطه في مجلد `site/.well-known/`. من غيرها التطبيق يفتح بشريط متصفح صغير فوق (لسه شغال عادي).
