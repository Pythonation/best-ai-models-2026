<div dir="rtl">

[← السابق](5-open.md) · [الرئيسية](../README.md) · [التالي →](7-excluded-benchmarks.md)

# 🧭 ما هو النموذج المناسب لك؟

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

بُنيت هذه الخريطة على لوحات أواخر نوفمبر وديسمبر 2026 حصراً بعد تنقيتها من كل المعايير القديمة، ومُصنّفة حسب المجموعات الأربع التي تناولتها الحلقة:

## 6.1 جدول التخصصات حسب المجموعة

| المجموعة | الفئة / الاستخدام اليومي | البطل الموثق (ديسمبر 2026) | المعيار المستقل والنتيجة الدقيقة | المصدر الرسمي |
| --- | --- | --- | --- | --- |
| **1. OpenAI (GPT-6.3 Astra)** | المحادثة اليومية متعددة الأدوار | GPT-6.3 Astra | Arena Text (1,551)، Multi-Turn (1,573) | Arena.ai |
| **1. OpenAI** | الكتابة الإبداعية (تعادل الصدارة) | GPT-6.3 Astra | Arena Creative Writing (1,547) | Arena.ai |
| **1. OpenAI** | تصميم الواجهات والويب (UI/Web) | GPT-6.3 Astra | DesignArena HTML (1,544)، Vibe Code v1.1.1 (85.22%) | DesignArena HTML |
| **1. OpenAI** | الوكلاء المستقلون (Independent Agents) | GPT-6.3 Astra | BenchLeader Agents (94.6)، Arena Task Comp (23.9) | BenchLeader Agents |
| **1. OpenAI** | جداول البيانات وExcel | GPT-6.3 Astra | Vals EMB v1.1 (78.23%) | Vals EMB v1.1 |
| **1. OpenAI** | القانون والعمل القانوني | GPT-6.3 Astra | Harvey LAB-AA (17.5%)، Legora BAR (+12%)، LegalBench (89.12%) | Harvey LAB-AA وLegora BAR Dec 2026 |
| **1. OpenAI** | الرؤية البصرية (Vision) | GPT-6.3 Astra | Arena Vision (1,361) | Arena.ai |
| **2. Anthropic (Opus 5.6 / Fable 5.2 / Sonnet 5.6)** | هندسة البرمجيات (SWE) | Claude Opus 5.6 | Terminal-Bench 4.1 (73.7% AA / 70.3% BenchLM)، FrontierCode 2.0 (57.6%) | AA Coding Agents |
| **2. Anthropic** | الطب والرعاية الصحية | Claude Opus 5.6 / Sonnet 5.6 | HealthBench Pro (76.7%)، Kaggle Sonnet 5.6 (72.4)، AA Medical (70) | AIDCore Medical |
| **2. Anthropic** | العلوم والرياضيات المتقدمة | Claude Fable 5.2 / Opus 5.6 | HLE-Diamond (74.3% Fable / 74.1% Opus)، ARC-AGI-3 (86.6% Opus) | HLE-Diamond |
| **2. Anthropic** | صافي الصدق (Net Truthfulness) | Claude Opus 5.6 | AA-Omniscience Net Score (68.8) | AA-Omniscience |
| **2. Anthropic** | أفضل قيمة برمجية وسرعة اقتصادية | Claude Sonnet 5.6 | AA Intelligence (59) بسعر \$2/\$10 فقط | Anthropic 5.6 |
| **2. Anthropic** | استخدام الحاسوب (مناصفة الصدارة) | Claude Opus 5.6 | Vals CUA-bench، Scale RLI (52.9%) — تنبيه شفافية: تداخل تدريبي 22/82 في OSWorld 2.1 | Vals Benchmarks |
| **3. Google (Gemini 4 Carbon / Neon / Helium)** | اتباع التعليمات الدقيقة | Gemini 4 Carbon | Arena Instruction Following (1,539) | Arena.ai |
| **3. Google** | أقل معدل هلوسة وموثوقية الحقائق | Gemini 4 Carbon / Neon | AA-Omniscience Hallucination (11.4% Carbon / 14.4% Neon)، FACTS (81.0% Neon) | Kaggle FACTS وAA-Omniscience |
| **3. Google** | الأمن السيبراني (اللوحات العامة) | Gemini 4 Neon | SEC-bench Pro (90.5%) | SEC-bench Pro وAA Cyber Index |
| **3. Google** | الضرائب والمالية المتوازنة | Gemini 4 Neon | Vals Tax Agent Bench (54.89%) | Vals Tax Agent |
| **3. Google** | الوسائط المتعددة (فيديو + صوت) | Gemini 4 Carbon / Neon | MMMU-Pro (89%) | Google Gemini 4 |
| **3. Google** | الأتمتة المتكررة واستخدام الحاسوب (مناصفة) | Gemini 4 Neon | AutomationBench 1.5 Pass^5 (71.0%)، Vending-Bench 2 (16,843) | BenchLeader Agents |
| **3. Google** | سرعة الوسائط المتعددة والتكلفة | Gemini Helium | 218–530 توكن/ثانية بسعر \$1.50/\$7.50 | AA Models |
| **4. الصوت الحي والتوليد الصوتي** | المحادثة الصوتية الحية (Live S2S) | Gemini Live Duplex 1 مقابل GPT-Live 1.2 + Astra | Gemini Live Duplex 1: #1 في AA S2S (91، زمن استجابة 0.58 ثانية)؛ GPT-Live 1.2 + Astra: #1 في المكالمات الحقيقية Cekura (1,199، إتمام 90.5%) | AA S2S وCekura Real Calls |
| **4. الصوت الحي والتوليد الصوتي** | تحويل النص إلى صوت (TTS) | Qwen-Audio-3.1-TTS-Plus / Eleven v4 Turbo / Voxtral 3.1 | Qwen-Audio-3.1-TTS-Plus (1,360 Elo؛ وQwenAudio4-TTS بـ 1,263 للاستنساخ)، Eleven v4 Turbo (1,345)، Mistral Voxtral Mini TTS 3.1 (1,344 بسعر \$13/1M حرف) | AA Provider Voice وMistral Voxtral 3.1 |

---

[← السابق](5-open.md) · [الرئيسية](../README.md) · [التالي →](7-excluded-benchmarks.md)

</div>
