# 快速開始

## 前置準備

1. Windows 系統 (7/8/10/11)
2. 帶交叉簽名的 EV 程式碼簽名憑證（本專案 **不提供任何憑證**）
3. [數位憑證安裝工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## 步驟一：安裝信任憑證

下載並執行 [數位憑證安裝工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)，依提示完成安裝。

靜默安裝：
```cmd
PikachuTestCert.exe /VERYSILENT   # 完全靜默（需系統管理員權限）
PikachuTestCert.exe /SILENT       # 僅隱藏確認對話框
```

## 步驟二：簽名檔案

### 使用亞洲誠信簽名工具（預設）

下載 [亞洲誠信簽名工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)，設定 `hook.ini`：

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>命令列簽名（signtool）</summary>

使用 `signtool` 簽名（RFC 3161，推薦）：

**RFC 3161 時間戳（SHA-256）：**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode 時間戳（SHA-1）：**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## 時間戳 URL 格式

```
http://<伺服器位址>/<yyyy-MM-ddTHH:mm:ss>
```

- 省略時間部分則使用目前真實時間
- 時間格式為 UTC

## 注意事項

::: warning 簽名時間順序
驅動版本時間 ≤ sys/dll 簽名時間 ≤ CAT 建立時間 ≤ CAT 簽名時間
:::

::: tip 無需自建服務
一般情況下直接使用公共時間戳服務即可，無需自建。
:::
