# HookSigntool

## المبدأ

يقوم HookSigntool باعتراض (Hook) عنوان URL لطلب الطابع الزمني الخاص بـ signtool في Windows ويستبدله بعنوان خادم الطابع الزمني ذاتي الاستضافة، وبذلك يحقق توقيعًا بطابع زمني مخصّص.

## طريقة الإعداد

عدّل `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## البناء

- افتح مشروع `SignTool/HookSigntool.sln` في Visual Studio
- اختر إعداد x64 / Release
- يُخرَج البناء إلى `bin/Release/`
