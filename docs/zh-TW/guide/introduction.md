# 專案介紹

## 背景

購買程式碼簽名憑證非常昂貴，EV 程式碼簽名憑證一年需要數千元。對於個人開發者或驅動程式除錯需求，這極不划算。

微軟於 2019 年 7 月暫停了 EV 交叉驅動程式簽名憑證的 CA 簽發。在此之前簽發的憑證仍可用於驅動程式簽名驗證。利用自建時間戳伺服器，搭配這些憑證，可以透過偽造簽名時間來實現驅動程式簽名。

## 工作原理

1. 準備帶交叉簽名的 EV 程式碼簽名憑證（本專案不提供任何憑證）
2. 架設自建時間戳伺服器（TSA）
3. 簽名時指定自訂時間戳 URL，將時間設定在憑證有效期間內
4. Windows 驗證簽名時檢查時間戳，確認簽名在憑證有效期間內完成

## 專案組成

| 模組 | 說明 | 技術堆疊 |
|------|------|--------|
| **TSWorker** | Cloudflare Workers 時間戳服務 | TypeScript / Hono |
| **TimeTool** | Windows 本機時間戳伺服器 | C# / .NET / BouncyCastle |
| **SignTool** | Hook 簽名工具 | C++ |
| **DockerUI** | Docker 容器部署 | Mono / Ubuntu |

## 支援的協定與演算法

**時間戳協定：**
- RFC 3161 (signtool `/tr`)
- Microsoft Authenticode (signtool `/t`)

**摘要演算法：** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**簽名演算法：** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## 可用公共服務

| 時間戳位址 | 狀態 |
|---|---|
| `http://timers.dns.navy/` | ✅ 可用 |
| `http://timers.524228.xyz/` | ✅ 可用 |
| `http://timers.us.kg/` | ✅ 可用 |
