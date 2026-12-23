# البناء والتجميع

## TSWorker (خدمة Cloudflare Workers للطابع الزمني)

```bash
cd TSWorker
npm install
npm run dev      # تطوير محلي
npm run deploy   # النشر إلى Cloudflare
```

المكوّنات التقنية: TypeScript + Hono + Cloudflare Workers

## TimeTool (خادم الطابع الزمني لنظام Windows)

### متطلبات البيئة

- Visual Studio 2019+
- .NET Framework 4.8

### البناء

```bash
cd TimeTool
# افتح TimeStamping.sln باستخدام Visual Studio
# أو من سطر الأوامر:
msbuild TimeStamping.sln /p:Configuration=Release
```

مجلد الإخراج: `TimeTool/TimeStamping/bin/Release/`

## SignTool (HookSigntool)

### تعديل الإعدادات

عدّل `SignTool/hook.ini` لتغيير عنوان خادم الطابع الزمني:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

### البناء

افتح مشروع `SignTool/HookSigntool.sln` في Visual Studio، واختر إعداد Release ثم ابنِ المشروع.
