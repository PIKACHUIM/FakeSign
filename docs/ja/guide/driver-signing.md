# ドライバー署名

## ドライバー署名の完全な手順

### 1. INF ファイルの変更

`DriverVer` の日付を署名証明書の有効期間内に設定します：

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. SYS/DLL ファイルへの署名

署名時刻は **DriverVer の時刻以上**である必要があります：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. システム時刻の設定

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. CAT ファイルの生成

[Windows Driver Kit（WDK）](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)が必要です。

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

### 5. CAT ファイルへの署名

署名時刻は **CAT の作成時刻以上**である必要があります：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## ドライバー署名の強制を無効にする

### セキュアブート有効時（Win10 1607 以降）

- EFIGuard などのツールを使用する
- 詳細オプションで起動 → ドライバー署名の強制を無効にする

### セキュアブート無効時

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```
