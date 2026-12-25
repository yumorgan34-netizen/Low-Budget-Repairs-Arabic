<div dir="rtl" align="center">

# تعريب Low-Budget Repairs — إصلاحات الميزانية المحدودة

تعريب عربي لِـ Low-Budget Repairs (نسخة Steam): نصوص اللعبة بالعربية، مع ضبط عرض النص العربي واتجاهه.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Low-Budget-Repairs-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.2**](https://github.com/yumorgan34-netizen/Low-Budget-Repairs-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Low-Budget-Repairs-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Low-Budget-Repairs-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

ترمّم شققًا من حقبة التسعينيات وتوازن بين السرعة والتكلفة والعميل: كل يوم عمل جديد بقراراته ومفاجآته. التعريب يغطّي **4,287 نصًا** (من أصل 4,380 نصًا في اللعبة): القوائم والإعدادات والعقود والرسائل والتنبيهات، مع ضبط عرض النص العربي واتجاهه.

| | |
|---|---|
| **اللعبة** | Low-Budget Repairs |
| **المعرّف على Steam** | [3167920](https://store.steampowered.com/app/3167920) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.2 — 2026-12-25 |
| **حجم الحزمة** | 75.8 م.ب |
| **صيغة التوزيع** | حزمة ZIP — برنامج تثبيت + ملفات ترجمة |

## ما الذي يشمله

- القوائم والإعدادات والعقود والرسائل والتنبيهات.
- أسماء الأدوات والمواد والأعطال وأوصافها.
- نصوص العمل اليومي التي تظهر أثناء اللعب.

## قبل التثبيت

- نسخة أصلية من **Low-Budget Repairs** على Steam (رقم اللعبة 3167920) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `LowBudgetRepairsArabic.exe`.
4. تأكّد من مجلد اللعبة (المجلد الذي فيه `LowBudgetRepairs.exe`). يكتشف البرنامج المجلد تلقائيًا من Steam عادةً؛ إن لم يظهر فاضغط **استعراض**.
5. اضغط **ثبّت التعريب**.
6. افتح اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
LowBudgetRepairsArabic.exe --install --game "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويأخذ نسخة احتياطية من كل ملف أصلي، ثم يثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `LowBudgetRepairsArabic.exe` نفسه واضغط **أزل التعريب**، أو نفّذ من موجه الأوامر داخل مجلد الحزمة:

```bat
LowBudgetRepairsArabic.exe --uninstall --game "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Low_Budget_Repairs_Arabic_v1.2.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تنبّه على البرامج غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- لا توجد خانة لغة عربية منفصلة في اللعبة؛ تُستبدل النصوص الأصلية بالعربية.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.2 — 2026-12-25

- حزمة جديدة ببرنامج تثبيت محدّث (إصلاحات في البرنامج).
- التعريب نفسه بلا تغيير في النصوص.

### v1.1 — 2026-12-25

- حزمة جديدة (75.8 م.ب) ببرنامج تثبيت بنقرة مزدوجة: يكتشف مجلد اللعبة، وفيه **ثبّت التعريب** و**أزل التعريب**، ولا يحتاج Python ولا اتصالًا بالإنترنت.
- التعريب نفسه (4,287 نصًا) بلا تغيير في النصوص.

### v1.0 — 2026-12-25

- الإصدار الأول: نصوص اللعبة بالعربية (4,287 نصًا من أصل 4,380) مع ضبط عرض النص العربي واتجاهه.

## الاعتمادات والحقوق

- **اللعبة:** Low-Budget Repairs — تطوير Gray2RGB، نشر Simplicity Games وPlayWay S.A.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Low-Budget Repairs (Steam): menus, settings, contracts, messages and alerts in Arabic, with correct Arabic text display and direction.

Install: close the game, unzip the pack, run `LowBudgetRepairsArabic.exe`, check the game folder (found automatically) and press **ثبّت التعريب** (install). No Python needed. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Low-Budget-Repairs-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
