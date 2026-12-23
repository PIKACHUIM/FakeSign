# Assinatura de drivers

## Fluxo completo de assinatura de drivers

### 1. Modificar o arquivo INF

Defina a data de `DriverVer` dentro da validade do certificado de assinatura:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. Assinar os arquivos SYS/DLL

O horário de assinatura deve ser **≥ horário do DriverVer**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. Alterar o horário do sistema

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. Gerar o arquivo CAT

É necessário instalar o [Windows Driver Kit (WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk).

**x86 + x64:**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

**Plataformas completas:**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64,10_AU_X86,10_AU_X64,10_RS2_X86,10_RS2_X64,10_RS3_X86,10_RS3_X64,10_RS4_X86,10_RS4_X64,10_RS5_X86,10_RS5_X64,10_19H1_X86,10_19H1_X64,10_VB_X86,10_VB_X64,10_CO_X64,10_NI_X64,Server10_X64,SERVER2016_X64,ServerRS5_X64 /driver:.
```

### 5. Assinar o arquivo CAT

O horário de assinatura deve ser **≥ horário de criação do CAT**:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## Desativar a imposição de assinatura de drivers

### Sistemas com Secure Boot ativado (Win10 1607+)

- Use o EFIGuard ou ferramentas semelhantes
- Inicie no modo avançado → desative a imposição de assinatura de drivers do kernel

### Sistemas sem Secure Boot

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## Requisitos de assinatura de drivers do Windows

| Versão do sistema | Arquitetura | Requisito de assinatura |
|-------------------|-------------|-------------------------|
| Vista / Win7 | 64 bits | Assinatura embutida no arquivo ou assinatura do arquivo de catálogo |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 bits | Assinatura SHA-2 |
| Win10 1607+ (Secure Boot) | 32/64 bits | Assinatura emitida pela autoridade raiz da Microsoft |
