# Treibersignatur

## Vollständiger Treibersignatur-Ablauf

### 1. INF-Datei anpassen

Setzen Sie das Datum von `DriverVer` in den Gültigkeitszeitraum des Signaturzertifikats:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. SYS-/DLL-Dateien signieren

Die Signierzeit muss **≥ der DriverVer-Zeit** sein:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Systemzeit einstellen

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. CAT-Datei generieren

Erfordert das [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

### 5. CAT-Datei signieren

Die Signierzeit muss **≥ der Erstellungszeit der CAT-Datei** sein:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Erzwungene Treibersignatur deaktivieren

### Mit Secure Boot (Win10 1607+)

- EFIGuard oder ähnliche Werkzeuge verwenden
- In die erweiterten Startoptionen booten → Erzwungene Treibersignatur deaktivieren

### Ohne Secure Boot

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```
