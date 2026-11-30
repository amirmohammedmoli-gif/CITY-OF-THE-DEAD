# شهر مردگان — آماده ساخت APK با GitHub Actions

این پروژه فایل HTML بازی را در یک اپ Android (WebView/Capacitor) قرار می‌دهد و با GitHub Actions فایل APK می‌سازد.

## ساخت APK
1. این ZIP را استخراج کنید و محتویات آن را به یک Repository در GitHub آپلود کنید.
2. از تب **Actions** وارد workflow با نام **Build Android APK** شوید.
3. روی **Run workflow** کلیک کنید (یا پس از Push خودکار اجرا می‌شود).
4. پس از سبز شدن اجرا، پایین صفحه اجرای workflow بخش **Artifacts** را باز کنید.
5. فایل **Shahr-Mordegan-APK** را دانلود و از ZIP آن APK را بردارید.


APK خروجی از نوع Debug است و برای نصب/تست مستقیم مناسب است. برای انتشار رسمی در Google Play باید نسخه Release امضاشده ساخته شود.
