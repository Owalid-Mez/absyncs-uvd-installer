# ABSyncs UVD — نظام التخزين الافتراضي الموحد متعدد الأقراص (ويندوز ولينكس)

🌐 **اللغات:** [English](README.md) | [Français](README.fr.md) | **العربية**

يوفر إصدار **ABSyncs UVD** محركاً متكاملاً لتشغيل **أقراص افتراضية متعددة متزامنة** على أنظمة **Windows** و **Linux** باستخدام تقنية ABSyncs الأصلية للأقراص الافتراضية.

اربط أقراصك المحلية ومجلدات **SMB** و **NFSv3** و **FTP و SFTP** وخوادم **WebDAV** وسحابة **S3** وحسابات **Google Drive** و **OneDrive** و **Dropbox** في وضع النسخ المتطابق (**Mirror**) أو التجميع الموحد (**Pool**) مع تسريع **Turbo Copy**. اتصال FTP غير مشفر، لذا استخدمه على شبكات موثوقة فقط.

---

## مزايا UVD

- **أقراص افتراضية غير محدودة في نفس الوقت:** كل قرص له حرف أو نقطة توصيل مستقلة وفهرس SQLite خاص ووضع عمل مستقل.
- **10 بروتوكولات للسحابة و NAS:** يدعم Local و SMB و NFSv3 و FTP و SFTP و WebDAV و S3 بالإضافة إلى **Google Drive** و **OneDrive** و **Dropbox** بتسجيل دخول OAuth 2.0 مباشر.
- **نسخة خوادم لينكس (`absyncs-uvd`):** متوفرة كحزمة `.deb` و `.tar.gz` وخدمة `systemd`.
- **دليل إعداد وجهات التخزين:** [ABSyncs UVD](docs/ABSyncs-UVD-Destination-Setup-Guide.md)
- **فترة تجريبية 14 يوماً وبنفس نظام التراخيص RSA-2048:** أقراص ووجهات غير محدودة لمدة 14 يوماً، ثم قرص واحد ووجهتان مجاناً حتى تفعيل الترخيص.

---

## البدء السريع

### Windows

استخدم ملف التثبيت لإعداد التطبيق ومتطلب محرك الأقراص الافتراضي: `ABSyncs-UVD-Setup-1.0.3.exe`.

تتوفر الملفات المحمولة داخل `windows/`: الواجهة `absyncsuvd_ui.exe` وأداة الأوامر `abs_cli.exe`.

### Linux (Debian / Ubuntu)

```bash
sudo dpkg -i ./absyncs-uvd_1.0.3_amd64.deb
absyncs-uvd init
absyncs-uvd doctor
```

أو فك ضغط `absyncs-uvd-1.0.3-linux-amd64.tar.gz` وشغّل `install.sh`. إصدار Linux يوفر CLI والخدمة؛ الواجهة الرسومية متاحة على Windows فقط.

الأدلة: `docs/ABSyncs-UVD-CLI-Guide.md` و`docs/ABSyncs-UVD-Destination-Setup-Guide.md` و`docs/ABSyncs-User-Guide.md`.



- **البريد الإلكتروني:** `Walid.ouadfeul@gmail.com`
- **الهاتف:** `0541 12 05 39` (`+213 541 12 05 39`)
- **الموقع الرسمي:** [https://absyncs.xyz](https://absyncs.xyz)
- **المطور:** ouadfeul walid — جميع الحقوق محفوظة © 2026 ABSyncs Software



