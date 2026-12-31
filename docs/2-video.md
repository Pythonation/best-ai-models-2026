<div dir="rtl">

[← السابق](1-coding.md) · [الرئيسية](../README.md) · [التالي →](3-image.md)

# 🎬 نماذج توليد الفيديو

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![نماذج توليد الفيديو](../images/2-video.jpg)

## 2.1 منهجية <span dir="ltr">`VIDEO-11A-Final`</span>

* دمج **11 لوحة تصويت بشري أعمى** عبر 3 منصات مستقلة: [AA Video T2V](https://artificialanalysis.ai/video/leaderboard/text-to-video) و[AA Video I2V](https://artificialanalysis.ai/video/leaderboard/image-to-video)، و[Arena T2V](https://arena.ai/leaderboard/video/text-to-video) و[Arena I2V](https://arena.ai/leaderboard/video/image-to-video) و[Arena Video Edit](https://arena.ai/leaderboard/video/video-edit)، و[Intelligence.AI Video](https://intelligence.ai/leaderboard/video/video) و[Intelligence.AI Multi-I2V](https://intelligence.ai/leaderboard/video/multi-to-video).
* **قاعدة المنصتين الصارمة (<span dir="ltr">`≥ 2 platforms`</span>):** يُستبعد أي نموذج يظهر في منصة واحدة فقط من الترتيب الرسمي (مثل <span dir="ltr">`PixVerse V7`</span> الموجود في AA فقط).
* **التحقق الإحصائي:** **5,000 جولة Bootstrap** لتقدير احتمالية الصدارة (تصدّر <span dir="ltr">`Muse Video 2`</span> بنسبة **98.2%**).

## 2.2 جدول أفضل 12 نموذج توليد فيديو في 2026

| المرتبة | النموذج (الشركة) | أبرز الدرجات عبر المنصات المستقلة | الدقة والمدة والسرعة | التسعير الموثق | الميزة الأساسية / القيد |
| --- | --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">Muse Video 2 (Meta, 16 ديسمبر)</span> | 11/11 لوحة (98.2% صدارة)<br><span dir="ltr">AA T2V 1,262±13</span><br><span dir="ltr">AA Silent #1 (1,250)</span><br><span dir="ltr">AA Edit #1 (1,255±11)</span><br><span dir="ltr">Arena T2V #1 (1,612±23)</span><br><span dir="ltr">Arena I2V #1 (1,584±13)</span><br><span dir="ltr">Arena Edit #1 (1,454)</span><br><span dir="ltr">DesignArena #1 (1,456 في 24.0 ثانية)</span><br><span dir="ltr">Multi-I2V #1 (1,377)</span> | حد أقصى 720p، سريع جداً (24 ثانية) | \$0.08/ثانية (\$4.80/دقيقة) | اكتساح شامل للصوت والتحرير والسرعة والسعر<br>القيد الوحيد: دقة 720p |
| 2 | <span dir="ltr">Kling 4.5 Preview (Kuaishou, 16 ديسمبر)</span> | <span dir="ltr">AA T2V #1 (1,269±15)</span><br><span dir="ltr">AA I2V #1 (1,246±15)</span><br><span dir="ltr">DesignArena #4 (1,386 في 193 ثانية)</span><br><span dir="ltr">Multi-I2V #9 (1,228)</span> | 1080p، حتى 45 ثانية، بطيء (193 ثانية) | \$14.76/دقيقة | أعلى واقعية سينمائية ومدة طويلة في AA<br>بطء التوليد وتكلفة أعلى |
| 3 | <span dir="ltr">Dreamina Seedance 2.6 (ByteDance, 16 ديسمبر)</span> | <span dir="ltr">AA T2V #3 (1,238±14)</span><br><span dir="ltr">AA I2V #2 (1,217±15)</span><br><span dir="ltr">Arena T2V #2 (1,583±22)</span><br><span dir="ltr">DesignArena I2V #3</span> | 4K، حتى 30 ثانية، يدعم 50 صورة مرجعية | \$1.94/ثانية لـ 4K (\$29.16 لـ 15 ثانية) | دقة 4K حقيقية وثبات شخصيات عالٍ<br>الأعلى تكلفة في الفئة ([Seedance 2.6 Specs](https://seedance2video.io/blog/seedance-2-6-release-specs-flash-vs-2-5)) |
| 4 | <span dir="ltr">HappyWan (Alibaba)</span> | <span dir="ltr">AA T2V #5 (1,197±14)</span><br><span dir="ltr">DesignArena #7 (1,370 في 244.3 ثانية)</span> | 1080p، حتى 45 ثانية، 70 مرجعاً | \$0.165/ثانية (1080p) | يدعم أكبر عدد مراجع (70 مرجعاً) بسعر اقتصادي<br>أبطأ وقت توليد (244.3 ثانية) |
| 5 | <span dir="ltr">Gemini Omni 1.2 Flash (Google)</span> | <span dir="ltr">Arena T2V #3 (1,539±9)</span><br><span dir="ltr">DesignArena #2 (1,410 في 35 ثانية)</span><br><span dir="ltr">AA ≈1,152</span> | حتى 15 ثانية، سريع (35 ثانية) | \$6.26/دقيقة | سرعة عالية وتفضيل بشري قوي في Arena وDesignArena |
| 6 | <span dir="ltr">Dreamina Seedance 2.5 (ByteDance)</span> | <span dir="ltr">AA T2V (1,151)</span><br><span dir="ltr">Arena T2V #8 (1,487)</span><br><span dir="ltr">Multi-I2V #3 (1,285)</span> | الجيل السابق من Seedance | اقتصادي مقارنة بـ 2.6 | ثبات ممتاز في تعدد المراجع بتكلفة أقل من 2.6 |
| 7–12 | أبرز النماذج التالية | <span dir="ltr">#8 Kling 4.0 (4K HDR بـ \$0.63/ثانية)</span><br>#9 P-Video-2-Pro (الأسرع بـ 10.5 ثانية)<br><span dir="ltr">#11 FLUX 3.1 Video (Multi-I2V #2 بـ 1,310)</span><br><span dir="ltr">#12 MiniMax H3 (أفضل نموذج مفتوح على Arena T2V بـ 1,453)</span> | متنوعة حسب الفئة | متفاوتة | خيارات متخصصة للسرعة القصوى أو 4K HDR أو الأوزان المفتوحة |

* **خارج الترتيب (منصة واحدة فقط):** <span dir="ltr">`PixVerse V7`</span> (AA T2V #4 بـ 1,208±13، AA I2V #3 بـ 1,186±13، 60 ثانية 2K بـ \$8.45/دقيقة — استُبعد لعدم توفره على منصتين).
* **النماذج المتراجعة عن الصدارة:** <span dir="ltr">`Runway Gen-4.5`</span> (910 Elo — [Layer Runway Gen-4.5](https://layer.ai/models/runway-gen4-5))، <span dir="ltr">`Luma Ray 3.2`</span> (صامت HDR 16-bit EXR بـ \$0.36/ثانية)، <span dir="ltr">`Grok 1.5`</span>.
* **المحلي مقابل السحابي:** <span dir="ltr">`MAGI-2`</span> (482B معلمة، يتطلب >1TB ذاكرة على 8×B300 — غير عملي للأفراد) مقابل **<span dir="ltr">`LTX-2.5`</span>** (22B معلمة، يعمل على **16GB VRAM** فقط بدقة **4K HDR مع صوت مدمج**).
* **مصدر إضافي:** [OrcaRouter Kling 4.5](https://www.orcarouter.ai/blog/kling-4-5-preview-benchmark).

---

[← السابق](1-coding.md) · [الرئيسية](../README.md) · [التالي →](3-image.md)

</div>
