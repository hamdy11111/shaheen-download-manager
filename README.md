# SHAHEEN Download Manager · شاهين

مدير تحميل لويندوز بواجهة عربية: تحميل متعدد الاتصالات، استئناف بعد الانقطاع، طوابير وجدولة،
وتنزيل الفيديو والصوت من يوتيوب وتيك توك وإنستجرام وغيرها بزر فوق الفيديو مباشرة.

A Windows download manager with an Arabic-first interface (English and Turkish too): multi-connection
downloads, safe resume, queues and scheduling, and video/audio from YouTube, TikTok, Instagram and more
through a button on the video.

## التحميل · Download

**[آخر إصدار · Latest release](https://github.com/hamdy11111/shaheen-download-manager/releases/latest)**: شغّل
`SHAHEEN-Download-Manager-x.y.z-x64-setup.exe` (لكل مستخدم، لا يحتاج صلاحيات المسؤول · per user, no admin rights).

- الملف غير موقّع رقميًا بعد، فقد يظهر تحذير SmartScreen: *More info* ← *Run anyway*.
  The installer is not code-signed yet; SmartScreen may warn: *More info* → *Run anyway*.
- تحقّق من الملف ببصمة `SHA256SUMS.txt` في صفحة الإصدار · Verify it against `SHA256SUMS.txt` on the release page.
- يتطلب WebView2 (موجود في ويندوز 11) · Requires WebView2 (included in Windows 11).

## التحديثات · Updates

من الإصدار 2.1.1 يتحقق شاهين من هذه الصفحة تلقائيًا ويعرض "تحديث متاح". لا يُثبَّت إلا مثبّت
موقّع بمفتاح المشروع، والتوقيع مرتبط برقم الإصدار.

From 2.1.1 on, SHAHEEN checks this page and offers new versions. It installs only installers signed
with the project key, and each signature is bound to its version.

## إضافة المتصفح · Browser extension (Chrome / Edge)

1. شاهين ← الإعدادات ← تكامل المتصفح ← **تفعيل جسر المتصفح**.
2. `chrome://extensions` ← **Developer mode** ← **Load unpacked** ← اختر
   `%LOCALAPPDATA%\SHAHEEN Download Manager\browser-extension\chromium`
3. افتح أي فيديو، وسيظهر زر **تحميل بشاهين** فوقه.

After updating SHAHEEN, press the reload button on the extension in `chrome://extensions`.

## الخصوصية والأمان · Privacy & security

- لا يقرأ شاهين ملفات تعريف الارتباط (الكوكيز) أو كلمات المرور من المتصفح، ولا يشغّل أي ملف تم تنزيله.
  SHAHEEN never reads browser cookies or passwords and never runs downloaded files.
- محركات الوسائط (yt-dlp وFFmpeg وDeno) تُنزَّل من صفحاتها الرسمية، ويُتحقق من بصمة SHA-256 لكل ملف قبل استخدامه.
  Media engines (yt-dlp, FFmpeg, Deno) come from their official release pages and are checked against the
  publisher's SHA-256 before use.
- لا يتجاوز أي حماية DRM، ولا يحمّل محتوى يتطلب تسجيل دخول.
  No DRM circumvention; content that needs a login is not downloaded.

هذا المستودع لنشر الإصدارات فقط · This repository hosts releases only.
