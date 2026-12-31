<div dir="rtl">

[← السابق](1-coding.md) · [الرئيسية](../README.md) · [التالي →](3-image.md)

# 🎬 نماذج توليد الفيديو

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![نماذج توليد الفيديو](../images/2-video.jpg)

## 2.1 منهجية `VIDEO-11A-Final`

* دمج **11 لوحة تصويت بشري أعمى** عبر 3 منصات مستقلة: [AA Video T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video) و[AA Video I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)، و[Arena T2V](https://arena.ai/leaderboard/video/text-to-video) و[Arena I2V](https://arena.ai/leaderboard/video/image-to-video) و[Arena Video Edit](https://arena.ai/leaderboard/video/video-edit)، و[Intelligence.AI Video](https://intelligence.ai/leaderboard/video/video) و[Intelligence.AI Multi-I2V](https://intelligence.ai/leaderboard/video/multi-to-video).
* **قاعدة المنصتين الصارمة (`≥ 2 platforms`):** يُستبعد أي نموذج يظهر في منصة واحدة فقط من الترتيب الرسمي (مثل `PixVerse V7` الموجود في AA فقط).
* **التحقق الإحصائي:** **5,000 جولة Bootstrap** لتقدير احتمالية الصدارة (تصدّر `Muse Video 2` بنسبة **98.2%**).

## 2.2 جدول أفضل 12 نموذج توليد فيديو في 2026

| المرتبة | النموذج (الشركة) | أبرز الدرجات عبر المنصات المستقلة | الدقة والمدة والسرعة | التسعير الموثق | الميزة الأساسية / القيد |
| --- | --- | --- | --- | --- | --- |
| 1 | Muse Video 2 (Meta، 16 ديسمبر) | 11/11 لوحة (98.2% صدارة): AA T2V 1,262±13، AA Silent #1 (1,250)، AA Edit #1 (1,255±11)، Arena T2V #1 (1,612±23)، Arena I2V #1 (1,584±13)، Arena Edit #1 (1,454)، DesignArena #1 (1,456 في 24.0 ثانية)، Multi-I2V #1 (1,377) | حد أقصى 720p، سريع جداً (24 ثانية) | \$0.08/ثانية (\$4.80/دقيقة) | اكتساح شامل للصوت والتحرير والسرعة والسعر؛ القيد الوحيد: دقة 720p |
| 2 | Kling 4.5 Preview (Kuaishou، 16 ديسمبر) | AA T2V #1 (1,269±15)، AA I2V #1 (1,246±15)، DesignArena #4 (1,386 في 193 ثانية)، Multi-I2V #9 (1,228) | 1080p، حتى 45 ثانية، بطيء (193 ثانية) | \$14.76/دقيقة | أعلى واقعية سينمائية ومدة طويلة في AA؛ بطء التوليد وتكلفة أعلى |
| 3 | Dreamina Seedance 2.6 (ByteDance، 16 ديسمبر) | AA T2V #3 (1,238±14)، AA I2V #2 (1,217±15)، Arena T2V #2 (1,583±22)، DesignArena I2V #3 | 4K، حتى 30 ثانية، يدعم 50 صورة مرجعية | \$1.94/ثانية لـ 4K (\$29.16 لـ 15 ثانية) | دقة 4K حقيقية وثبات شخصيات عالٍ؛ الأعلى تكلفة في الفئة ([Seedance 2.6 Specs](https://seedance2video.io/blog/seedance-2-6-release-specs-flash-vs-2-5)) |
| 4 | HappyWan (Alibaba) | AA T2V #5 (1,197±14)، DesignArena #7 (1,370 في 244.3 ثانية) | 1080p، حتى 45 ثانية، 70 مرجعاً | \$0.165/ثانية (1080p) | يدعم أكبر عدد مراجع (70 مرجعاً) بسعر اقتصادي؛ أبطأ وقت توليد (244.3 ثانية) |
| 5 | Gemini Omni 1.2 Flash (Google) | Arena T2V #3 (1,539±9)، DesignArena #2 (1,410 في 35 ثانية)، AA ≈1,152 | حتى 15 ثانية، سريع (35 ثانية) | \$6.26/دقيقة | سرعة عالية وتفضيل بشري قوي في Arena وDesignArena |
| 6 | Dreamina Seedance 2.5 (ByteDance) | AA T2V (1,151)، Arena T2V #8 (1,487)، Multi-I2V #3 (1,285) | الجيل السابق من Seedance | اقتصادي مقارنة بـ 2.6 | ثبات ممتاز في تعدد المراجع بتكلفة أقل من 2.6 |
| 7–12 | أبرز النماذج التالية | #8 Kling 4.0 (4K HDR بـ \$0.63/ثانية)؛ #9 P-Video-2-Pro (الأسرع بـ 10.5 ثانية)؛ #11 FLUX 3.1 Video (Multi-I2V #2 بـ 1,310)؛ #12 MiniMax H3 (أفضل نموذج مفتوح على Arena T2V بـ 1,453) | متنوعة حسب الفئة | متفاوتة | خيارات متخصصة للسرعة القصوى أو 4K HDR أو الأوزان المفتوحة |

* **خارج الترتيب (منصة واحدة فقط):** `PixVerse V7` (AA T2V #4 بـ 1,208±13، AA I2V #3 بـ 1,186±13، 60 ثانية 2K بـ \$8.45/دقيقة — استُبعد لعدم توفره على منصتين).
* **النماذج المتراجعة عن الصدارة:** `Runway Gen-4.5` (910 Elo — [Layer Runway Gen-4.5](https://layer.ai/models/runway-gen4-5))، `Luma Ray 3.2` (صامت HDR 16-bit EXR بـ \$0.36/ثانية)، `Grok 1.5`.
* **المحلي مقابل السحابي:** `MAGI-2` (482B معلمة، يتطلب >1TB ذاكرة على 8×B300 — غير عملي للأفراد) مقابل **`LTX-2.5`** (22B معلمة، يعمل على **16GB VRAM** فقط بدقة **4K HDR مع صوت مدمج**).
* **مصدر إضافي:** [OrcaRouter Kling 4.5](https://www.orcarouter.ai/blog/kling-4-5-preview-benchmark).

---

[← السابق](1-coding.md) · [الرئيسية](../README.md) · [التالي →](3-image.md)

</div>
