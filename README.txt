====================================================================
 SASUKE WIRE CLIENT — الموقع كامل (HTML + كل ملفات JS/CSS)
====================================================================

شنو هذا؟
هذا الموقع client.sasuke-wire.shop كامل، منزّل بكل ملفاته ويتشتغل أوفلاين
بدون إنترنت: افتح index.html بأي متصفح وبيطلع لك نفس الواجهة.

ليش ما نزل من الموقع مباشرة؟
الموقع محمي بـ Cloudflare (تحقق "Are you human" + حجب للاتصالات الآلية)،
فتم استرجاع النسخة الكاملة من أرشيف الويب بتاريخ 2026-10-10.

محتويات المجلد:
  index.html              الصفحة الرئيسية جاهزة للتشغيل محلياً (مسارات نسبية)
  index.original.html     نفس الصفحة بالكود الأصلي كما نزلت من السيرفر
  preview.png             لقطة شاشة للواجهة
  _next/static/chunks/    ملفات الجافاسكربت والـ CSS الأصلية (المبنية/production)
  src-beautified/         نفس الملفات بس منسّقة ومقروءة (الكود مفهوم للتعديل)
  brand/sasuke-wire-logo.png  الشعار
  icon.png                الأيقونة

التقنية المستخدمة بالموقع:
  - Next.js (App Router) + Turbopack
  - React 19
  - Tailwind CSS
  - خطوط: Tektur / Chakra Petch / JetBrains Mono / Reem Kufi / IBM Plex Sans Arabic
  - واجهة عربي/إنجليزي (RTL + LTR)
  - الاستضافة: Caddy + Cloudflare

الصفحة الرئيسية = بوابة دخول بمفتاح (Access Key):
  "NO ACCOUNT. NO PASSWORD. JUST YOUR KEY." — خانة KEY + زر PASTE + زر UNLOCK
  ملاحظة: رسالة "we're doing maintenance" موجودة بالكود، وتظهر حسب إعداد السيرفر.

مسار الـ API اللي يستخدمه الواجهة:
  /api/events   /api/features   /api/happ   /api/logout   /api/redeem

ملاحظات مهمة:
  - هذا هو كود الواجهة (frontend) فقط. منطق السيرفر والـ API مو موجودين
    لأنهم على السيرفر ومحميين. تقدر تشوف المسارات بس، مو الكود الداخلي.
  - الملفات مضغوطة (minified) لأنها نسخة الإنتاج؛ النسخة المنسّقة بملف
    src-beautified تقدر تقرأها وتعدّل عليها.
  - ما تشغّل index.html مباشرة بالضغط المزدوج؟ شغّل سيرفر محلي:
        python3 -m http.server 8000
    وبعدها افتح  http://localhost:8000

تاريخ السحب: 2026-12-08
====================================================================


SASUKE WIRE custom frontend: purple theme, updated Sasuke logo, brand name, and SASK key placeholder. This archive is a static frontend export; key validation, admin controls, maintenance state, and key issuance still require a backend/API and database.
