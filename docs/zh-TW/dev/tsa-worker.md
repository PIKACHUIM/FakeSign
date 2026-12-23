# TSA Worker 開發

## 架構概述

TSWorker 是基於 Hono 框架的時間戳簽名服務，部署在 Cloudflare Workers 上。

```
TSWorker/src/
├── index.ts              # 路由入口
├── types.ts              # 型別定義
├── asn1/
│   ├── der.ts            # ASN.1 DER 編解碼
│   └── oids.ts           # OID 常數
├── crypto/
│   └── keys.ts           # 金鑰匯入與簽名
├── timestamp/
│   └── responder.ts      # 時間戳回應產生
└── pages/
    └── index.ts          # 首頁 HTML
```

## 環境變數

| 變數 | 必填 | 說明 |
|------|------|------|
| `TSA_CERT` | ✅ | PEM 格式憑證 |
| `TSA_KEYS` | ✅ | PEM 格式私鑰 |
| `TSA_TYPE` | ❌ | 金鑰類型 (預設 RSA) |
| `TSA_FAKE` | ❌ | 允許偽造時間 (預設 false) |

## API 介面

| 方法 | 路徑 | 說明 |
|------|------|------|
| GET | `/` | 服務首頁 |
| GET | `/info` | 設定資訊 |
| GET | `/health` | 健康檢查 |
| POST | `/` | 時間戳簽名（真實時間） |
| POST | `/{datetime}` | 時間戳簽名（自訂時間） |

## 本機開發

```bash
cd TSWorker
npm install
npm run dev
```

造訪 `http://localhost:8787`
