<div dir="rtl">

[← السابق](3-image.md) · [الرئيسية](../README.md) · [التالي →](5-open.md)

# 🌍 النماذج العربية السيادية

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![النماذج العربية السيادية](../images/4-arabic.jpg)

## 4.1 منهجية «طيف السيادة» وكشف «فخ السيادة» (Sovereignty Spectrum)

تُقيّم النماذج العربية على 3 محاور صارمة: (1) **الأوزان المفتوحة فعلياً** القابلة للتنزيل والتدقيق على Hugging Face، (2) التحقق المستقل على لوحات غير منحازة ([QIMMA](https://huggingface.co/blog/tiiuae/qimma-arabic-leaderboard)، [OALL v2](https://huggingface.co/blog/leaderboard-arabic-v2)، [HELM Arabic](https://crfm.stanford.edu/helm/arabic/latest/))، (3) **الأصل التدريبي** (تدريب من الصفر أو على أساس سيادي مقابل تدريب مستمر CPT على نموذج أجنبي مثل Gemma/Qwen/MiniMax).

## 4.2 جدول أفضل 8 نماذج عربية سيادية في 2026

| المرتبة | النموذج (الدولة / الجهة) | الأصل التدريبي والحجم والسياق | الترخيص والتوافر (30 ديسمبر 2026) | النتائج الموثقة (مستقل مقابل معلن) | الملاحظات النقدية والمصدر |
| --- | --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">Jais 3 (الإمارات — MBZUAI IFM / Inception42 / Cerebras)</span> | <span dir="ltr">CPT على أساس سيادي (`K2 Horizon`)</span><br><span dir="ltr">375B-A23B MoE (+ MoVA 36B-A4B و32B/7B/3.7B/0.9B)</span><br>سياق 512K | <span dir="ltr">Apache 2.0 — أوزان مفتوحة كاملة على HF + `Jais-ASR`</span> | معلن من المطور: 89.3% ArabicMMLU، 95.6% Belebele، 93.9% Ar IFBench، 72.4 AraGen v3<br>لا يوجد ترتيب مستقل بعد لـ QIMMA/OALL | امتناع مرتفع في SimpleQA (F-score 8.5 مع 76.7% لا-هلوسة)<br>يتطلب 16×H100 لنسخة 375B<br><span dir="ltr">[Jais-3-375B HF](https://huggingface.co/inception42/Jais-3-375B-A23B) و[ورقة Jais 3](https://arxiv.org/pdf/2611.10224)</span> |
| 2 | <span dir="ltr">Karnak / Karnak-Th-41B (مصر — مركز الابتكار التطبيقي AIC)</span> | أساس أجنبي (Qwen)<br>متقن للعربية وتقليص التوكنز بنسبة ≈35% | مفتوح الأوزان على HF (≈1,559 تنزيلاً) | مستقل (QIMMA): #2 عاماً في أبريل (66.20)<br>و**73.7%** في لقطة QIMMA ديسمبر 2026 | أعلى نموذج عربي موثّق على لوحة QIMMA المستقلة<br><span dir="ltr">[QIMMA Blog](https://huggingface.co/blog/tiiuae/qimma-arabic-leaderboard)</span> |
| 3 | <span dir="ltr">Jais 2 (الإمارات — MBZUAI / Inception42)</span> | **مدرّب من الصفر** (70B و8B) بمُرمّز عربي (150K مفردة)<br>سياق 8K فقط | Apache 2.0 (نموذج بوابة تسجيل على HF) | مستقل (QIMMA): #3 عاماً (**65.81**؛ #1 ArabicMMLU بـ 81.29 و#1 ArabCulture بـ 83.24) | قيد سياق 8K قديم وضعف البرمجة (19.51% HumanEval+)<br><span dir="ltr">[Jais-2-70B HF](https://huggingface.co/inception42/Jais-2-70B-Chat)</span> |
| 4 | <span dir="ltr">Fanar 2.0 (قطر — QCRI / HBKU)</span> | <span dir="ltr">CPT على أساس أجنبي (`google/gemma-3-27b-pt`)</span><br><span dir="ltr">27B</span><br>سياق 32K | <span dir="ltr">Apache 2.0 على HF (تخضع لشروط Gemma)</span><br>الوسائط عبر المنصة فقط | معلن: 74.67 ArabicMMLU، 69.40 OALL-v2<br>نواة `Fanar 3.0 LLM` **غير مطلقة بعد** (فقط وحدات الترجمة والصوت حيّة) | ميل قوي للفصحى وامتناع مرتفع في اللهجات (تقييم TII)<br><span dir="ltr">[Fanar-2-27B HF](https://huggingface.co/QCRI/Fanar-2-27B-Instruct) و[Fanar Models](https://www.fanar.qa/en/models)</span> |
| 5 | <span dir="ltr">Falcon-H1-Arabic (الإمارات — TII)</span> | هجين Mamba-Transformer (3B/7B/34B؛ سياق 128K–256K) + `Falcon-Emirati-7B` | **مغلق الأوزان** (دردشة/منصة فقط؛ لا توجد مستودعات أوزان على HF) | معلن (vLLM): ≈75% OALL لنسخة 34B<br>**غائب** عن QIMMA وHELM لعدم إتاحة الأوزان | تضارب مصالح محتمل كون TII تدير OALL وQIMMA<br><span dir="ltr">[TII Falcon-H1-Arabic](https://huggingface.co/blog/tiiuae/falcon-h1-arabic) و[TII Falcon-Emirati](https://huggingface.co/blog/tiiuae/falcon-emirati)</span> |
| 6 | <span dir="ltr">humain-m3 (السعودية — HUMAIN + MiniMax)</span> | أساس أجنبي (`MiniMax M3`، 428B/23B MoE) | معاينة محدودة فقط<br>**تأخر إطلاق الأوزان** عن موعد أكتوبر 2026 | معلن (معاينة غير إنتاجية): 89.37% على مهام OALL v2 بدون تدقيق مستقل أو كود مفتوح | غير قابل للتدقيق المستقل حتى 30 ديسمبر 2026<br><span dir="ltr">[HUMAIN PR](https://www.humain.com/news/humain-unveils-humain-m3--a-frontier-arabic-language) و[HUMAIN Node](https://node.humain.com/)</span> |
| 7 | <span dir="ltr">Arabic.AI LLM-X</span> | مغلق الأوزان | API / منصة مغلقة فقط | <span dir="ltr">HELM Arabic: 0.872 (v2.0.0 Preview) و0.919 (v2.2.0)</span> | تحفظ منهجي مهم: لوحة HELM Arabic طُوّرت بالتعاون مع Arabic.AI نفسها<br><span dir="ltr">[HELM Arabic v2.0.0](https://crfm.stanford.edu/helm/arabic/v2.0.0/)</span> |
| 8 | <span dir="ltr">ALLaM (السعودية — SDAIA / HUMAIN)</span> | **مدرّب من الصفر** (`7B` مفتوح؛ `34B` مغلق)<br>سياق 4K لنسخة 7B | <span dir="ltr">`ALLaM-7B` مفتوح (Apache 2.0)</span><br>`ALLaM-34B` مغلق بلا أوزان | نسخة 7B قديمة على OALL v2 مع تباين نسخ checkpoint<br>`34B` غائب عن اللوحات المستقلة | <span dir="ltr">[ALLaM-7B HF](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview)</span> |

* **تحقيق خاص (نموذج HUMAIN 3T):** لا يوجد أي إطلاق عام أو أوزان أو تقييم مستقل متحقق لنموذج 3 تريليون معلمة حتى 30 ديسمبر 2026 ([FlexAI](https://flex.ai/blog/humain-3t-model-release-date-and-models)).

---

[← السابق](3-image.md) · [الرئيسية](../README.md) · [التالي →](5-open.md)

</div>
