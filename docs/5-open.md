<div dir="rtl">

[← السابق](4-arabic.md) · [الرئيسية](../README.md) · [التالي →](6-which-model.md)

# 🔓 النماذج المفتوحة المصدر

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![النماذج المفتوحة المصدر](../images/5-open.jpg)

## 5.1 منهجية `OPEN-2026-Audited`

* **شرط الأوزان الصارم:** يُقبل فقط النموذج الذي يمكن تنزيل أوزانه فعلياً على Hugging Face يوم 30 ديسمبر 2026. وبموجبه أُبعد `Llama 5` و`DeepSeek R2` (غير متاحين كأوزان)، وعُلّق إدراج `Kimi K3.2 Flash` و`MiniMax M4` لحين نشر أوزانهما.
* **مقياس النسبة من القمة المغلقة (`% of Closed Frontier`):** يُقاس كل نموذج كنسبة مئوية من القمة المغلقة في ديسمبر 2026 (`Opus 5.6` / `GPT-6.3 Astra`) عبر **4 ركائز مقاومة للتسريب** (الذكاء العام AA، الخوارزميات الحية LiveBench، الاستدلال التجريدي ARC-AGI-2، والبرمجة الوكيلة AA Coding Agent) مع **5,000 محاكاة مونت كارلو** لحساب هامش عدم اليقين (±).

## 5.2 جدول أفضل 10 نماذج مفتوحة المصدر (قابلة للتنزيل على HF — 30 ديسمبر 2026)

| المرتبة | النموذج | نسبة القمة المغلقة (± هامش الخطأ) | الترخيص | الحجم / الذاكرة المطلوبة | السرعة والسعر السحابي | أبرز الدرجات المستقلة |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | DeepSeek-V4.1-Flash-1214 | 75.64% ± 2.84% | MIT | 763B (8–16B نشط) / 512GB | 215 tok/s · \$0.52/M | AA 40، LiveBench 70.2، ARC-AGI-2 80.8%، AA Coding Agent 49 (\$0.43)، #1 على OpenRouter (264T توكن/شهر) |
| 2 | Kimi K3.1 Pro | 74.88% ± 1.84% | Custom | 2.8T / 1.6TB | 35 tok/s · \$4.00/M | AA 43، AA Coding Agent 49 — أعلى ذكاء خام مفتوح لكنه ضخم وبطيء |
| 3 | Mistral 5 Flash | 70.92% ± 2.92% | Custom / NVIDIA | 422B (24B نشط) / 257GB | 165 tok/s · \$0.31/M | AA 37، LiveBench 70.0، AA Coding Agent 47 — أفضل كفاءة سعرية وسرعة أوروبية |
| 4 | GLM-5.4 | 66.07% ± 2.69% | رخصة خاصة | 754B | — | AA 37 |
| 5 | Inkling 2 Small | 65.93% ± 4.80% | Apache 2.0 | 594B (17B نشط) | — | **#1 مفتوح عالمياً في ARC-AGI-2 بنسبة 81.7%** |
| 6 | Ling 3.3 Flash (25 ديسمبر) | 63.87% ± 2.18% | MIT | 560B | — | AA 41 |
| 7 | Mistral 5 Nano | 62.64% ± 2.74% | رخصة خاصة | 95.2B / **60GB** | سريع محلياً | **النموذج الوحيد ضمن الـ Top 10 القابل للتشغيل محلياً على جهاز Mac بمواصفات عالية** |
| 8 | Amazon Ergo 1.0 | 62.53% ± 2.24% | رخصة خاصة | 1.1T | **326 tok/s** | الأسرع في فئة النماذج التريليونية |
| 9 | Muse Spark Open | 62.25% ± 1.98% | رخصة خاصة | — | — | أداء متوازن ضمن العشرة الأوائل |
| 10 | GLM-5.3-Flash | 61.63% ± 4.48% | MIT | — | — | خيار مفتوح خفيف بترخيص MIT |

## 5.3 أفضل النماذج المحلية للحواسيب الشخصية (`<40B`)

* **`Muse Glimmer 1.5`:** 29.6B معلمة، **20GB VRAM**، ترخيص Apache 2.0، حقق **156.3** على مؤشر Epoch ECI للحواسيب المحمولة ([Epoch Laptop ECI](https://epoch.ai/data-insights/laptop-open-models-eci-gap)).
* **`Qwen4-35B-A3B`:** حجم تشغيل **23GB**، ترخيص Apache 2.0، مثالي للبرمجة المحلية اليومية.
* **`MiMo-V2.6-Pro`:** #1 للنصوص المفتوحة في Arena Text (1,481 / 1,492).
* **المصادر الأولية للقسم الخامس:** [The Open Weights](https://theopenweights.com/leaderboards/llm-intelligence) · [AA Models](https://artificialanalysis.ai/leaderboards/models) · [BenchLeader Open](https://www.benchleader.com/best/open-weights-llm) · [BenchLM Open](https://benchlm.ai/best/open-source) · [OpenRouter Rankings](https://openrouter.ai/rankings) · [Mistral 5](https://mistral.ai/news/mistral-5/) · [DeepSeek-V4.1 HF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

---

[← السابق](4-arabic.md) · [الرئيسية](../README.md) · [التالي →](6-which-model.md)

</div>
