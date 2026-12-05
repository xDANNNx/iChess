# النشر المجاني على Cloudflare
بدون مزامنة سحابية: ارفع محتوى المجلد كما هو (حذف functions و schema.sql) والموقع يعمل كاملاً.

مع المزامنة السحابية (بدون حسابات، بمفتاح سري لكل مستخدم):
1. ارفع المجلد كله إلى GitHub (مع functions).
2. Cloudflare ← Workers & Pages ← Create ← Pages ← Connect to Git، واترك Build command فارغاً.
3. Storage & Databases ← D1 ← Create (اسمها chess-ai) ← Console ← الصق محتوى schema.sql ونفّذه.
4. مشروع Pages ← Settings ← Bindings ← Add ← D1 database ← الاسم DB بالضبط ← chess-ai.
5. Deployments ← Retry deployment.
استبدل YOUR-DOMAIN.pages.dev في index.html و robots.txt و sitemap.xml بدومينك.

## المحرك المحلي (Stockfish 19) وتبويب «المحرك»
- مجلد engine/ يحتوي محرك Stockfish 19 (WASM) يعمل داخل المتصفح بدون إنترنت وبدون حدود طلبات (نحو 1.9 ميغابايت). خدمات Lichess وchess-api احتياط فقط.
- من الإعدادات ← تبويب **⚡ المحرك** تتحكم بكل شيء: مصدر التحليل (محلي/سحابي/تلقائي)، سرعة التحليل (فوري/متوازن/عميق/مخصص)، الوقت والعمق لكل نوع تحليل، عدد الخطوط (MultiPV)، ذاكرة Hash، هامش الزمن، التحليل التلقائي، عدد الأسهم، وحدة التقييم، سرعة تفكير الخصم، معدل أخطائه، مكتبة الافتتاحيات، واختبار سرعة المحرك وإعادة تشغيله ومسح تحليلاته المحلية.
- إعدادات كل طرف (أنت / الخصم) في تبويب **🎮 الطرفان**.

## النشر على Cloudflare Pages
1. Workers & Pages ← Create ← Pages ← Upload assets.
2. ارفع ملف الـ ZIP كما هو (الملفات في جذره).
3. بعد النشر استبدل YOUR-DOMAIN.pages.dev في index.html وrobots.txt وsitemap.xml بنطاقك.
4. المزامنة السحابية (functions/ و schema.sql) تعمل فقط عند النشر عبر Git أو Wrangler مع ربط قاعدة D1؛ باقي الموقع (ومنه المحرك) يعمل بدونها.
