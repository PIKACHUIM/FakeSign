# 驅動簽名

## 完整驅動簽名流程

### 1. 修改 INF 檔案

將 `DriverVer` 的日期修改到簽名憑證的有效期間內：

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. 簽名 SYS/DLL 檔案

簽名時間需 **≥ DriverVer 時間**：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. 修改系統時間

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. 產生 CAT 檔案

需要安裝 [Windows 驅動程式工具包 (WDK)](https://learn.microsoft.com/zh-cn/windows-hardware/drivers/download-the-wdk)。

**x86 + x64：**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

**完整平台：**
```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64,10_AU_X86,10_AU_X64,10_RS2_X86,10_RS2_X64,10_RS3_X86,10_RS3_X64,10_RS4_X86,10_RS4_X64,10_RS5_X86,10_RS5_X64,10_19H1_X86,10_19H1_X64,10_VB_X86,10_VB_X64,10_CO_X64,10_NI_X64,Server10_X64,SERVER2016_X64,ServerRS5_X64 /driver:.
```

### 5. 簽名 CAT 檔案

簽名時間需 **≥ CAT 建立時間**：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## 停用驅動程式強制簽章

### 已開啟安全開機的系統（Win10 1607+）

- 使用 EFIGuard 或類似工具
- 開機進入進階模式 → 停用核心驅動程式強制簽章

### 未開啟安全開機的系統

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```

## Windows 驅動程式簽名要求

| 系統版本 | 架構 | 簽名要求 |
|---------|------|---------|
| Vista / Win7 | 64 位元 | 內嵌檔案或目錄檔案簽名 |
| Win8 / 8.1 / 10 (1507-1511) | 32/64 位元 | SHA-2 簽名 |
| Win10 1607+ (安全開機) | 32/64 位元 | 微軟根憑證授權單位簽名 |
