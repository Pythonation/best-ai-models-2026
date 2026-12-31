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
| 1 | Jais 3 (الإمارات — MBZUAI IFM / Inception42 / Cerebras) | CPT على أساس سيادي (`K2 Horizon`)؛ 375B-A23B MoE (+ MoVA 36B-A4B و32B/7B/3.7B/0.9B)؛ سياق 512K | Apache 2.0 — أوزان مفتوحة كاملة على HF + `Jais-ASR` | معلن من المطور: 89.3% ArabicMMLU، 95.6% Belebele، 93.9% Ar IFBench، 72.4 AraGen v3؛ لا يوجد ترتيب مستقل بعد لـ QIMMA/OALL | امتناع مرتفع في SimpleQA (F-score 8.5 مع 76.7% لا-هلوسة)؛ يتطلب 16×H100 لنسخة 375B؛ [Jais-3-375B HF](https://huggingface.co/inception42/Jais-3-375B-A23B) و[ورقة Jais 3](https://arxiv.org/pdf/2611.10224) |
| 2 | Karnak / Karnak-Th-41B (مصر — مركز الابتكار التطبيقي AIC) | أساس أجنبي (Qwen)؛ متقن للعربية وتقليص التوكنز بنسبة ≈35% | مفتوح الأوزان على HF (≈1,559 تنزيلاً) | مستقل (QIMMA): #2 عاماً في أبريل (66.20)؛ و**73.7%** في لقطة QIMMA ديسمبر 2026 | أعلى نموذج عربي موثّق على لوحة QIMMA المستقلة؛ [QIMMA Blog](https://huggingface.co/blog/tiiuae/qimma-arabic-leaderboard) |
| 3 | Jais 2 (الإمارات — MBZUAI / Inception42) | **مدرّب من الصفر** (70B و8B) بمُرمّز عربي (150K مفردة)؛ سياق 8K فقط | Apache 2.0 (نموذج بوابة تسجيل على HF) | مستقل (QIMMA): #3 عاماً (**65.81**؛ #1 ArabicMMLU بـ 81.29 و#1 ArabCulture بـ 83.24) | قيد سياق 8K قديم وضعف البرمجة (19.51% HumanEval+)؛ [Jais-2-70B HF](https://huggingface.co/inception42/Jais-2-70B-Chat) |
| 4 | Fanar 2.0 (قطر — QCRI / HBKU) | CPT على أساس أجنبي (`google/gemma-3-27b-pt`)؛ 27B؛ سياق 32K | Apache 2.0 على HF (تخضع لشروط Gemma)؛ الوسائط عبر المنصة فقط | معلن: 74.67 ArabicMMLU، 69.40 OALL-v2؛ نواة `Fanar 3.0 LLM` **غير مطلقة بعد** (فقط وحدات الترجمة والصوت حيّة) | ميل قوي للفصحى وامتناع مرتفع في اللهجات (تقييم TII)؛ [Fanar-2-27B HF](https://huggingface.co/QCRI/Fanar-2-27B-Instruct) و[Fanar Models](https://www.fanar.qa/en/models) |
| 5 | Falcon-H1-Arabic (الإمارات — TII) | هجين Mamba-Transformer (3B/7B/34B؛ سياق 128K–256K) + `Falcon-Emirati-7B` | **مغلق الأوزان** (دردشة/منصة فقط؛ لا توجد مستودعات أوزان على HF) | معلن (vLLM): ≈75% OALL لنسخة 34B؛ **غائب** عن QIMMA وHELM لعدم إتاحة الأوزان | تضارب مصالح محتمل كون TII تدير OALL وQIMMA؛ [TII Falcon-H1-Arabic](https://huggingface.co/blog/tiiuae/falcon-h1-arabic) و[TII Falcon-Emirati](https://huggingface.co/blog/tiiuae/falcon-emirati) |
| 6 | humain-m3 (السعودية — HUMAIN + MiniMax) | أساس أجنبي (`MiniMax M3`، 428B/23B MoE) | معاينة محدودة فقط؛ **تأخر إطلاق الأوزان** عن موعد أكتوبر 2026 | معلن (معاينة غير إنتاجية): 89.37% على مهام OALL v2 بدون تدقيق مستقل أو كود مفتوح | غير قابل للتدقيق المستقل حتى 30 ديسمبر 2026؛ [HUMAIN PR](https://www.humain.com/news/humain-unveils-humain-m3--a-frontier-arabic-language) و[HUMAIN Node](https://node.humain.com/) |
| 7 | Arabic.AI LLM-X | مغلق الأوزان | API / منصة مغلقة فقط | HELM Arabic: 0.872 (v2.0.0 Preview) و0.919 (v2.2.0) | تحفظ منهجي مهم: لوحة HELM Arabic طُوّرت بالتعاون مع Arabic.AI نفسها؛ [HELM Arabic v2.0.0](https://crfm.stanford.edu/helm/arabic/v2.0.0/) |
| 8 | ALLaM (السعودية — SDAIA / HUMAIN) | **مدرّب من الصفر** (`7B` مفتوح؛ `34B` مغلق)؛ سياق 4K لنسخة 7B | `ALLaM-7B` مفتوح (Apache 2.0)؛ `ALLaM-34B` مغلق بلا أوزان | نسخة 7B قديمة على OALL v2 مع تباين نسخ checkpoint؛ `34B` غائب عن اللوحات المستقلة | [ALLaM-7B HF](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview) |

* **تحقيق خاص (نموذج HUMAIN 3T):** لا يوجد أي إطلاق عام أو أوزان أو تقييم مستقل متحقق لنموذج 3 تريليون معلمة حتى 30 ديسمبر 2026 ([FlexAI](https://flex.ai/blog/humain-3t-model-release-date-and-models)).

---

[← السابق](3-image.md) · [الرئيسية](../README.md) · [التالي →](5-open.md)

</div>
