# Signature de pilotes

## Processus complet de signature d'un pilote

### 1. Modifier le fichier INF

Définissez la date de `DriverVer` dans la période de validité du certificat de signature :

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. Signer les fichiers SYS/DLL

L'heure de signature doit être **≥ l'heure de DriverVer** :

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Modifier l'heure du système

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. Générer le fichier CAT

Nécessite l'installation du [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

**x86 + x64 :**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

**Toutes les plateformes :**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64,10_AU_X86,10_AU_X64,10_RS2_X86,10_RS2_X64,10_RS3_X86,10_RS3_X64,10_RS4_X86,10_RS4_X64,10_RS5_X86,10_RS5_X64,10_19H1_X86,10_19H1_X64,10_VB_X86,10_VB_X64,10_CO_X64,10_NI_X64,Server10_X64,SERVER2016_X64,ServerRS5_X64 /driver:.
```

### 5. Signer le fichier CAT

L'heure de signature doit être **≥ l'heure de création du CAT** :

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Désactiver l'imposition de la signature des pilotes

### Systèmes avec Secure Boot (Win10 1607+)

- Utilisez EFIGuard ou un outil similaire
- Démarrez en mode avancé → désactivez l'imposition de la signature des pilotes du noyau

### Systèmes sans Secure Boot

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## Exigences de signature des pilotes Windows

| Version du système | Architecture | Exigence de signature |
|-------------------|--------------|-----------------------|
| Vista / Win7 | 64 bits | Signature intégrée au fichier ou signature du fichier catalogue |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 bits | Signature SHA-2 |
| Win10 1607+ (Secure Boot) | 32/64 bits | Signature d'une autorité de certification racine Microsoft |
