<div dir="rtl">

[← السابق](2-video.md) · [الرئيسية](../README.md) · [التالي →](4-arabic.md)

# 🖼️ نماذج توليد وتعديل الصور

> بيانات الحلقة 100 حتى 30 ديسمبر 2026. الأسعار والترتيب يتغيران بعد هذا التاريخ.

![نماذج توليد وتعديل الصور](../images/3-image.jpg)

## 3.1 منهجية <span dir="ltr">`IMAGE-7A-Audited`</span>

دمج **7 لوحات تصويت بشري أعمى** عبر 3 منصات مستقلة: [AA Image T2I](https://artificialanalysis.ai/image/leaderboard/text-to-image) و[AA Image Editing v2.1](https://artificialanalysis.ai/image/leaderboard/editing)، و[Arena T2I](https://arena.ai/leaderboard/image/text-to-image) و[Arena Single Edit](https://arena.ai/leaderboard/image/image-edit/single-image) و[Arena Multi Edit](https://arena.ai/leaderboard/image/image-edit/multi-image)، و[Intelligence.AI Image](https://intelligence.ai/leaderboard/image/image) و[Intelligence.AI Edit](https://intelligence.ai/leaderboard/image/image-to-image).

## 3.2 جدول أفضل 10 نماذج توليد وتعديل صور في 2026

| المرتبة | النموذج (الشركة) | أبرز الدرجات المستقلة | التسعير الموثق | المزايا الفارقة والقيود |
| --- | --- | --- | --- | --- |
| 1 | <span dir="ltr">GPT Image 2.6 Sunburst (OpenAI)</span> | <span dir="ltr">AA T2I #1 (1,265±13, +36 عن 2.5)</span><br><span dir="ltr">AA Edit #2 (1,214±12)</span><br><span dir="ltr">Arena T2I #2 (1,416 Med)</span><br><span dir="ltr">DesignArena T2I #2 (1,444)</span> | حتى \$210.72 / 1,000 صورة | 16 صورة مرجعية، يدعم SVG وGIF<br>ملاحظة: نسخة `2.5 Sunburst` لا تزال تتصدر التعديل في Arena وDesignArena باحتمالية 86.3% |
| 2 | <span dir="ltr">MAI-Image-2.7 (Microsoft)</span> | <span dir="ltr">AA Edit #1 (1,220±13)</span><br><span dir="ltr">AA T2I #6 (1,206±12)</span><br><span dir="ltr">Arena T2I #6 (1,374)</span> | \$34.82 / 1,000 صورة (Flash بـ \$10/1K) | الأول عالمياً في AA للتعديل بسعر أقل بـ 6 أضعاف من Sunburst |
| 3 | <span dir="ltr">Qwen-Image-3.5 (Alibaba, 30 ديسمبر)</span> | <span dir="ltr">AA Edit #5 (1,197±12)</span><br><span dir="ltr">Arena Single/Multi Edit #4 (1,481 / 1,476)</span> | \$12 / 1,000 صورة (+0.8¢/صورة مدخلة) | يدعم 100+ خطوة تعديل متتالية<br>تفوق ممتاز في كتابة النص العربي ([OrcaRouter Qwen-Image-3.5](https://www.orcarouter.ai/es/blog/qwen-image-3-5-launch-image-editing-rank)) |
| 4 | <span dir="ltr">Nano Banana 3 (Google)</span> | <span dir="ltr">Arena Multi-Edit #3 (1,490)</span><br><span dir="ltr">AA Edit #7 (1,189±13)</span><br><span dir="ltr">DesignArena Edit #5 (1,388)</span> | \$0.34 / صورة (8K) | دقة 8K، 14 صورة مرجعية، وربط مباشر ببحث جوجل (Search Grounding) |
| 5 | <span dir="ltr">Muse Image 2 (Meta)</span> | <span dir="ltr">Arena T2I #7 (1,365)</span><br><span dir="ltr">DesignArena T2I #6 (1,404)</span> | \$0.01 / صورة | أسرع وأرخص خيار رائد (<7 ثوانٍ للصورة) |
| 6 | <span dir="ltr">FLUX 3.1 Image (Black Forest Labs)</span> | <span dir="ltr">AA T2I #10–11 (1,185 / 1,183)</span> | \$0.28 / صورة (4K) | 3 ثوانٍ للدقة القياسية و<15 ثانية لـ 4K |
| 7 | <span dir="ltr">Grok Imagine Image 2.0 (xAI)</span> | حضور قوي في لوحات التصويت التفضيلي | متاح ضمن باقات xAI | مرونة إبداعية عالية في الأنماط الفنية |
| 8 | <span dir="ltr">Reve 2.1</span> | توازن جيد في التوليد والنصوص | \$20 / 1,000 صورة | قيمة اقتصادية قوية للمشاريع الإنتاجية |
| 9 | <span dir="ltr">Krea 3 Ultra</span> | جودة بصرية وتفاصيل عالية | \$100 / 1,000 صورة | موجه للتصميم الفني والواقعية العالية |
| 10 | <span dir="ltr">Seedream 5.5 (ByteDance)</span> | إكمال قائمة العشرة الأوائل | اقتصادي | ثبات جيد في التوليد الإعلاني |

* **الاستبعادات الموثقة:** <span dir="ltr">`DALL-E`</span> (تقاعد رسمياً في مايو 2026)، <span dir="ltr">`Midjourney V9`</span> (صدر في 9 ديسمبر 2026 لكنه مستبعد لعدم توفر API رسمي للتقييم المستقل الآلي).
* **أفضل النماذج المحلية للصور:** <span dir="ltr">`FLUX 3 Image Klein`</span> (يعمل على 8–16GB VRAM)، <span dir="ltr">`Z-Image-Turbo`</span>، <span dir="ltr">`Ming-Image-0.2-Design`</span> (80GB)، <span dir="ltr">`MiniMax-H3-Image`</span>. مصدر إضافي: [BenchLeader Image Gen](https://www.benchleader.com/leaderboards/image-generation).

---

[← السابق](2-video.md) · [الرئيسية](../README.md) · [التالي →](4-arabic.md)

</div>
