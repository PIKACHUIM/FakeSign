<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>基於自建時間戳服務（TSA）的 Windows 驅動程式偽簽名工具集</em></p>
  <p>搭配 EV 交叉簽名憑證，透過自訂簽名時間完成驅動程式簽名驗證</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E9%96%8B%E6%BA%90%E6%8E%88%E6%AC%8A-MIT-blue.svg" alt="開源授權" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="支援平台" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A8%99%E6%98%9F&color=%23ED8936&logo=github" alt="標星" /></a>

📖 [線上文件](https://fakesign.pages.dev) · 🔑 [申請時間戳憑證](https://testca.524228.xyz/) · ⚠️ [免責聲明](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | 繁體中文 | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> 本專案僅供網路安全技術研究、學習與驅動程式開發除錯使用，嚴禁任何違法違規用途。

## 快速開始

1. 執行[憑證安裝工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)信任根憑證，以系統管理員權限執行時可加上 `/VERYSILENT` 靜默安裝。
2. 準備帶交叉簽名的 EV 程式碼簽名憑證（本專案不提供任何憑證）。

選擇以下任一方式簽名：

### 使用亞洲誠信簽名工具（預設）

解壓縮[亞洲誠信簽名工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)，修改 `hook.ini` 中的 `TimeStamp` 與 `ServerURL`，在 `DSignTool.exe` 中選擇「定義的時間戳」後以驅動模式簽名。

<details>
<summary>命令列簽名（signtool）</summary>

使用 `signtool` 簽名（RFC 3161，推薦）：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

舊版系統可改用 SHA-1 的 Authenticode 時間戳：

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

驅動程式檔案還需產生並簽名 CAT，見[驅動簽名流程](#驅動簽名流程)。

> 時間戳網址與 `hook.ini` 中的時間皆為 UTC，例如 `2015-01-01T00:00:00` 對應 UTC+8 時間 `2015-01-01 08:00:00`。

## 公共時間戳服務

可直接使用以下公共服務，根憑證已包含在憑證安裝工具中：

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

網址格式：`http://<伺服器位址>/<yyyy-MM-ddTHH:mm:ss>`，省略時間則使用伺服器目前時間。

## 功能簡介

購買程式碼簽名憑證成本較高，且微軟已於 2019 年 7 月暫停 EV 交叉簽名憑證 CA 的簽發；先前簽發的 EV 交叉簽名憑證仍可直接簽署驅動程式。

FakeSign 透過自建時間戳服務指定任意簽名時間，使時間戳落在憑證有效期間內，從而完成驅動程式簽名驗證。

- 支援 RFC 3161（`/tr`）與 Authenticode（`/t`）雙協定
- 支援 SHA-1、SHA-256、SHA-384、SHA-512、SM3 摘要與 RSA、ECC、SM2 金鑰
- 支援 Cloudflare Workers、Windows 本機服務與 Docker 部署

## 驅動簽名流程

1. 修改 `.inf` 中的 `DriverVer` 至憑證有效期間內，例如 `DriverVer = 01/01/2015,1.0.1.0`。
2. 依上述方式簽名 SYS 與 DLL 檔案，簽名時間不早於 `DriverVer`。
3. 將系統時間調整到不早於 `DriverVer` 的時間。
4. 使用 `inf2cat` 產生 CAT：

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. 簽名 CAT，簽名時間不早於 CAT 建立時間：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> 時間順序：`DriverVer 時間` ≤ `SYS/DLL 簽名時間` ≤ `CAT 建立時間` ≤ `CAT 簽名時間`。更多平台參數與停用驅動程式強制簽章的方法見[驅動簽名文件](../docs/zh-TW/guide/driver-signing.md)。

## 自建時間戳服務

一般情況下直接使用公共時間戳服務即可。需要自訂憑證或私有部署時，可選擇以下方式：

- **Cloudflare Workers（推薦）**：在 `TSWorker/wrangler.toml` 中設定 `TSA_CERT`、`TSA_KEYS`（建議使用 `wrangler secret`）、`TSA_TYPE` 與 `TSA_FAKE`，然後執行 `cd TSWorker && npm install && npm run deploy`。
- **Windows 本機服務**：將 `TSA.crt` 與 `TSA.key` 放到 `TimeStamping.exe` 同目錄，視需要修改 `config.json`，以系統管理員權限執行。
- **Docker**：將憑證放入 `DockerUI/app/`，執行 `docker build -t tsa-server ./DockerUI`，再執行 `docker run --rm -p 80:80 tsa-server`。

時間戳憑證可在[皮卡丘公共服務測試根憑證](https://testca.524228.xyz/)申請，或參考 [XCA 教學](https://code.52pika.cn/index.php/archives/330/)自行簽發。憑證需包含時間戳增強型金鑰用法，設定有效的撤銷清單或線上憑證狀態查詢位址，服務需同時支援 SHA-1 與 SHA-256。

詳細說明見[自建服務文件](../docs/zh-TW/guide/deploy-tsa.md)。

## 從原始碼編譯

- **TSWorker**：執行 `cd TSWorker && npm install && npm run deploy`
- **TimeTool**：需要 Visual Studio 2019 以上版本與 .NET Framework 4.8，執行 `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**：安裝 Detours 後使用 Visual Studio 開啟 `SignTool/HookSigntool.sln` 編譯，設定見 [SignTool/README.md](../SignTool/README.md)
- **文件站**：執行 `cd docs && npm install && npm run dev`

預先編譯下載：[憑證安裝工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [亞洲誠信簽名工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [時間戳服務](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [二合一整合包](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## 協助與支援

- [線上文件](https://fakesign.pages.dev) · [繁體中文文件](../docs/zh-TW/guide/introduction.md) · [作者文章](https://code.52pika.cn/index.php/archives/277/)
- 提交問題或建議：[Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## 開源授權

本專案基於 [MIT](../LICENSE) 授權條款開源。

## 參考與致謝

- [時間戳簽名函式庫以及本機示範伺服器](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny，吾愛破解
- [亞洲誠信數位簽名工具修改版](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny，吾愛破解
- [關於 Windows 驅動程式簽名驗證的大致總結](https://www.bilibili.com/read/cv17812616) — ANY_LNK，BiliBili
- [數位憑證偽造與利用](https://www.bilibili.com/read/cv9802857/) — MIAIONE，BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## 免責聲明

本專案僅供網路安全技術研究、學習與驅動程式開發除錯使用，嚴禁任何違法違規用途。完整條款見[免責聲明](../Argument/Disclaimer-English.MD)。
