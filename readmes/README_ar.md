<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>مجموعة أدوات التوقيع الوهمي لسائقات Windows استنادًا إلى خدمة طابع زمني (TSA) ذاتية الاستضافة</em></p>
  <p>مع شهادة EV موقّعة تبادليًا (cross-signed)، يكتمل توثيق توقيع السائق عبر وقت توقيع مخصّص</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="ترخيص مفتوح المصدر" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="المنصات المدعومة" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="النجوم" /></a>

📖 [الوثائق الإلكترونية](https://fakesign.pages.dev) · 🔑 [طلب شهادة طابع زمني](https://testca.524228.xyz/) · ⚠️ [إخلاء المسؤولية](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | العربية

</div>

---

> [!WARNING]
> هذا المشروع مخصّص فقط لأبحاث أمن الشبكات والتعلّم وتصحيح تطوير السائقين، ويُحرَّم تحريمًا تامًا استخدامه في أي أغراض غير قانونية أو مخالفة.

## البدء السريع

1. شغّل [أداة تثبيت الشهادة](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) للثقة في الشهادة الجذرية؛ ويمكن إضافة `/VERYSILENT` بصلاحيات المسؤول للتثبيت الصامت.
2. جهّز شهادة توقيع كود EV موقّعة تبادليًا (هذا المشروع لا يوفّر أي شهادات).

اختر إحدى طريقتَي التوقيع أدناه:

### استخدام أداة التوقيع TrustAsia (الافتراضي)

فك ضغط [أداة التوقيع TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)، وعدّل `TimeStamp` و`ServerURL` في `hook.ini`، ثم اختر «الطابع الزمني المحدّد» (Defined Timestamp) في `DSignTool.exe` ووقّع في وضع السائق.

<details>
<summary>التوقيع عبر سطر الأوامر (signtool)</summary>

وقّع باستخدام `signtool` (RFC 3161، مُوصى به):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

يمكن للأنظمة القديمة استخدام طابع زمني Authenticode بخوارزمية SHA-1 بدلًا من ذلك:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

تحتاج ملفات السائق أيضًا إلى إنشاء ملف CAT وتوقيعه، راجع [سير عمل توقيع السائق](#سير-عمل-توقيع-السائق).

> الطوابع الزمنية في العناوين وفي `hook.ini` بتوقيت UTC، فمثلًا `2015-01-01T00:00:00` يقابل `2015-01-01 08:00:00` بتوقيت بكين.

## خدمات الطابع الزمني العامة

يمكنك استخدام الخدمات العامة التالية مباشرة، فشهاداتها الجذرية مضمّنة في أداة تثبيت الشهادة:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

صيغة العنوان: `http://<server>/<yyyy-MM-ddTHH:mm:ss>`، وإذا حُذف الوقت فسيُستخدم الوقت الحالي للخادم.

## نظرة عامة على الوظائف

شراء شهادة توقيع الكود مكلف للغاية، كما أوقفت Microsoft في يوليو 2019 إصدار شهادات CA الموقّعة تبادليًا لشهادات EV؛ ومع ذلك تظل شهادات EV الموقّعة تبادليًا الصادرة قبل ذلك التاريخ قادرة على توقيع السائقين مباشرة.

يعتمد FakeSign على خدمة طابع زمني ذاتية الاستضافة لتحديد وقت توقيع عشوائي، بحيث يقع الطابع الزمني ضمن فترة صلاحية الشهادة، وبذلك يكتمل توثيق توقيع السائق.

- يدعم البروتوكولين RFC 3161 (`/tr`) وAuthenticode (`/t`)
- يدعم ملخّصات SHA-1 وSHA-256 وSHA-384 وSHA-512 وSM3 ومفاتيح RSA وECC وSM2
- يدعم النشر على Cloudflare Workers وخدمة Windows المحلية وDocker

## سير عمل توقيع السائق

1. عدّل `DriverVer` في ملف `.inf` ليكون ضمن فترة صلاحية الشهادة، مثل `DriverVer = 01/01/2015,1.0.1.0`.
2. وقّع ملفات SYS وDLL كما هو موضّح أعلاه، على ألّا يكون وقت التوقيع أسبق من `DriverVer`.
3. اضبط وقت النظام على وقت لا يسبق `DriverVer`.
4. أنشئ ملف CAT باستخدام `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. وقّع ملف CAT على ألّا يكون وقت التوقيع أسبق من وقت إنشاء ملف CAT:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> ترتيب الوقت: `وقت DriverVer` ≤ `وقت توقيع SYS/DLL` ≤ `وقت إنشاء CAT` ≤ `وقت توقيع CAT`. لمزيد من معاملات المنصات وطرق تعطيل فرض توقيع السائق راجع [وثائق توقيع السائق](../docs/ar/guide/driver-signing.md).

## الاستضافة الذاتية لخدمة الطابع الزمني

في الأحوال العادية يكفي استخدام خدمة الطابع الزمني العامة مباشرة. وعند الحاجة إلى شهادة مخصّصة أو نشر خاص يمكنك اختيار إحدى الطرق التالية:

- **Cloudflare Workers (مُوصى به)**: اضبط `TSA_CERT` و`TSA_KEYS` (يُفضّل استخدام `wrangler secret`) و`TSA_TYPE` و`TSA_FAKE` في `TSWorker/wrangler.toml`، ثم نفّذ `cd TSWorker && npm install && npm run deploy`.
- **خدمة Windows المحلية**: ضع `TSA.crt` و`TSA.key` في المجلد نفسه الذي يوجد فيه `TimeStamping.exe`، وعدّل `config.json` حسب الحاجة، ثم شغّلها بصلاحيات المسؤول.
- **Docker**: ضع الشهادة في `DockerUI/app/`، ونفّذ `docker build -t tsa-server ./DockerUI`، ثم `docker run --rm -p 80:80 tsa-server`.

يمكنك طلب شهادة الطابع الزمني من [الشهادة الجذرية العامة التجريبية لـ Pikachu](https://testca.524228.xyz/)، أو الرجوع إلى [دليل XCA](https://code.52pika.cn/index.php/archives/330/) لإصدارها بنفسك. يجب أن تتضمن الشهادة استخدام المفتاح الموسّع الخاص بالطابع الزمني، مع إعداد عناوين صالحة لقوائم الإبطال أو خدمة حالة الشهادة عبر الإنترنت، ويجب أن تدعم الخدمة SHA-1 وSHA-256 معًا.

راجع [وثائق الاستضافة الذاتية](../docs/ar/guide/deploy-tsa.md) للتفاصيل.

## البناء من المصدر

- **TSWorker**: نفّذ `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: يتطلب Visual Studio 2019 أو أحدث و.NET Framework 4.8، ونفّذ `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: بعد تثبيت Detours افتح `SignTool/HookSigntool.sln` في Visual Studio لتبني المشروع، راجع [SignTool/README.md](../SignTool/README.md) للإعدادات
- **موقع الوثائق**: نفّذ `cd docs && npm install && npm run dev`

التنزيلات المُجمّعة مسبقًا: [أداة تثبيت الشهادة](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [أداة التوقيع TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [خدمة الطابع الزمني](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [الحزمة الشاملة (2 في 1)](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## المساعدة والدعم

- [الوثائق الإلكترونية](https://fakesign.pages.dev) · [الوثائق العربية](../docs/ar/guide/introduction.md) · [مقالة المؤلف](https://code.52pika.cn/index.php/archives/277/)
- للإبلاغ عن مشكلة أو تقديم اقتراح: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## الترخيص مفتوح المصدر

هذا المشروع مفتوح المصدر بموجب ترخيص [MIT](../LICENSE).

## المراجع والشكر

- [مكتبة توقيع الطابع الزمني وخادم العرض التوضيحي المحلي](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny، منتدى 吾爱破解
- [النسخة المعدّلة من أداة التوقيع الرقمي AsiaTrust (亚洲诚信)](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny، منتدى 吾爱破解
- [ملخّص موجز حول توثيق توقيع سائقات Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK، BiliBili
- [تزوير الشهادات الرقمية واستغلالها](https://www.bilibili.com/read/cv9802857/) — MIAIONE، BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## إخلاء المسؤولية

هذا المشروع مخصّص فقط لأبحاث أمن الشبكات والتعلّم وتصحيح تطوير السائقين، ويُحرَّم تحريمًا تامًا استخدامه في أي أغراض غير قانونية أو مخالفة. للاطّلاع على الشروط الكاملة راجع [إخلاء المسؤولية](../Argument/Disclaimer-English.MD).
