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

## تنزيل مباشر للحزم
| الجهاز | الرابط الثابت (أحدث دائماً) |
| --- | --- |
| ويندوز — حزمة كاملة | `releases/latest/download/SPOS-Solah-PC-Windows-x64.zip` |
| ويندوز — مثبّت كامل تقليدي | `releases/latest/download/SPOS-Solah-PC-Windows-Setup-x64.exe` |
| لينكس — المثبّت ⭐ (أوبونتو/ديبيان/منت/زورين) | `releases/latest/download/SPOS-Solah-PC-Linux-x64.deb` |
| لينكس — محمول بلا تثبيت (أي توزيعة) | `releases/latest/download/SPOS-Solah-PC-Linux-x64.AppImage` |
| لينكس — حزمة كاملة (zip) | `releases/latest/download/SPOS-Solah-PC-Linux-x64.zip` |

(أضف `https://github.com/spos-systems/downloads-pos-pc-platform/` قبل كل مسار)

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

## 🔄 آخر تحديث — v1.9.33 (نظام الوحدات المتعددة الكامل — قطعة وكيس وكرتونة)

**طلب المالك**: «الوحدات لا تقتصر على اثنين — قطعة وكيس وكرتونة ولكل منها حجم مختلف» و«لا تنس الشراء — يمكن شراء كرتونة مغلقة وبيعها بالقطع» — نُفذ كاملاً على المنصات الثلاث بلا تربيك للمدخل ولا المستخدم:

- 🧱 **سلسلة وحدات أي عدد لكل صنف**: القطعة أساس والوحدات الوسيطة (كيس يحتوي 12 قطعة…) والكرتونة قمة — عمود واحد مترحّل آمناً فلا شيء يتكسر والمنتجات القائمة تعمل كما كانت.
- 🛒 **إصلاح كارثة الشراء**: الشراء كان يضيف كرتونات كاملة عند شراء قطع (24 قطعة = 24 كرتونة!) — الآن منتقي وحدة لكل سطر (الكرتونة المغلقة افتراضياً) والمخزون يُوزن بمعامل الوحدة.
- 🔄 **دورة حياة كاملة**: البيع بأي وحدة والمرتجع (بيع وشراء) وتحويل عرض السعر وتعديل الفاتورة بمعامل وحدة السطر — شراء الكرتونة وبيعها قطعاً وأكياساً يعمل حرفياً.
- 💰 **الأسعار بلا تعقيد**: سعر الكيس مشتق تلقائياً (سعر القطعة × 12) وبمستوى «جملة الجملة» من أسعار المستوى نفسه، وسعر صريح اختياري لكل وحدة.
- 📦 **الموجة الكاملة نُشرت**: كل الروابط الدائمة أعلاه وpc-latest.json تشير الآن إلى v1.9.33 — المثبّت الجميل SPOS-Solah-PC-Setup.exe ومثبّت NSIS الكامل وحزمتا ويندوز ولينكس (AppImage/deb/zip) كلها مرفوعة في https://github.com/spos-systems/downloads-pos-pc-platform/releases/tag/v1.9.33 — وسجل التغيير الكامل: https://github.com/spos-systems/pos-pc-platform/releases/tag/v1.9.33
- 📲 المحمولة (v1.119 — نفس نظام الوحدات): https://github.com/spos-systems/pos-mobile-platform/releases/latest/download/SPOS-v1.119-release.apk
- ☁️ السحابية (v1.17.122 — نفس نظام الوحدات، موجة كاملة ويندوز/لينكس/أندرويد): https://github.com/spos-systems/downloads/releases/latest/download/SPOS-Solah-Cloud-Setup.exe

## سجل التحديثات — v1.9.32 (إصلاح الرصيد الدائن المتجمد — الموجة الكاملة)


**بلاغ المالك**: «سببت خطأ فادح في pos-mobile-platform فكل عمليات البيع والدفع تفسد وتظهر حدث خطأ اثناء حفظ الفاتورة اصلحه رابنه وتحقق من بقيه المستودعات» — فُحصت منظومة الكمبيوتر أولاً: **عطل حفظ الفاتورة غير موجودة فيها** (إعلان الرصيد الدائن خارج معاملة القاعدة من الأساس)، وأُصلح عُطلٌ ثانٍ وُجد فيها:

- 🧊 **الرصيد الدائن كان متجمداً**: الدفع من نقطة البيع بترك حقل «المبلغ المدفوع» فارغاً كان يسجّل الفاتورة مدفوعة نقدياً بالكامل فلا يُخصم من رصيد الزبون شيء — صار **«رصيده أولاً والنقدي يسدّ الباقي»** والرصيد ينقص فعلاً بعد كل فاتورة.
- 📦 **الموجة الكاملة نُشرت**: كل الروابط الدائمة أعلاه وpc-latest.json تشير الآن إلى v1.9.32 — المثبّت الجميل SPOS-Solah-PC-Setup.exe ومثبّت NSIS الكامل وحزمتا ويندوز ولينكس (AppImage/deb/zip) كلها مرفوعة في https://github.com/spos-systems/downloads-pos-pc-platform/releases/tag/v1.9.32 — وسجل التغيير الكامل: https://github.com/spos-systems/pos-pc-platform/releases/tag/v1.9.32
- 📲 المحمولة (الإصدار العاجل v1.118 — عطل حفظ الفاتورة أُصلح): https://github.com/spos-systems/pos-mobile-platform/releases/latest/download/SPOS-v1.118-release.apk
