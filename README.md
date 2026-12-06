# Phyt — المعمل الافتراضي للعقاقير · Virtual Pharmacognosy Lab

معمل عقاقير بميكروسكوب ضوئي تفاعلي للتدريب على التعرف على العينات النباتية — **كل العينات بصور حقيقية تحت الميكروسكوب**.

## العينات (6) — بصور حقيقية

| العينة | الاسم العلمي | الصورة الحقيقية |
|---|---|---|
| سنامكي | *Senna alexandrina Mill.* | `assets/real/senna-real.jpg` — قطاع عرضي في الورقة (T.S.) |
| داتورة | *Datura stramonium L.* | `assets/real/datura-real.png` — منظر سطحي للبشرة والثغور |
| ديجيتاليس (قفاز الثعلب) | *Digitalis purpurea L.* | `assets/real/digitalis-real.jpg` — قطاع عرضي بالشعيرات |
| زنجبيل | *Zingiber officinale Roscoe* | `assets/real/ginger-real.jpg` — أنسجة الريزوم |
| قرنفل | *Syzygium aromaticum (L.) Merr. & L.M.Perry* | `assets/real/clove-real.jpg` — مسحوق من ميكروسكوب المعمل |
| كركم | *Curcuma longa L.* | `assets/real/turmeric-real.jpg` — حبيبات نشا في المسحوق |

صور إضافية في `assets/real/`: `senna-real-2.png`، `datura-real-2.jpg`.

## المميزات

- **ميكروسكوب تفاعلي بالصور الحقيقية**: سحب الشريحة، تكبير 4×–100×، ضبط التركيز والإضاءة، شريط مقياس — مع وضع «محاكاة» اختياري بنفس العناصر.
- **نقاط تعليمية على الصور الحقيقية**: اضغط أي نقطة صفراء لمعرفة العنصر الظاهر فعلًا في الصورة.
- **معرض صور حقيقية** (8 صور) + رفع صورك الخاصة من جهازك للتدريب عليها.
- **42 عنصرًا تشخيصيًا** مع الاسم العلمي والوظيفة والقيمة التشخيصية.
- **مكتبة عينات** بصور حقيقية، بحث وفلترة، وشريط تقدّم لكل عينة.
- **أطلس العناصر** مصنّف حسب النوع.
- **اختبار Spotter عملي** بأسئلة من الصور الحقيقية نفسها مع تصحيح فوري.
- حفظ التقدّم في المتصفح (localStorage).

## التشغيل

```bash
python3 -m http.server 8000
# ثم افتح http://localhost:8000
```

## النشر على Vercel

```bash
npx vercel --prod
```

## مصادر الصور الحقيقية

- سنامكي: قطاع عرضي منشور (Academia.edu — Morphological and Anatomical Properties of Senna alexandrina) + لوحة بشرة وثغور (Authorea).
- داتورة: منظر سطحي للبشرة والثغور (Microscopy of Nature — stomata).
- ديجيتاليس: قطاع عرضي بورقة قفاز الثعلب بالشعيرات (Nature Picture Library / Visuals Unlimited).
- زنجبيل: أنسجة ريزوم تحت الميكروسكوب (PMC — Zingiber officinale rhizome tissues).
- قرنفل: صورة مسحوق من ميكروسكوب معمل الجامعة (من الطالب).
- كركم: حبيبات نشا في مسحوق الكركم (Eurofins — turmeric microscopy).

> **ملاحظة علمية:** الصور الحقيقية للتدريب على التعرف على الأنماط — ارجع دائمًا للشرائح المرجعية في الامتحان العملي.
