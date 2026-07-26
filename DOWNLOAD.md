# تحميل وتثبيت التطبيق | Download & Install

هذا المستند يشرح كيفية الحصول على ملفات التثبيت الجاهزة (لا حاجة لأي أوامر طرفية).

## 1) من GitLab (هذا المستودع)

### عبر الإصدارات (Releases) — موصى به
1. أنشئ وسم (tag) جديدًا مثل `v1.0.0` من: **Code > Tags > New tag**.
2. ستعمل خطوط الأنابيب تلقائيًا وتنشئ إصدارًا في: **Deploy > Releases**.
3. داخل الإصدار ستجد روابط التحميل:
   - **Windows Installers (.exe / .msi)**
   - **macOS Installer (.dmg)** — يتطلب مشغّلات macOS (خطة Premium). إن لم تتوفر، استخدم GitHub Actions أدناه.

### عبر مخرجات الوظائف (Artifacts)
من **Build > Pipelines** افتح آخر خط أنابيب ناجح على الفرع الرئيسي، ثم من وظيفة `build:windows` أو `build:macos` اضغط **Download artifacts**.

## 2) من GitHub (مشغّلات مجانية لـ Windows و macOS)
1. ادفع (push/mirror) هذا المستودع إلى GitHub — ملف `.github/workflows/build.yml` جاهز.
2. عند دفع وسم `v1.0.0` سيُنشأ **GitHub Release** تلقائيًا في صفحة **Releases** مرفقًا به:
   - `*.exe` و `*.msi` لويندوز
   - `*.dmg` لماك (Apple Silicon + Intel)
3. عند أي دفع عادي للفرع الرئيسي تجد الملفات في تبويب **Actions > آخر تشغيل > Artifacts**.

## 3) التثبيت

### Windows
- نزّل ملف `.exe` (أو `.msi`) وانقر نقرًا مزدوجًا.
- إن ظهر تحذير SmartScreen: **More info > Run anyway** (إصدار غير موقّع).

### macOS
- نزّل ملف `.dmg` المناسب (Apple Silicon أو Intel) وافتحه، ثم اسحب التطبيق إلى مجلد Applications.
- عند أول تشغيل: **زر أيمن > فتح > فتح** (لأن الإصدار غير موقّع بشهادة Apple — مرة واحدة فقط).

التطبيق يعمل بالكامل دون إنترنت: قاعدة بيانات SQLite محلية تُنشأ تلقائيًا في مجلد بيانات التطبيق عند أول تشغيل.
