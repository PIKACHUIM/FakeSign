# البدء السريع

## التحضير المسبق

1. نظام Windows (7/8/10/11)
2. شهادة توقيع كود EV موقّعة تبادليًا (هذا المشروع **لا يوفّر أي شهادات**)
3. [أداة تثبيت الشهادة الرقمية](https://github.com/PIKACHUIM/FakeSign/raw/refs/heads/main/Releases/PikachuTestCert.exe)

## الخطوة الأولى: تثبيت شهادة الثقة

نزّل [أداة تثبيت الشهادة الرقمية](https://github.com/PIKACHUIM/FakeSign/raw/refs/heads/main/Releases/PikachuTestCert.exe) وشغّلها، ثم أكمل التثبيت باتباع التعليمات.

التثبيت الصامت:
```cmd
PikachuTestCert.exe /VERYSILENT   # صامت تمامًا (يتطلب صلاحيات المسؤول)
PikachuTestCert.exe /SILENT       # إخفاء مربع التأكيد فقط
```

## الخطوة الثانية: توقيع الملفات

### استخدام signtool (مُوصى به)

**طابع زمني RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**طابع زمني Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

### استخدام أداة التوقيع AsiaTrust (亚洲诚信)

نزّل [أداة التوقيع AsiaTrust](https://github.com/PIKACHUIM/FakeSign/raw/refs/heads/main/Releases/TimestampClient.zip) واضبط `hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

## صيغة عنوان URL للطابع الزمني

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- إذا حُذف جزء الوقت فسيُستخدم الوقت الحقيقي الحالي
- صيغة الوقت بتوقيت UTC

## ملاحظات مهمة

::: warning ترتيب وقت التوقيع
وقت إصدار السائق ≤ وقت توقيع sys/dll ≤ وقت إنشاء CAT ≤ وقت توقيع CAT
:::

::: tip لا حاجة إلى الاستضافة الذاتية
في الأحوال العادية يكفي استخدام خدمة الطابع الزمني العامة مباشرة، دون الحاجة إلى الاستضافة الذاتية.
:::
