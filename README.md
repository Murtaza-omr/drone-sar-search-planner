# مخطّط أنماط بحث وإنقاذ المسيّرات | Drone SAR Search Pattern Planner

![Drone SAR Search Pattern Planner](assets/banner.svg)

[![Live Demo](https://img.shields.io/badge/Live-Demo-22d3ee?style=for-the-badge)](https://murtaza-omr.github.io/drone-sar-search-planner/) [![Stars](https://img.shields.io/github/stars/Murtaza-omr/drone-sar-search-planner?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/drone-sar-search-planner)

**المبرمج مرتضى | Programmer Mortada**

🔴 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/drone-sar-search-planner/

## العربية

أداة تخطيط حقيقية لمهام بحث وإنقاذ بالطائرات المسيّرة، مبنية على أنماط IAMSAR الأربعة: المسار المتوازي (PS)، الخط الزاحف (CS)، المربع المتوسّع (SS)، والبحث القطاعي (VS). منتشرة لدى فرق الإنقاذ في أمريكا وأوروبا ونادرة بالعربية في الشرق الأوسط.

### ما يحسبه فعلياً
- عرض الكنس W من بصمة الكاميرا (`2·AGL·tan(HFOV/2)`) × عامل كشف فعّال، أو يدوياً من جداول IAMSAR.
- عامل التغطية `C = W/S` والتباعد `S = W/C` (IAMSAR مجلد II، فصل 5).
- احتمالية الكشف POD بثلاثة نماذج Koopman/Frost: مكعب عكسي `erf(√π·C/2)`، عشوائي `1−e^(−C)`، مدى محدد `min(C,1)` — تقدير نموذجي معلن، لا ضمان.
- زمن كل رجل مصحَّحاً بالريح مع تثبيت المسار (crab): `√(Va²−Vcross²)+Valong`، وتنبيه إن تجاوزت الريح العرضية سرعة الهواء.
- لوحة تحكم بارزة بـ12 مؤشراً حياً، خريطة مسار متحركة بشريط كنس حقيقي، مقارنة الأنماط الأربعة، منحنى POD مقابل C، جدول أرجل، وبطاريات لازمة بعد الاحتياطي.
- تصدير GPX / KML / CSV / JSON ونسخ ملخص، وحفظ مهام على الجهاز.
- مساعد «صابونة AI» داخل المشروع يشرح ويقرأ خطتك الحالية، والأسئلة العامة عبر خدمة صابونة — دون أي مفتاح API منك.

### طريقة الاستخدام
1. اختر النمط حسب ثقتك بنقطة الارتكاز.
2. أدخل أبعاد المنطقة واتجاهها والارتفاع والسرعة والبطارية.
3. حدّد عرض الكنس (كاميرا أو يدوي) وحرّك عامل التغطية C وراقب POD مقابل الزمن والبطاريات.
4. أدخل الريح ونقطة الارتكاز (خطا العرض والطول).
5. شغّل المسار، قارن الأنماط، ثم صدّر أو احفظ.

> أداة تخطيط فقط: تحقق من قوانين الطيران المحلية وتصاريح منطقة البحث قبل أي طيران.

## English

A real drone search-and-rescue planning tool built on the four IAMSAR patterns: Parallel Track (PS), Creeping Line (CS), Expanding Square (SS) and Sector Search (VS). Common with SAR teams in the US and Europe, rare in Arabic in the Middle East.

### What it really computes
- Sweep width W from camera footprint (`2·AGL·tan(HFOV/2)`) × effective detection factor, or manually from IAMSAR tables.
- Coverage factor `C = W/S` and spacing `S = W/C` (IAMSAR Vol II, ch. 5).
- Probability of detection with three Koopman/Frost models: inverse-cube `erf(√π·C/2)`, random `1−e^(−C)`, definite-range `min(C,1)` — a labelled model estimate, not a guarantee.
- Wind-corrected, track-held leg times (crab): `√(Va²−Vcross²)+Valong`, flagged when crosswind exceeds airspeed.
- Prominent dashboard with 12 live indicators, animated track map with the real sweep strip, four-pattern comparison, POD-vs-C curve, leg table, batteries after reserve.
- GPX / KML / CSV / JSON export, copyable summary, on-device saved missions.
- Built-in **Sabouna AI** assistant that explains and reads your current plan; general questions via the Sabouna service — no API key from you.

### How to use
1. Pick the pattern by datum confidence.
2. Enter area size/heading, altitude, speed and battery.
3. Set sweep width (camera or manual), slide coverage C, watch POD vs time/batteries.
4. Enter wind and datum lat/lon.
5. Play the track, compare patterns, then export or save.

> Planning tool only: check local flight law and search-area permission before flying.

---
**المبرمج مرتضى | Programmer Mortada** · مشروع يومي — هندسة طائرات مسيّرة
