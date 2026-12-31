<div dir="rtl">

[← السابق](4-arabic.md) · [الرئيسية](../README.md) · [التالي →](6-which-model.md)

# 🔓 النماذج المفتوحة المصدر

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![النماذج المفتوحة المصدر](../images/5-open.jpg)

## 5.1 منهجية <span dir="ltr">`OPEN-2026-Audited`</span>

* **شرط الأوزان الصارم:** يُقبل فقط النموذج الذي يمكن تنزيل أوزانه فعلياً على Hugging Face يوم 30 ديسمبر 2026. وبموجبه أُبعد <span dir="ltr">`Llama 5`</span> و<span dir="ltr">`DeepSeek R2`</span> (غير متاحين كأوزان)، وعُلّق إدراج <span dir="ltr">`Kimi K3.2 Flash`</span> و<span dir="ltr">`MiniMax M4`</span> لحين نشر أوزانهما.
* **مقياس النسبة من القمة المغلقة (<span dir="ltr">`% of Closed Frontier`</span>):** يُقاس كل نموذج كنسبة مئوية من القمة المغلقة في ديسمبر 2026 (<span dir="ltr">`Opus 5.6`</span> / <span dir="ltr">`GPT-6.3 Astra`</span>) عبر **4 ركائز مقاومة للتسريب** (الذكاء العام AA، الخوارزميات الحية LiveBench، الاستدلال التجريدي ARC-AGI-2، والبرمجة الوكيلة AA Coding Agent) مع **5,000 محاكاة مونت كارلو** لحساب هامش عدم اليقين (±).

## 5.2 جدول أفضل 10 نماذج مفتوحة المصدر (قابلة للتنزيل على HF — 30 ديسمبر 2026)

| المرتبة | النموذج | نسبة القمة المغلقة (± هامش الخطأ) | الترخيص | الحجم / الذاكرة المطلوبة | السرعة والسعر السحابي | أبرز الدرجات المستقلة |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">DeepSeek-V4.1-Flash-1214</span> | <span dir="ltr">75.64% ± 2.84%</span> | MIT | <span dir="ltr">763B (8–16B نشط) / 512GB</span> | <span dir="ltr">215 tok/s · \$0.52/M</span> | <span dir="ltr">AA 40</span><br><span dir="ltr">LiveBench 70.2</span><br><span dir="ltr">ARC-AGI-2 80.8%</span><br><span dir="ltr">AA Coding Agent 49 (\$0.43)</span><br>#1 على OpenRouter (264T توكن/شهر) |
| 2 | <span dir="ltr">Kimi K3.1 Pro</span> | <span dir="ltr">74.88% ± 1.84%</span> | <span dir="ltr">Custom</span> | <span dir="ltr">2.8T / 1.6TB</span> | <span dir="ltr">35 tok/s · \$4.00/M</span> | <span dir="ltr">AA 43</span><br>AA Coding Agent 49 — أعلى ذكاء خام مفتوح لكنه ضخم وبطيء |
| 3 | <span dir="ltr">Mistral 5 Flash</span> | <span dir="ltr">70.92% ± 2.92%</span> | <span dir="ltr">Custom / NVIDIA</span> | <span dir="ltr">422B (24B نشط) / 257GB</span> | <span dir="ltr">165 tok/s · \$0.31/M</span> | <span dir="ltr">AA 37</span><br><span dir="ltr">LiveBench 70.0</span><br>AA Coding Agent 47 — أفضل كفاءة سعرية وسرعة أوروبية |
| 4 | <span dir="ltr">GLM-5.4</span> | <span dir="ltr">66.07% ± 2.69%</span> | رخصة خاصة | <span dir="ltr">754B</span> | — | <span dir="ltr">AA 37</span> |
| 5 | <span dir="ltr">Inkling 2 Small</span> | <span dir="ltr">65.93% ± 4.80%</span> | <span dir="ltr">Apache 2.0</span> | 594B (17B نشط) | — | **#1 مفتوح عالمياً في ARC-AGI-2 بنسبة 81.7%** |
| 6 | <span dir="ltr">Ling 3.3 Flash (25 ديسمبر)</span> | <span dir="ltr">63.87% ± 2.18%</span> | MIT | <span dir="ltr">560B</span> | — | <span dir="ltr">AA 41</span> |
| 7 | <span dir="ltr">Mistral 5 Nano</span> | <span dir="ltr">62.64% ± 2.74%</span> | رخصة خاصة | <span dir="ltr">95.2B / **60GB**</span> | سريع محلياً | **النموذج الوحيد ضمن الـ Top 10 القابل للتشغيل محلياً على جهاز Mac بمواصفات عالية** |
| 8 | <span dir="ltr">Amazon Ergo 1.0</span> | <span dir="ltr">62.53% ± 2.24%</span> | رخصة خاصة | <span dir="ltr">1.1T</span> | <span dir="ltr">**326 tok/s**</span> | الأسرع في فئة النماذج التريليونية |
| 9 | <span dir="ltr">Muse Spark Open</span> | <span dir="ltr">62.25% ± 1.98%</span> | رخصة خاصة | — | — | أداء متوازن ضمن العشرة الأوائل |
| 10 | <span dir="ltr">GLM-5.3-Flash</span> | <span dir="ltr">61.63% ± 4.48%</span> | MIT | — | — | خيار مفتوح خفيف بترخيص MIT |

## 5.3 أفضل النماذج المحلية للحواسيب الشخصية (<span dir="ltr">`<40B`</span>)

* **<span dir="ltr">`Muse Glimmer 1.5`</span>:** 29.6B معلمة، **20GB VRAM**، ترخيص Apache 2.0، حقق **156.3** على مؤشر Epoch ECI للحواسيب المحمولة ([Epoch Laptop ECI](https://epoch.ai/data-insights/laptop-open-models-eci-gap)).
* **<span dir="ltr">`Qwen4-35B-A3B`</span>:** حجم تشغيل **23GB**، ترخيص Apache 2.0، مثالي للبرمجة المحلية اليومية.
* **<span dir="ltr">`MiMo-V2.6-Pro`</span>:** #1 للنصوص المفتوحة في Arena Text (1,481 / 1,492).
* **المصادر الأولية للقسم الخامس:** [The Open Weights](https://theopenweights.com/leaderboards/llm-intelligence) · [AA Models](https://artificialanalysis.ai/leaderboards/models) · [BenchLeader Open](https://www.benchleader.com/best/open-weights-llm) · [BenchLM Open](https://benchlm.ai/best/open-source) · [OpenRouter Rankings](https://openrouter.ai/rankings) · [Mistral 5](https://mistral.ai/news/mistral-5/) · [DeepSeek-V4.1 HF](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

---

[← السابق](4-arabic.md) · [الرئيسية](../README.md) · [التالي →](6-which-model.md)

</div>
