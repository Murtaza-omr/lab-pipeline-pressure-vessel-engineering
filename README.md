# LAB 68 — مختبر هندسة خطوط الأنابيب وأوعية الضغط
# LAB 68 — Pipeline & Pressure Vessel Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- معاينة / Preview: https://murtaza-omr.github.io/lab-pipeline-pressure-vessel-engineering/
- مستودع / Repository: https://github.com/Murtaza-omr/lab-pipeline-pressure-vessel-engineering
- منصة المختبرات الموحدة / Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى / Mortada Platform: https://murtaza-omr.github.io/

> **تعليمي فقط:** ليس تصميماً ولا فحص مطابقة كود ولا تحجيم صمام أمان معتمداً ولا بديلاً عن مهندس مرخّص. ذُكرت ASME وAPI كمراجع تعليمية فقط. كل نموذج مبسّط موسوم داخل قسمه، والعيّنة الاصطناعية موسومة.
> **Educational only:** not design, not a code-compliance check, not certified relief-valve sizing, and not a substitute for a licensed engineer. ASME and API are cited as educational references only. Every simplified model is labelled in its section, and the synthetic sample is labelled.

## الوصف / Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بملف `index.html` واحد، لوحة تحكم حية بـ14 مؤشراً، مشهد بطل أنابيب/ضغط متحرك، رسوم canvas من البيانات الحية، وصابونة AI (كرة حمراء بعينين تتبعان المؤشر/اللمس؛ أسئلة المختبر تُجاب محلياً من بياناتك الحية، والعامة عبر خدمة صابونة، بلا حقل مفتاح API أبداً)، وتصدير CSV/JSON كامل، وسجل أحداث.

A bilingual (Arabic RTL / English LTR) interactive university lab in a single `index.html`: live 14-KPI dashboard, animated pipeline/pressure hero scene, canvas charts from live data, Sabouna AI (red ball with cursor/touch-tracking eyes; lab questions answered locally from your live data, general questions via the Sabouna service, never an API-key field), full CSV/JSON export, and an event log.

### الأقسام / Sections

1. **جدار الأنبوب/الوعاء / Pipe & vessel wall** — إجهاد حلقي/طولي/فون ميزس رقيق، Lamé سميك عند السطح الداخلي، سماكة مطلوبة تعليمية `t=PR/(SE−0.6P)` + بدل تآكل، انفجار تقريبي موسوم، هامش مقابل خضوع، عمر متبقٍّ تعليمي.
2. **هيدروليكا ومضخة / Hydraulics & pump** — دارسي–فايسباخ وكولبروك تكراري، رينولدز، خسائر K، منحنى نظام، نقطة تشغيل بتنصيف عددي، قدرة/طاقة/كلفة.
3. **مطرقة مائية / Water hammer** — سرعة موجة مرنة، Joukowsky، زمن حرج 2L/a، تخفيف إغلاق بطيء مبسّط موسوم.
4. **تمدد حراري ودعامات / Thermal & supports** — تمدد حر، إجهاد مقيّد، حلقة تمدد مبسّطة موسومة، مسافة دعامات بانحناء عارضة مبسّطة موسومة.
5. **وعاء ضغط / Pressure vessel** — قشرة ورؤوس (نصف كروي/إهليجي 2:1/مسطح مبسّط موسوم)، حجم/كتلة، تقوية فتحة تعليمية مبسّطة، أرجل مبسّطة موسومة.
6. **ضغط خارجي وانبعاج / External pressure** — انهيار مرن مبسّط موسوم وحلقات تقوية تعليمية.
7. **PSV وفلنجة / PSV & flange** — مساحة فوهة غاز مبسّطة جداً موسومة (ليست تحجيماً معتمداً)، حمل هيدروستاتيكي براغي مبسّط موسوم.
8. **كلال وعمر / Fatigue & life** — S–N وMiner، نمو شق Paris تعليمي موسوم بتكامل عددي، فحص هيدروستاتيكي تعليمي.
9. **CSV صارم / Strict CSV** — `timestamp,pressure_kpa,flow_m3h`: تحقق صارم بلا تطبيع صامت، إحصائيات، تجاوزات عتبة، حجم شبه منحرف. عيّنة اصطناعية موسومة.

### أرقام افتراضية / Default numbers

إجهاد حلقي 62.5 MPa، فون ميزس Lamé ‏57.4 MPa، سماكة مطلوبة تعليمية + تآكل 9.48 mm، انفجار تقريبي موسوم 19.22 MPa، نقطة تشغيل مضخة 0.533 m³/s عند 45.9 m وقدرة 307.8 kW، اندفاع فعّال مبسّط 0.620 MPa، تمدد 72.0 mm، قشرة وعاء تعليمية 13.75 mm وحجم 20.94 m³، مساحة PSV مبسّطة جداً 617 mm²، ضرر Miner ‏0.00470.

Hoop 62.5 MPa, Lamé von Mises 57.4 MPa, educational required t + corrosion 9.48 mm, labelled approx. burst 19.22 MPa, pump operating point 0.533 m³/s at 45.9 m and 307.8 kW, simplified effective surge 0.620 MPa, expansion 72.0 mm, educational vessel shell 13.75 mm and volume 20.94 m³, very simplified PSV area 617 mm², Miner damage 0.00470.

## طريقة الاستخدام / How to use

1. افتح رابط المعاينة — لوحة الـ14 مؤشراً تظهر فوراً. / Open the preview — the 14-KPI dashboard appears immediately.
2. غيّر أي مدخل في الأقسام التسعة؛ تتحدث النتائج والرسوم والتحذيرات لحظياً. / Change any input in the nine sections; results, charts and warnings update live.
3. بدّل اللغة من الزر أعلى الصفحة (عربي RTL / English LTR). / Switch language with the top button.
4. في القسم 9 الصق CSV بالترويسة الدقيقة أو حمّل العيّنة الاصطناعية الموسومة ثم حلّل. / In section 9 paste CSV with the exact header or load the labelled synthetic sample, then analyse.
5. اسأل صابونة AI (الكرة الحمراء) عن بياناتك الحية أو سؤالاً عاماً. / Ask Sabouna AI (the red ball) about your live data or a general question.
6. صدّر CSV/JSON من لوحة التحكم. / Export CSV/JSON from the dashboard.

## التواصل / Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MIT License
