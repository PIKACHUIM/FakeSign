# توقيع السائقين

## سير عمل توقيع السائق الكامل

### 1. تعديل ملف INF

عدّل تاريخ `DriverVer` ليكون ضمن فترة صلاحية شهادة التوقيع:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. توقيع ملفات SYS/DLL

يجب أن يكون وقت التوقيع **≥ وقت DriverVer**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. تعديل وقت النظام

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. إنشاء ملف CAT

يتطلب تثبيت [مجموعة أدوات برامج تشغيل Windows (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

**x86 + x64：**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

**جميع المنصات：**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64,10_AU_X86,10_AU_X64,10_RS2_X86,10_RS2_X64,10_RS3_X86,10_RS3_X64,10_RS4_X86,10_RS4_X64,10_RS5_X86,10_RS5_X64,10_19H1_X86,10_19H1_X64,10_VB_X86,10_VB_X64,10_CO_X64,10_NI_X64,Server10_X64,SERVER2016_X64,ServerRS5_X64 /driver:.
```

### 5. توقيع ملف CAT

يجب أن يكون وقت التوقيع **≥ وقت إنشاء CAT**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## تعطيل فرض توقيع السائق

### الأنظمة التي يكون فيها التشغيل الآمن (Secure Boot) مفعّلًا (Win10 1607+)

- استخدم EFIGuard أو أدوات مشابهة
- أقلع إلى الوضع المتقدّم → تعطيل فرض توقيع سائق النواة

### الأنظمة التي لا يكون فيها التشغيل الآمن مفعّلًا

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## متطلبات توقيع سائق Windows

| إصدار النظام | البنية | متطلبات التوقيع |
|---------|------|---------|
| Vista / Win7 | 64 بت | توقيع مضمّن في الملف أو توقيع ملف الفهرس (CAT) |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 بت | توقيع SHA-2 |
| Win10 1607+ (Secure Boot) | 32/64 بت | توقيع من مركز شهادات جذري تابع لـ Microsoft |
