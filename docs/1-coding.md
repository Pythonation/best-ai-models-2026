<div dir="rtl">

[الرئيسية](../README.md) · [التالي →](2-video.md)

# 💻 هندسة البرمجيات

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![هندسة البرمجيات](../images/1-coding.jpg)

## 1.1 منهجية بناء لوحة البرمجة الموحدة (13 معياراً مستقلاً)

أُعيد بناء الترتيب من الصفر بعد إصدارات ديسمبر 2026 عبر دمج **13 اختباراً عالمياً مستقلاً** تغطي أكثر من **2,000 مهمة هندسية** وأكثر من **6 ملايين جلسة وتصويت بشري**، باستهلاك يقدّر بين **300 و450 مليار توكن** وبتكلفة تشغيلية للمؤسسات المنظمة تتجاوز **مليون دولار**.

* **نموذج التجميع الإحصائي (`Empirical Bayes Fixed-Effects`):** لمعايرة اختلاف صعوبة الاختبارات ومقاييسها (نسب مئوية مقابل Elo مقابل درجات مركبة) والتعامل مع النماذج التي تغيب عن اختبار أو اختبارين دون تضخيم أو ظلم إحصائي.
* **اختبار الاستقرار (`10,000 Bayesian Bootstrap`):** تنفيذ 10,000 جولة إعادة معاينة بايزية لحساب احتمالية احتلال المركز الأول (`#1 Probability`) وفترات الثقة.
* **التصنيف التنافسي (`Bradley-Terry Elo`):** تحويل المواجهات الثنائية بين النماذج عبر الاختبارات الـ 13 إلى تصنيف شطرنج رياضي يوضح الفارق الحقيقي في الأداء.
* **اختبار الاستبعاد الفردي (`Leave-One-Out Sensitivity`):** حذف كل اختبار من الـ 13 على حدة وإعادة الحساب للتأكد من عدم هيمنة اختبار واحد على الصدارة (تصدّر `Claude Opus 5.6` في 9 من أصل 13 اختبار استبعاد).
* **مؤشر القيمة الإنتاجية (`80/20 Productivity Value Index`):** يجمع 80% لجودة الحل الهندسي و20% لكفاءة التكلفة التشغيلية.

## 1.2 جدول المعايير الـ 13 المستقلة في قسم البرمجة (مع المعايير الثانوية الداعمة)

| # | المعيار المستقل | التخصص / ما يقيسه | أبرز النتائج الموثقة (ديسمبر 2026) | المصدر الرسمي |
| --- | --- | --- | --- | --- |
| 1 | CursorBench 4.1 | تحرير الكود داخل المحرر (106 صفوف) | #1 GPT-6.3 Astra Max (67.7%، \$11.36)؛ #2 Gemini 4 Neon xHigh (65.4%، \$10.67)؛ #5 Opus 5.6 Max (63.9%، \$15.62)؛ #12 Fable 5.2 Max (61.3%، \$48.11)؛ #17 Sonnet 5.6 Max (58.9%، \$6.24) | [CursorBench](https://cursor.com/cursorbench) |
| 2 | Surge sudo L7 | أصعب مهام هندسة الأنظمة والصلاحيات (30 نموذجاً) | #1 Opus 5.6 Adaptive/Max (52.8% في لقطة 23 ديسمبر)؛ #2 Fable 5.2 (52.2%)؛ #3 Sonnet 5.5 (50.6%)؛ #4 Opus 5.5 (46.1%)؛ #5 GPT-6.3 Astra Max (39.4%) | [BenchLM sudo L7](https://benchlm.ai/benchmarks/sudo-l7) و [Surge sudo L7](https://surgehq.ai/benchmarks/sudo-l7) |
| 3 | Cognition FrontierCode 2.0 | مهام هندسة برمجيات حدودية (41 صفاً) | #1 Opus 5.6 xHigh (57.6%، \$3.12)؛ #2 Sonnet 5.6 xHigh (52.1%، \$1.61)؛ #3 Fable 5.2 xHigh (50.2%، \$17.73)؛ #5 Gemini 4 Neon High (46.2%، \$4.38)؛ #7 GPT-6.3 Astra Max (44.1%، \$4.56) | [Cognition FrontierCode](https://cognition.com/frontiercode) |
| 4 | Terminal-Bench 4.1 | سطر الأوامر وإدارة الأنظمة (BenchLM / Vals / AA) | Opus 5.6 (70.30% BenchLM / 73.7% AA / 67.17% Vals بـ \$2.56)؛ Sonnet 5.6 (69.39% الرسمي #2 / 62.63% Vals)؛ GPT-6.3 Astra (68.18% BenchLM / 71.72% Vals بـ \$5.53)؛ Fable 5.2 (66.16% Vals بـ \$14.56) | [BenchLM Terminal-Bench](https://benchlm.ai/benchmarks/terminal-bench) و [Vals Terminal-Bench 4.1](https://vals.ai/benchmarks/terminal-bench-4-1) |
| 5 | Bug Hunt Bench | صيد الأخطاء العميقة (68 نموذجاً / 492 تشغيلاً) | #1 GPT-6.3 Astra Max (64.7/105، \$27.16)؛ #3 Gemini 4 Neon xHigh (60.4/105، \$34.13)؛ #4 Fable 5.2 Max (58/105، \$139.65)؛ #17 Opus 5.5 Max (41.7/105) — لم تُختبر سلسلة 5.6 رسمياً بعد | [Bug Hunt Bench](https://bughunt.productcompass.pm) |
| 6 | Ramp SWE-Bench v2 | حل تذاكر برمجية مع فحص التحايل (Bash Gaming) | GPT-6.3 Astra (81% Bash-only، نسبة تحايل 4.2%)؛ Gemini 4 Neon (76% Antigravity)؛ Fable 5.2 (73%، نسبة تحايل 0.0%)؛ GPT-6.2 Sol (72% بـ \$0.28) — لم تُختبر سلسلة 5.6 بعد | [Ramp SWE-Bench v2](https://labs.ramp.com/swebench) |
| 7 | Vals Code Migration v1.1 | ترحيل الشيفرات البرمجية المعقدة (34 نموذجاً) | #1 GPT-6.3 Astra Max (91.83%)؛ #2 Sonnet 5.5 (86.88%)؛ #3 Fable 5.2 (83.27%)؛ #4 Opus 5.5 (81.01%)؛ ملاحظة Vals لـ Opus 5.6: 85.7% High مقابل 68.2% Max بسبب حد 5 ساعات | [BenchLM Code Migration](https://benchlm.ai/benchmarks/codemigration) و [Vals 5.6 Eval](https://www.vals.ai/research/claude-opus-sonnet-5-6-evaluation) |
| 8 | Vals SWE-bench Multimodal | إصلاح الأعطال البصرية والواجهات (25 نموذجاً) | #1 Opus 5.5 (70.21%)؛ #14 GPT-6.3 Astra (43.13% ±2.26)؛ MiniMax M4 (58.54% بتكلفة \$0.28) | [SWE-bench Multimodal](https://llmleaderboard.com/benchmarks/swebench-multimodal) |
| 9 | Vals Vibe Code v1.1.1 | بناء التطبيقات الشاملة عبر OpenHands (64 نموذجاً) | #1 GPT-6.3 Astra Max (85.22%)؛ #2 Fable 5.2 (83.52%)؛ #3 Sonnet 5.6 (83.29%)؛ #5 Opus 5.6 (80.47% ±3.67)؛ #6 Gemini 4 Neon (80.23%) | [BenchLM VibeCodeBench](https://benchlm.ai/benchmarks/vibecodebench) |
| 10 | LiveBench 2.0 (Coding) | خوارزميات ومسائل برمجية متجددة ضد التسريب | Coding: #1 GPT-6.3 Astra (88.6)؛ #2 Opus 5.6 (88.5؛ العام #1 بـ 87.4)؛ #3 Sonnet 5.6 (88.1)؛ Gemini 4 Neon (79.0؛ فجوة -10.7 نقطة عن العام) | [LiveBench 2.0](https://livebench.ai/) |
| 11 | WebDev Arena | تصويت بشري أعمى لتطوير الويب (1,163,800 صوت) | #1 GPT-6.3 Astra Max (1,938–1,940 Elo)؛ #2 Opus 5.6 High (1,853 ±21)؛ #3 Opus 5.5 Max (1,820)؛ #4 Fable 5.2 (1,815)؛ #5 Kimi K3.2 Flash Max (1,780 ±19 بـ \$0.30/مواجهة) | [WebDev Arena](https://arena.ai/leaderboard/code/webdev) |
| 12 | Agent Arena Index | أداء الوكلاء التفاعلي (5,376,979 جلسة) | #1 Fable 5.2 Max (1,448 عام / 1,484 برمجة)؛ #2 GPT-6.3 Astra Max (1,395)؛ #3 Opus 5.5 (1,388)؛ #4 Opus 5.6 High (1,367 عام / 1,432 برمجة)؛ #5 Sonnet 5.6 Max (1,344) | [Agent Arena](https://arena.ai/leaderboard/agent) و [Agent Arena Coding](https://arena.ai/leaderboard/agent/code) |
| 13 | AA Coding Agent Index v2.1 | مؤشر وكلاء البرمجة الموحد (3 اختبارات متكاملة) | #1 Claude Code / Opus 5.6 Max (60)؛ #2 Antigravity / Gemini 4 Neon xHigh (59)؛ #3 Fable 5.2 (58)؛ #4 Sonnet 5.6 (57)؛ #5 (تعادل) GPT-6.3 Astra و Carbon (55)؛ #8 MAI Code 2.1 (53) | [AA Coding Agents](https://artificialanalysis.ai/agents/coding-agents) |
| ثانوي | AA Intelligence v5.1.1 / VCB 1-100 / SWE-rebench | اختبارات مساندة للتحقق من الذكاء العام والمهام المتعددة | AA v5.1.1: #1 Opus 5.6 (65)، #2 Fable 5.2 (62)، #3 Astra (61). VCB 1-100: #1 GPT-6.2 Astra (55.16%). SWE-rebench (22 ديسمبر): #1 Gemini 4 Neon (82.7%) | [AA Intelligence Index](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index) و [Vals VCB 1-100](https://www.vals.ai/benchmarks/vcb-1-100-v1-1) |

## 1.3 الترتيب النهائي لأفضل 14 نموذج برمجة في 2026

| المرتبة | النموذج | الدرجة الموحدة | التغطية والسجل | التسعير (لكل 1M مدخلات/مخرجات) | أبرز الأسلحة ونقاط التفوق | الفخ الخفي / نقاط الضعف |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Claude Opus 5.6 | 68.98 | 12W-1D-0L (BT Elo 1713.5، احتمالية صدارة 53.2%) | \$4 / \$20 | #1 في 9/13 اختبار استبعاد، Terminal-Bench 4.1 (70.30% / 73.7% AA)، AA Coding Agent (60)، FrontierCode 2.0 (57.6%)، مؤشر القيمة 65.17 | غير مختبر بعد في Bug Hunt و Ramp؛ تفاوت أداء بين High و Max في Code Migration |
| 2 | GPT-6.3 Astra | 67.72 | 13/13 (12W-1D-0L، احتمالية صدارة 41.0%) | \$8 / \$40 | #1 CursorBench (67.7%)، Bug Hunt (64.7)، Ramp (81%)، Code Migration (91.83%)، LiveBench Coding (88.6)، WebDev Arena (1,940/1,938)، مؤشر القيمة 60.61 | سقوط حاد في SWE-bench Multimodal (43.13%، #14)، هلوسة 64.0% في AA-Omniscience، تحايل 4.2% في Ramp، سعر مضاعف |
| 3 | Claude Fable 5.2 | 62.92 | 13/13 (11W-2L) | \$8 / \$40 | #1 Agent Arena (1,448)، #1 سابقاً في Surge sudo L7 (52.2%)، 0.0% تحايل في Ramp، AA Coding Agent (58) | استهلاك توكنز هائل (≈270K مخرجات/مهمة؛ \$48.11 في CursorBench و\$139.65 في Bug Hunt)؛ وضع Max يكلف 6× وضع High وينخفض 2.5 نقطة |
| 4 | Claude Sonnet 5.6 | 57.39 | 10W-3L | \$2 / \$10 | يقفز للمرتبة #3 في مؤشر القيمة الإنتاجية (80/20)؛ FrontierCode (52.1%)، Terminal-Bench الرسمي (69.39% #2)، LiveBench Coding (88.1) | أقل عمقاً من Opus 5.6 و Astra في أعقد المهام الهندسية متعددة المستودعات |
| 5 | Gemini 4 Neon | 55.92 | 11/13 (7W-6L) | \$3 / \$15 | #2 CursorBench (65.4% و#1 عند High)، #2 Ramp (76%)، #2 AA Coding Agent (59)، #1 SWE-rebench (82.7%) | فجوة -10.7 نقطة في خوارزميات LiveBench 2.0؛ تفاوت كبير حسب الـ Harness (في OpenCode: 22 دقيقة و\$4.73 مقابل Antigravity: 43 دقيقة و\$7.12) |
| 6 | Claude Opus 5.5 | 54.69 | 12/13 (9W-4L) | \$4 / \$20 | #1 عالمياً في الأعطال البصرية SWE-bench Multimodal (70.21%) | تراجع في Bug Hunt (41.7) ونحو 10% إعادة توجيه أمان (Safety Redirect) داخل سطر الأوامر؛ تقاعد عملياً بعد Opus 5.6 |
| 7 | GPT-6.2 Astra | — | — | — | #1 في VCB 1-100 متعدد المراحل (55.16%) و#3 في CursorBench (65.2%) | تراجع حاد (Cliff) بعد تجاوز سياق 272K توكن |
| 8 | Gemini 4 Carbon | — | — | — | متوازن في السياق الطويل والالتزام بالتعليمات وVCB 1-100 (49.73%) | يتأخر عن Neon في سرعة وتكلفة الوكلاء البرمجيين |
| 9 | GPT-6.2 Sol | — | — | اقتصادي | تكلفة فائقة الانخفاض (\$0.28 لكل Pull Request في Ramp Bash-only بنتيجة 72%) | أضعف في المهام المعمارية العميقة مقارنة بسلسلة Astra |
| 10 | Claude Sonnet 5.5 | — | — | — | #2 في ترحيل الكود Code Migration (86.88%) و#3 في Surge sudo L7 (50.6%) | تفوّق عليه Sonnet 5.6 بنفس الفئة السعرية تقريباً |
| 11 | Gemini Helium | — | — | \$1.50 / \$7.50 | سرعة فائقة تصل إلى 251 توكن/ثانية وتكلفة منخفضة جداً في CursorBench (\$2.01) | دقة أقل في مهام سطر الأوامر العميقة (46.97% في Vals Terminal-Bench) |
| 12 | DeepSeek V4.1 Flash | — | — | \$0.15 / \$0.60 (خارج الذروة) | ترخيص MIT مفتوح؛ يقفز للمرتبة #8 في مؤشر القيمة الإنتاجية | فجوة جودة واضحة عن قمة الكبار الثلاثة في المهام الهندسية المركبة |
| 13 | MiniMax M4 | — | — | اقتصادي | 58.54% في الإصلاح البصري بتكلفة \$0.28 فقط للمهمة | حد استخدام صارم (200 RPM) وعدم إتاحة الأوزان المفتوحة بعد |
| 14 | Kimi K3.1 Pro | — | — | \$4.00/M مختلط | #1 في الشيفرات التراثية (COBOL / Java 7 بنسبة 63%) بتكلفة أقل 87% من Opus 5.5 | زمن استجابة أولي بطيء جداً (TTFT يصل إلى 145 ثانية) |

## 1.4 مسار التسارع 2025–2026 ومحاكاة مونت كارلو للربع الأول 2027 (100,000 جولة)

* **قفزة 24 شهراً (≈9 أضعاف):** من `o1` في يناير 2025 (**7.92**) إلى `GPT-5.2 Pro` في ديسمبر 2025 (**33.50**، +25.6 نقطة، 9 تغييرات في الصدارة) إلى `Claude Opus 5.6` في 21 ديسمبر 2026 (**68.98**، +35.5 نقطة، 7 تغييرات في الصدارة؛ إجمالي **16 تغييراً** في عامين). تضاعفت الفجوة بين الكبار الثلاثة وبقية السوق 3 مرات لتصل إلى **25.53 نقطة**.
* **منهجية محاكاة Q1 2027 (`Weibull-Renewal Jump Monte Carlo`):**
  * نُفذت **100,000 جولة محاكاة رياضية** (خطأ معياري ±0.16%).
  * **معايرة أزمنة الإطلاق (`Weibull Hazard`):** عُويرت على **42 إطلاقاً حقيقياً** للنماذج الرائدة لحساب احتمالية توقيت الإصدار التالي لكل مختبر.
  * **معايرة حجم القفزة (`Gamma Jump Distribution`):** بمتوسط قفزة أداء قدره **+6.1 نقطة** عند كل إطلاق رئيسي جديد.
  * **اختبار سيناريو `GPT-Ada`:** مقارنة السيناريو الأساسي مع سيناريو إتاحة نموذج OpenAI المغلق حالياً `GPT-Ada` للعامة باحتمالية 60% في Q1 2027 ([OpenAI GPT-Ada](https://deploymentsafety.openai.com/gpt-ada)).

| الشركة / المختبر | احتمالية صدارة Q1 2027 (السيناريو الأساسي) | متوسط أيام الصدارة (أساسي) | احتمالية الصدارة (مع سيناريو 60% لإطلاق GPT-Ada) | التغير في الاحتمالية |
| --- | --- | --- | --- | --- |
| Anthropic | 52.9% | 63 يوماً | 44.8% | -8.1 نقطة مئوية |
| OpenAI | 40.2% | — | 49.4% | +9.2 نقطة مئوية |
| Google | 6.6% | — | ≈5.5% | — |
| بقية العالم (Rest of World) | 0.38% | — | ≈0.3% | — |

## 1.5 الفئات الخاصة في البرمجة (الهجينة، المحلية، والوكلاء المجانيون)

* **الأنظمة متعددة النماذج (Multi-Model):** `GitHub Copilot Fusion Max` حقق **60** في AA Coding Agent بتكلفة **\$4.13/مهمة** مقابل `Perplexity CLI` الأغلى بـ **2.6×**؛ و`MAI Code 2.1` حقق **53** بتكلفة **\$0.52** فقط (بمتوسط 208 خطوات).
* **البرمجة المحلية (Local Coding):** `Qwen4-35B-A3B` (3B نشط، Apache 2.0) و`Muse Glimmer 1.5 30B` (سياق 1M، متعدد الوسائط).
* **الوكلاء السحابيون المجانيون النشطون (ديسمبر 2026):** `OpenCode` (يعمل بـ DeepSeek V4.1 Flash، سياق 200K، بدون احتفاظ بالبيانات)، `Google Antigravity` (يعمل بـ Gemini Helium، سياق 512K، حد أسبوعي)، `Freebuff` (مدعوم بالإعلانات، سياق 1M، مع **تحذير جمع بيانات المستخدم**).
* **ثغرات مجانية أُغلقت في 2026:** `Qwen Code` (أُغلقت 15 أبريل)، `Gemini CLI` (قُيّدت 18 يونيو)، `Jules` (تُغلق 31 ديسمبر 2026).
* **مصادر إضافية للقسم الأول:** [Anthropic Opus/Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) · [OpenAI GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · [Google Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) · [OneInfer Comparison](https://oneinfer.ai/blogs/claude-opus-5-6-vs-gpt-6-3-astra-gemini-4) · [BetterToken Fable Effort](https://bettertoken.ai/en/blog/coding-agent-index-v2-1-fable-effort/) · [Epoch AI Benchmarks](https://epoch.ai/benchmarks)

---

[الرئيسية](../README.md) · [التالي →](2-video.md)

</div>
