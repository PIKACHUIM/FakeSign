# Firma dei driver

## Procedura completa di firma dei driver

### 1. Modificare il file INF

Imposta la data di `DriverVer` all'interno del periodo di validità del certificato di firma:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. Firmare i file SYS/DLL

L'orario di firma deve essere **≥ orario DriverVer**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Modificare l'ora di sistema

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. Generare il file CAT

È necessario installare il [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

**x86 + x64:**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

**Piattaforme complete:**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64,10_AU_X86,10_AU_X64,10_RS2_X86,10_RS2_X64,10_RS3_X86,10_RS3_X64,10_RS4_X86,10_RS4_X64,10_RS5_X86,10_RS5_X64,10_19H1_X86,10_19H1_X64,10_VB_X86,10_VB_X64,10_CO_X64,10_NI_X64,Server10_X64,SERVER2016_X64,ServerRS5_X64 /driver:.
```

### 5. Firmare il file CAT

L'orario di firma deve essere **≥ orario di creazione del file CAT**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Disabilitare l'imposizione della firma dei driver

### Sistemi con Secure Boot attivo (Win10 1607+)

- Utilizza EFIGuard o strumenti simili
- All'avvio entra in Modalità avanzata → Disabilita l'imposizione della firma dei driver del kernel

### Sistemi senza Secure Boot

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## Requisiti per la firma dei driver Windows

| Versione di Windows | Architettura | Requisito di firma |
|---------|------|---------|
| Vista / Win7 | 64 bit | Firma incorporata nel file o nel file di catalogo |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 bit | Firma SHA-2 |
| Win10 1607+ (Secure Boot) | 32/64 bit | Firma dell'autorità di certificazione radice Microsoft |
