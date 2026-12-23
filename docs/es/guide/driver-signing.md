# Firma de controladores

## Flujo completo de firma de controladores

### 1. Modificar el archivo INF

Ajuste la fecha de `DriverVer` para que quede dentro del periodo de validez del certificado de firma:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. Firmar los archivos SYS/DLL

La hora de firma debe ser **≥ la hora de DriverVer**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Modificar la hora del sistema

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. Generar el archivo CAT

Requiere instalar el [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

### 5. Firmar el archivo CAT

La hora de firma debe ser **≥ la hora de creación del CAT**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Deshabilitar la comprobación obligatoria de firma de controladores

### En sistemas con Arranque seguro activado (Win10 1607+)

- Use EFIGuard o herramientas similares
- Arranque en Opciones avanzadas → Deshabilitar la comprobación obligatoria de firma de controladores

### En sistemas sin Arranque seguro

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## Requisitos de firma de controladores en Windows

| Versión del sistema | Arquitectura | Requisito de firma |
|---------------------|--------------|--------------------|
| Vista / Win7 | 64 bits | Firma incrustada en el archivo o firma del archivo de catálogo |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 bits | Firma SHA-2 |
| Win10 1607+ (Arranque seguro) | 32/64 bits | Firma de una CA raíz de Microsoft |
