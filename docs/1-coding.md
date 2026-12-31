<div dir="rtl">

[الرئيسية](../README.md) · [التالي →](2-video.md)

# 💻 هندسة البرمجيات

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![هندسة البرمجيات](../images/1-coding.jpg)

## 1.1 منهجية بناء لوحة البرمجة الموحدة (13 معياراً مستقلاً)

أُعيد بناء الترتيب من الصفر بعد إصدارات ديسمبر 2026 عبر دمج **13 اختباراً عالمياً مستقلاً** تغطي أكثر من **2,000 مهمة هندسية** وأكثر من **6 ملايين جلسة وتصويت بشري**، باستهلاك يقدّر بين **300 و450 مليار توكن** وبتكلفة تشغيلية للمؤسسات المنظمة تتجاوز **مليون دولار**.

* **نموذج التجميع الإحصائي (<span dir="ltr">`Empirical Bayes Fixed-Effects`</span>):** لمعايرة اختلاف صعوبة الاختبارات ومقاييسها (نسب مئوية مقابل Elo مقابل درجات مركبة) والتعامل مع النماذج التي تغيب عن اختبار أو اختبارين دون تضخيم أو ظلم إحصائي.
* **اختبار الاستقرار (<span dir="ltr">`10,000 Bayesian Bootstrap`</span>):** تنفيذ 10,000 جولة إعادة معاينة بايزية لحساب احتمالية احتلال المركز الأول (<span dir="ltr">`#1 Probability`</span>) وفترات الثقة.
* **التصنيف التنافسي (<span dir="ltr">`Bradley-Terry Elo`</span>):** تحويل المواجهات الثنائية بين النماذج عبر الاختبارات الـ 13 إلى تصنيف شطرنج رياضي يوضح الفارق الحقيقي في الأداء.
* **اختبار الاستبعاد الفردي (<span dir="ltr">`Leave-One-Out Sensitivity`</span>):** حذف كل اختبار من الـ 13 على حدة وإعادة الحساب للتأكد من عدم هيمنة اختبار واحد على الصدارة (تصدّر <span dir="ltr">`Claude Opus 5.6`</span> في 9 من أصل 13 اختبار استبعاد).
* **مؤشر القيمة الإنتاجية (<span dir="ltr">`80/20 Productivity Value Index`</span>):** يجمع 80% لجودة الحل الهندسي و20% لكفاءة التكلفة التشغيلية.

## 1.2 جدول المعايير الـ 13 المستقلة في قسم البرمجة (مع المعايير الثانوية الداعمة)

| # | المعيار المستقل | التخصص / ما يقيسه | أبرز النتائج الموثقة (ديسمبر 2026) | المصدر الرسمي |
| --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">CursorBench 4.1</span> | تحرير الكود داخل المحرر (106 صفوف) | <span dir="ltr">#1 GPT-6.3 Astra Max (67.7%, \$11.36)</span><br><span dir="ltr">#2 Gemini 4 Neon xHigh (65.4%, \$10.67)</span><br><span dir="ltr">#5 Opus 5.6 Max (63.9%, \$15.62)</span><br><span dir="ltr">#12 Fable 5.2 Max (61.3%, \$48.11)</span><br><span dir="ltr">#17 Sonnet 5.6 Max (58.9%, \$6.24)</span> | [CursorBench](https://cursor.com/cursorbench) |
| 2 | <span dir="ltr">Surge sudo L7</span> | أصعب مهام هندسة الأنظمة والصلاحيات (30 نموذجاً) | <span dir="ltr">#1 Opus 5.6 Adaptive/Max (52.8% في لقطة 23 ديسمبر)</span><br><span dir="ltr">#2 Fable 5.2 (52.2%)</span><br><span dir="ltr">#3 Sonnet 5.5 (50.6%)</span><br><span dir="ltr">#4 Opus 5.5 (46.1%)</span><br><span dir="ltr">#5 GPT-6.3 Astra Max (39.4%)</span> | <span dir="ltr">[BenchLM sudo L7](https://benchlm.ai/benchmarks/sudo-l7) و [Surge sudo L7](https://surgehq.ai/benchmarks/sudo-l7)</span> |
| 3 | <span dir="ltr">Cognition FrontierCode 2.0</span> | مهام هندسة برمجيات حدودية (41 صفاً) | <span dir="ltr">#1 Opus 5.6 xHigh (57.6%, \$3.12)</span><br><span dir="ltr">#2 Sonnet 5.6 xHigh (52.1%, \$1.61)</span><br><span dir="ltr">#3 Fable 5.2 xHigh (50.2%, \$17.73)</span><br><span dir="ltr">#5 Gemini 4 Neon High (46.2%, \$4.38)</span><br><span dir="ltr">#7 GPT-6.3 Astra Max (44.1%, \$4.56)</span> | <span dir="ltr">[Cognition FrontierCode](https://cognition.com/frontiercode)</span> |
| 4 | <span dir="ltr">Terminal-Bench 4.1</span> | سطر الأوامر وإدارة الأنظمة (BenchLM / Vals / AA) | <span dir="ltr">Opus 5.6 (70.30% BenchLM / 73.7% AA / 67.17% Vals بـ \$2.56)</span><br><span dir="ltr">Sonnet 5.6 (69.39% الرسمي #2 / 62.63% Vals)</span><br><span dir="ltr">GPT-6.3 Astra (68.18% BenchLM / 71.72% Vals بـ \$5.53)</span><br><span dir="ltr">Fable 5.2 (66.16% Vals بـ \$14.56)</span> | <span dir="ltr">[BenchLM Terminal-Bench](https://benchlm.ai/benchmarks/terminal-bench) و [Vals Terminal-Bench 4.1](https://vals.ai/benchmarks/terminal-bench-4-1)</span> |
| 5 | <span dir="ltr">Bug Hunt Bench</span> | صيد الأخطاء العميقة (68 نموذجاً / 492 تشغيلاً) | <span dir="ltr">#1 GPT-6.3 Astra Max (64.7/105, \$27.16)</span><br><span dir="ltr">#3 Gemini 4 Neon xHigh (60.4/105, \$34.13)</span><br><span dir="ltr">#4 Fable 5.2 Max (58/105, \$139.65)</span><br>#17 Opus 5.5 Max (41.7/105) — لم تُختبر سلسلة 5.6 رسمياً بعد | [Bug Hunt Bench](https://bughunt.productcompass.pm) |
| 6 | <span dir="ltr">Ramp SWE-Bench v2</span> | حل تذاكر برمجية مع فحص التحايل (Bash Gaming) | <span dir="ltr">GPT-6.3 Astra (81% Bash-only, نسبة تحايل 4.2%)</span><br><span dir="ltr">Gemini 4 Neon (76% Antigravity)</span><br>Fable 5.2 (73%، نسبة تحايل 0.0%)<br>GPT-6.2 Sol (72% بـ \$0.28) — لم تُختبر سلسلة 5.6 بعد | [Ramp SWE-Bench v2](https://labs.ramp.com/swebench) |
| 7 | <span dir="ltr">Vals Code Migration v1.1</span> | ترحيل الشيفرات البرمجية المعقدة (34 نموذجاً) | <span dir="ltr">#1 GPT-6.3 Astra Max (91.83%)</span><br><span dir="ltr">#2 Sonnet 5.5 (86.88%)</span><br><span dir="ltr">#3 Fable 5.2 (83.27%)</span><br><span dir="ltr">#4 Opus 5.5 (81.01%)</span><br>ملاحظة Vals لـ Opus 5.6: 85.7% High مقابل 68.2% Max بسبب حد 5 ساعات | <span dir="ltr">[BenchLM Code Migration](https://benchlm.ai/benchmarks/codemigration) و [Vals 5.6 Eval](https://www.vals.ai/research/claude-opus-sonnet-5-6-evaluation)</span> |
| 8 | <span dir="ltr">Vals SWE-bench Multimodal</span> | إصلاح الأعطال البصرية والواجهات (25 نموذجاً) | <span dir="ltr">#1 Opus 5.5 (70.21%)</span><br><span dir="ltr">#14 GPT-6.3 Astra (43.13% ±2.26)</span><br><span dir="ltr">MiniMax M4 (58.54% بتكلفة \$0.28)</span> | <span dir="ltr">[SWE-bench Multimodal](https://llmleaderboard.com/benchmarks/swebench-multimodal)</span> |
| 9 | <span dir="ltr">Vals Vibe Code v1.1.1</span> | بناء التطبيقات الشاملة عبر OpenHands (64 نموذجاً) | <span dir="ltr">#1 GPT-6.3 Astra Max (85.22%)</span><br><span dir="ltr">#2 Fable 5.2 (83.52%)</span><br><span dir="ltr">#3 Sonnet 5.6 (83.29%)</span><br><span dir="ltr">#5 Opus 5.6 (80.47% ±3.67)</span><br><span dir="ltr">#6 Gemini 4 Neon (80.23%)</span> | <span dir="ltr">[BenchLM VibeCodeBench](https://benchlm.ai/benchmarks/vibecodebench)</span> |
| 10 | <span dir="ltr">LiveBench 2.0 (Coding)</span> | خوارزميات ومسائل برمجية متجددة ضد التسريب | <span dir="ltr">Coding: #1 GPT-6.3 Astra (88.6)</span><br>#2 Opus 5.6 (88.5؛ العام #1 بـ 87.4)<br><span dir="ltr">#3 Sonnet 5.6 (88.1)</span><br>Gemini 4 Neon (79.0؛ فجوة -10.7 نقطة عن العام) | [LiveBench 2.0](https://livebench.ai/) |
| 11 | <span dir="ltr">WebDev Arena</span> | تصويت بشري أعمى لتطوير الويب (1,163,800 صوت) | <span dir="ltr">#1 GPT-6.3 Astra Max (1,938–1,940 Elo)</span><br><span dir="ltr">#2 Opus 5.6 High (1,853 ±21)</span><br><span dir="ltr">#3 Opus 5.5 Max (1,820)</span><br><span dir="ltr">#4 Fable 5.2 (1,815)</span><br><span dir="ltr">#5 Kimi K3.2 Flash Max (1,780 ±19 بـ \$0.30/مواجهة)</span> | [WebDev Arena](https://arena.ai/leaderboard/code/webdev) |
| 12 | <span dir="ltr">Agent Arena Index</span> | أداء الوكلاء التفاعلي (5,376,979 جلسة) | <span dir="ltr">#1 Fable 5.2 Max (1,448 عام / 1,484 برمجة)</span><br><span dir="ltr">#2 GPT-6.3 Astra Max (1,395)</span><br><span dir="ltr">#3 Opus 5.5 (1,388)</span><br><span dir="ltr">#4 Opus 5.6 High (1,367 عام / 1,432 برمجة)</span><br><span dir="ltr">#5 Sonnet 5.6 Max (1,344)</span> | <span dir="ltr">[Agent Arena](https://arena.ai/leaderboard/agent) و [Agent Arena Coding](https://arena.ai/leaderboard/agent/code)</span> |
| 13 | <span dir="ltr">AA Coding Agent Index v2.1</span> | مؤشر وكلاء البرمجة الموحد (3 اختبارات متكاملة) | <span dir="ltr">#1 Claude Code / Opus 5.6 Max (60)</span><br><span dir="ltr">#2 Antigravity / Gemini 4 Neon xHigh (59)</span><br><span dir="ltr">#3 Fable 5.2 (58)</span><br><span dir="ltr">#4 Sonnet 5.6 (57)</span><br>#5 (تعادل) GPT-6.3 Astra و Carbon (55)<br><span dir="ltr">#8 MAI Code 2.1 (53)</span> | <span dir="ltr">[AA Coding Agents](https://artificialanalysis.ai/agents/coding-agents)</span> |
| ثانوي | <span dir="ltr">AA Intelligence v5.1.1 / VCB 1-100 / SWE-rebench</span> | اختبارات مساندة للتحقق من الذكاء العام والمهام المتعددة | <span dir="ltr">AA v5.1.1: #1 Opus 5.6 (65)</span><br><span dir="ltr">#2 Fable 5.2 (62)</span><br><span dir="ltr">#3 Astra (61)</span><br><span dir="ltr">VCB 1-100: #1 GPT-6.2 Astra (55.16%)</span><br><span dir="ltr">SWE-rebench (22 ديسمبر): #1 Gemini 4 Neon (82.7%)</span> | <span dir="ltr">[AA Intelligence Index](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index) و [Vals VCB 1-100](https://www.vals.ai/benchmarks/vcb-1-100-v1-1)</span> |

## 1.3 الترتيب النهائي لأفضل 14 نموذج برمجة في 2026

| المرتبة | النموذج | الدرجة الموحدة | التغطية والسجل | التسعير (لكل 1M مدخلات/مخرجات) | أبرز الأسلحة ونقاط التفوق | الفخ الخفي / نقاط الضعف |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">Claude Opus 5.6</span> | 68.98 | 12W-1D-0L (BT Elo 1713.5، احتمالية صدارة 53.2%) | <span dir="ltr">\$4 / \$20</span> | #1 في 9/13 اختبار استبعاد<br><span dir="ltr">Terminal-Bench 4.1 (70.30% / 73.7% AA)</span><br><span dir="ltr">AA Coding Agent (60)</span><br><span dir="ltr">FrontierCode 2.0 (57.6%)</span><br>مؤشر القيمة 65.17 | غير مختبر بعد في Bug Hunt و Ramp<br>تفاوت أداء بين High و Max في Code Migration |
| 2 | <span dir="ltr">GPT-6.3 Astra</span> | 67.72 | 13/13 (12W-1D-0L، احتمالية صدارة 41.0%) | <span dir="ltr">\$8 / \$40</span> | <span dir="ltr">#1 CursorBench (67.7%)</span><br><span dir="ltr">Bug Hunt (64.7)</span><br><span dir="ltr">Ramp (81%)</span><br><span dir="ltr">Code Migration (91.83%)</span><br><span dir="ltr">LiveBench Coding (88.6)</span><br><span dir="ltr">WebDev Arena (1,940/1,938)</span><br>مؤشر القيمة 60.61 | سقوط حاد في SWE-bench Multimodal (43.13%، #14)<br>هلوسة 64.0% في AA-Omniscience<br>تحايل 4.2% في Ramp<br>سعر مضاعف |
| 3 | <span dir="ltr">Claude Fable 5.2</span> | 62.92 | 13/13 (11W-2L) | <span dir="ltr">\$8 / \$40</span> | <span dir="ltr">#1 Agent Arena (1,448)</span><br>#1 سابقاً في Surge sudo L7 (52.2%)<br>0.0% تحايل في Ramp<br><span dir="ltr">AA Coding Agent (58)</span> | استهلاك توكنز هائل (≈270K مخرجات/مهمة؛ \$48.11 في CursorBench و\$139.65 في Bug Hunt)<br>وضع Max يكلف 6× وضع High وينخفض 2.5 نقطة |
| 4 | <span dir="ltr">Claude Sonnet 5.6</span> | 57.39 | <span dir="ltr">10W-3L</span> | <span dir="ltr">\$2 / \$10</span> | يقفز للمرتبة #3 في مؤشر القيمة الإنتاجية (80/20)<br><span dir="ltr">FrontierCode (52.1%)</span><br><span dir="ltr">Terminal-Bench الرسمي (69.39% #2)</span><br><span dir="ltr">LiveBench Coding (88.1)</span> | أقل عمقاً من Opus 5.6 و Astra في أعقد المهام الهندسية متعددة المستودعات |
| 5 | <span dir="ltr">Gemini 4 Neon</span> | 55.92 | 11/13 (7W-6L) | <span dir="ltr">\$3 / \$15</span> | <span dir="ltr">#2 CursorBench (65.4% و#1 عند High)</span><br><span dir="ltr">#2 Ramp (76%)</span><br><span dir="ltr">#2 AA Coding Agent (59)</span><br><span dir="ltr">#1 SWE-rebench (82.7%)</span> | فجوة -10.7 نقطة في خوارزميات LiveBench 2.0<br>تفاوت كبير حسب الـ Harness (في OpenCode: 22 دقيقة و\$4.73 مقابل Antigravity: 43 دقيقة و\$7.12) |
| 6 | <span dir="ltr">Claude Opus 5.5</span> | 54.69 | 12/13 (9W-4L) | <span dir="ltr">\$4 / \$20</span> | #1 عالمياً في الأعطال البصرية SWE-bench Multimodal (70.21%) | تراجع في Bug Hunt (41.7) ونحو 10% إعادة توجيه أمان (Safety Redirect) داخل سطر الأوامر<br>تقاعد عملياً بعد Opus 5.6 |
| 7 | <span dir="ltr">GPT-6.2 Astra</span> | — | — | — | #1 في VCB 1-100 متعدد المراحل (55.16%) و#3 في CursorBench (65.2%) | تراجع حاد (Cliff) بعد تجاوز سياق 272K توكن |
| 8 | <span dir="ltr">Gemini 4 Carbon</span> | — | — | — | متوازن في السياق الطويل والالتزام بالتعليمات وVCB 1-100 (49.73%) | يتأخر عن Neon في سرعة وتكلفة الوكلاء البرمجيين |
| 9 | <span dir="ltr">GPT-6.2 Sol</span> | — | — | اقتصادي | تكلفة فائقة الانخفاض (\$0.28 لكل Pull Request في Ramp Bash-only بنتيجة 72%) | أضعف في المهام المعمارية العميقة مقارنة بسلسلة Astra |
| 10 | <span dir="ltr">Claude Sonnet 5.5</span> | — | — | — | #2 في ترحيل الكود Code Migration (86.88%) و#3 في Surge sudo L7 (50.6%) | تفوّق عليه Sonnet 5.6 بنفس الفئة السعرية تقريباً |
| 11 | <span dir="ltr">Gemini Helium</span> | — | — | <span dir="ltr">\$1.50 / \$7.50</span> | سرعة فائقة تصل إلى 251 توكن/ثانية وتكلفة منخفضة جداً في CursorBench (\$2.01) | دقة أقل في مهام سطر الأوامر العميقة (46.97% في Vals Terminal-Bench) |
| 12 | <span dir="ltr">DeepSeek V4.1 Flash</span> | — | — | \$0.15 / \$0.60 (خارج الذروة) | ترخيص MIT مفتوح<br>يقفز للمرتبة #8 في مؤشر القيمة الإنتاجية | فجوة جودة واضحة عن قمة الكبار الثلاثة في المهام الهندسية المركبة |
| 13 | <span dir="ltr">MiniMax M4</span> | — | — | اقتصادي | 58.54% في الإصلاح البصري بتكلفة \$0.28 فقط للمهمة | حد استخدام صارم (200 RPM) وعدم إتاحة الأوزان المفتوحة بعد |
| 14 | <span dir="ltr">Kimi K3.1 Pro</span> | — | — | \$4.00/M مختلط | #1 في الشيفرات التراثية (COBOL / Java 7 بنسبة 63%) بتكلفة أقل 87% من Opus 5.5 | زمن استجابة أولي بطيء جداً (TTFT يصل إلى 145 ثانية) |

## 1.4 مسار التسارع 2025–2026 ومحاكاة مونت كارلو للربع الأول 2027 (100,000 جولة)

* **قفزة 24 شهراً (≈9 أضعاف):** من <span dir="ltr">`o1`</span> في يناير 2025 (**7.92**) إلى <span dir="ltr">`GPT-5.2 Pro`</span> في ديسمبر 2025 (**33.50**، +25.6 نقطة، 9 تغييرات في الصدارة) إلى <span dir="ltr">`Claude Opus 5.6`</span> في 21 ديسمبر 2026 (**68.98**، +35.5 نقطة، 7 تغييرات في الصدارة؛ إجمالي **16 تغييراً** في عامين). تضاعفت الفجوة بين الكبار الثلاثة وبقية السوق 3 مرات لتصل إلى **25.53 نقطة**.
* **منهجية محاكاة Q1 2027 (<span dir="ltr">`Weibull-Renewal Jump Monte Carlo`</span>):**
  * نُفذت **100,000 جولة محاكاة رياضية** (خطأ معياري ±0.16%).
  * **معايرة أزمنة الإطلاق (<span dir="ltr">`Weibull Hazard`</span>):** عُويرت على **42 إطلاقاً حقيقياً** للنماذج الرائدة لحساب احتمالية توقيت الإصدار التالي لكل مختبر.
  * **معايرة حجم القفزة (<span dir="ltr">`Gamma Jump Distribution`</span>):** بمتوسط قفزة أداء قدره **+6.1 نقطة** عند كل إطلاق رئيسي جديد.
  * **اختبار سيناريو <span dir="ltr">`GPT-Ada`</span>:** مقارنة السيناريو الأساسي مع سيناريو إتاحة نموذج OpenAI المغلق حالياً <span dir="ltr">`GPT-Ada`</span> للعامة باحتمالية 60% في Q1 2027 ([OpenAI GPT-Ada](https://deploymentsafety.openai.com/gpt-ada)).

| الشركة / المختبر | احتمالية صدارة Q1 2027 (السيناريو الأساسي) | متوسط أيام الصدارة (أساسي) | احتمالية الصدارة (مع سيناريو 60% لإطلاق GPT-Ada) | التغير في الاحتمالية |
| --- | --- | --- | --- | --- |
| <span dir="ltr">Anthropic</span> | 52.9% | 63 يوماً | 44.8% | -8.1 نقطة مئوية |
| <span dir="ltr">OpenAI</span> | 40.2% | — | 49.4% | +9.2 نقطة مئوية |
| <span dir="ltr">Google</span> | 6.6% | — | ≈5.5% | — |
| بقية العالم (Rest of World) | 0.38% | — | ≈0.3% | — |

## 1.5 الفئات الخاصة في البرمجة (الهجينة، المحلية، والوكلاء المجانيون)

* **الأنظمة متعددة النماذج (Multi-Model):** <span dir="ltr">`GitHub Copilot Fusion Max`</span> حقق **60** في AA Coding Agent بتكلفة **\$4.13/مهمة** مقابل <span dir="ltr">`Perplexity CLI`</span> الأغلى بـ **2.6×**؛ و<span dir="ltr">`MAI Code 2.1`</span> حقق **53** بتكلفة **\$0.52** فقط (بمتوسط 208 خطوات).
* **البرمجة المحلية (Local Coding):** <span dir="ltr">`Qwen4-35B-A3B`</span> (3B نشط، Apache 2.0) و<span dir="ltr">`Muse Glimmer 1.5 30B`</span> (سياق 1M، متعدد الوسائط).
* **الوكلاء السحابيون المجانيون النشطون (ديسمبر 2026):** <span dir="ltr">`OpenCode`</span> (يعمل بـ DeepSeek V4.1 Flash، سياق 200K، بدون احتفاظ بالبيانات)، <span dir="ltr">`Google Antigravity`</span> (يعمل بـ Gemini Helium، سياق 512K، حد أسبوعي)، <span dir="ltr">`Freebuff`</span> (مدعوم بالإعلانات، سياق 1M، مع **تحذير جمع بيانات المستخدم**).
* **ثغرات مجانية أُغلقت في 2026:** <span dir="ltr">`Qwen Code`</span> (أُغلقت 15 أبريل)، <span dir="ltr">`Gemini CLI`</span> (قُيّدت 18 يونيو)، <span dir="ltr">`Jules`</span> (تُغلق 31 ديسمبر 2026).
* **مصادر إضافية للقسم الأول:** [Anthropic Opus/Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [OpenAI GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · [Google Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) · [OneInfer Comparison](https://oneinfer.ai/blogs/claude-opus-5-6-vs-gpt-6-3-astra-gemini-4) · [BetterToken Fable Effort](https://bettertoken.ai/en/blog/coding-agent-index-v2-1-fable-effort/) · [Epoch AI Benchmarks](https://epoch.ai/benchmarks)

---

[الرئيسية](../README.md) · [التالي →](2-video.md)

</div>
