# SPOS PC Downloads
حزم تحديث منظومة صولة للكمبيوتر — SPOS Solah PC application packages.

## التثبيت — الطريقة الموصى بها 🌟

### لينكس (سطر واحد)
```bash
curl -fsSL https://raw.githubusercontent.com/spos-systems/downloads-pos-pc-platform/main/SPOS-Solah-PC-Linux-Install.sh | sudo bash
```
ينزّل أحدث إصدار رسمي، يتحقق من بصمته SHA256، ويثبّته عبر apt.

> 💡 **ظهرت لديك رسالة «Snap version of curl» أو فشل التنزيل؟** لا مشكلة —
> المثبّت الحديث يتجاوزها تلقائياً (يستخدم wget الأصلي أولاً، أو يمرر تنزيل
> curl عبر stdout بدل الكتابة في /tmp الذي تحجبه Snap). وإن أحببت بديلاً صريحاً:
> ```bash
> wget -qO- https://raw.githubusercontent.com/spos-systems/downloads-pos-pc-platform/main/SPOS-Solah-PC-Linux-Install.sh | sudo bash
> ```

### ويندوز
حمّل المثبّت الجميل الصغير وشغّله — ينزّل أحدث إصدار ويثبّته تلقائياً على جهازك
(نفس مثبّت السحابية: واجهة عربية متحركة، تنزيل قابل للاستئناف، تحقق بصمة،
وتثبيت RustDesk للدعم عن بعد دائماً مع المنظومة):

```
https://github.com/spos-systems/downloads-pos-pc-platform/releases/latest/download/SPOS-Solah-PC-Setup.exe
```

## تنزيل مباشر للحزم (v1.9.35)

> **قاعدة النشر الدائمة (قرار المالك):** كل حزمة تُرفع باسمها المرقّم مرة
> واحدة — لا نسخ ثانية بأسماء ثابتة، فلا يضخم المستودع بمرايا مطابقة.
> الاستثناء الوحيد: المُطلِق الخفيف أعلاه (يخاطبه الرابط الدائم دائماً).

| الجهاز | الملف |
| --- | --- |
| ويندوز — مثبّت كامل | [SPOS-Solah-PC-Windows-Setup-x64-v1.9.35.exe](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.35/SPOS-Solah-PC-Windows-Setup-x64-v1.9.35.exe) |
| ويندوز — حزمة كاملة | [SPOS-Solah-PC-Windows-x64-v1.9.35.zip](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.35/SPOS-Solah-PC-Windows-x64-v1.9.35.zip) |
| لينكس — المثبّت ⭐ (أوبونتو/ديبيان/منت/زورين) | [SPOS-Solah-PC-Linux-x64-v1.9.35.deb](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.35/SPOS-Solah-PC-Linux-x64-v1.9.35.deb) |
| لينكس — محمول بلا تثبيت (أي توزيعة) | [SPOS-Solah-PC-Linux-x64-v1.9.35.AppImage](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.35/SPOS-Solah-PC-Linux-x64-v1.9.35.AppImage) |
| لينكس — حزمة كاملة (zip) | [SPOS-Solah-PC-Linux-x64-v1.9.35.zip](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.35/SPOS-Solah-PC-Linux-x64-v1.9.35.zip) |
| البصمات | [SHA256SUMS.txt](https://github.com/spos-systems/downloads-pos-pc-platform/releases/download/v1.9.34/SHA256SUMS.txt) |

### 🐧 تثبيت لينكس عبر حزمة .deb (أوبونتو/ديبيان/منت/زورين)
نزّل الحزمة من الجدول أعلاه، ثم من الطرفية داخل مجلد التنزيلات:
```bash
sudo apt install ./SPOS-Solah-PC-Linux-x64.deb
```

> ⚠️ **مركز تطبيقات أوبونتو (الواجهة الرسومية) لا يثبّت ملفات .deb المحلية**
> في الإصدارات الحديثة (22.04 وأحدث): النقر المزدوج على الحزمة قد لا يفعل
> شيئاً أو يعرض خطأ «غير مدعوم / not supported». هذا قصور معروف في أوبونتو
> نفسها وليس في حزمتنا. الحلول: سطر الأوامر أعلاه، أو المثبّت بسطر واحد في
> أعلى الصفحة (الأسهل)، أو ثبّت `gdebi` بـ `sudo apt install gdebi` ثم افتح
> به ملف الحزمة.

بعد التثبيت ستجد «SPOS Solah PC» في قائمة التطبيقات. للإزالة: `sudo apt remove spos-solah-pc`
(AppImage يعمل مباشرة بدون تثبيت: `chmod +x SPOS-Solah-PC-Linux-x64.AppImage && ./SPOS-Solah-PC-Linux-x64.AppImage`)

الدعم الفني: 0935535606 • واتساب: +218 93 553 5606 • spos.ly

## 🔄 آخر تحديث — v1.9.35 (النوافذ لا تتقلص على شاشات الكمبيوتر + رابط التعريف الرسمي)

**ببساطة:** أصلحنا كل النوافذ في نسخة الكمبيوتر — كانت النافذة تتقلص على
حسب المحتوى الذي بداخلها حتى تبدو شريطاً ضيقاً وسط شاشة عريضة (نافذة
تعديل المنتج كانت 405 بكسل وسط شاشة 1900!). الآن لكل نافذة حد أدنى مريح
للعرض لا تنزل تحته، ونافذة المنتج صارت أوسع بعمودين مريحين. وزر «تعرف
على المنظومة» في شاشة الدخول يفتح الموقع الرسمي لنسخة الكمبيوتر
pos-pc.spos.ly في متصفحكم.

- 📐 **حد أدنى لعرض كل النوافذ** (اقتراح المالك نفسه): النافذة تملأ سقف
  عرضها دوماً ولها أرضية 560 بكسل لا تنزل تحتها أي نافذة في أي صفحة
- 🪟 **نافذة المنتج أوسع**: سقفها صار 672 بكسل — الحقول بعمودين مريحين
  بدل عمود واحد مضغوط، والعرض ثابت لا يتقلص مع تبديل التبويبات
- 🔍 **زر «تعرف على المنظومة»** في شاشة الدخول يفتح الموقع الرسمي لنسخة
  الكمبيوتر `pos-pc.spos.ly` في متصفح النظام الافتراضي
- 🧹 **قواعد النشر الدائمة** (قرار المالك): لا أندرويد في المستودعات
  العامة (متجر جوجل حصراً)، لا تكرار للأصول، وصف ودود يتصدر كل تحديث،
  ولا سورس كود مع الريليزات أبداً (ريليزات للحزم الجاهزة حصراً)
- 📦 الموجة الكاملة: المُطلِق الخفيف + مثبّت NSIS الكامل + حزمتا
  ويندوز ولينكس (AppImage/deb/zip)، وpc-latest.json يشير إلى v1.9.35:
  https://github.com/spos-systems/downloads-pos-pc-platform/releases/tag/v1.9.35
- ☁️ السحابية (نفس إصلاح النوافذ في v1.17.125): حمّل
  `SPOS-Solah-Cloud-Setup.exe` من https://github.com/spos-systems/downloads
- ☁️ السحابية (نفس الإصلاحات): حمّل `SPOS-Solah-Cloud-Setup.exe` من
  https://github.com/spos-systems/downloads — المُطلِق الخفيف الدائم
  ينزّل أحدث إصدار بنفسه

## سجل التحديثات — v1.9.32 (إصلاح الرصيد الدائن المتجمد — الموجة الكاملة)


**بلاغ المالك**: «سببت خطأ فادح في pos-mobile-platform فكل عمليات البيع والدفع تفسد وتظهر حدث خطأ اثناء حفظ الفاتورة اصلحه رابنه وتحقق من بقيه المستودعات» — فُحصت منظومة الكمبيوتر أولاً: **عطل حفظ الفاتورة غير موجودة فيها** (إعلان الرصيد الدائن خارج معاملة القاعدة من الأساس)، وأُصلح عُطلٌ ثانٍ وُجد فيها:

- 🧊 **الرصيد الدائن كان متجمداً**: الدفع من نقطة البيع بترك حقل «المبلغ المدفوع» فارغاً كان يسجّل الفاتورة مدفوعة نقدياً بالكامل فلا يُخصم من رصيد الزبون شيء — صار **«رصيده أولاً والنقدي يسدّ الباقي»** والرصيد ينقص فعلاً بعد كل فاتورة.
- 📦 **الموجة الكاملة نُشرت**: كل الروابط الدائمة أعلاه وpc-latest.json تشير الآن إلى v1.9.32 — المثبّت الجميل SPOS-Solah-PC-Setup.exe ومثبّت NSIS الكامل وحزمتا ويندوز ولينكس (AppImage/deb/zip) كلها مرفوعة في https://github.com/spos-systems/downloads-pos-pc-platform/releases/tag/v1.9.32 — وسجل التغيير الكامل: https://github.com/spos-systems/pos-pc-platform/releases/tag/v1.9.32
- 📲 المحمولة (الإصدار العاجل v1.118 — عطل حفظ الفاتورة أُصلح): https://github.com/spos-systems/pos-mobile-platform/releases/latest/download/SPOS-v1.118-release.apk
