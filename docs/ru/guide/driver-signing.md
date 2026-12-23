# Подпись драйверов

## Полный процесс подписи драйвера

### 1. Измените INF-файл

Установите дату `DriverVer` в пределах срока действия сертификата подписи:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. Подпишите файлы SYS/DLL

Время подписи должно быть **≥ времени DriverVer**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Измените системное время

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. Создайте CAT-файл

Требуется [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

### 5. Подпишите CAT-файл

Время подписи должно быть **≥ времени создания CAT**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Отключение обязательной проверки подписи драйверов

### С безопасной загрузкой (Win10 1607+)

- Используйте EFIGuard или аналогичные инструменты
- Загрузитесь в расширенные параметры → «Отключить обязательную проверку подписи драйверов»

### Без безопасной загрузки

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```
