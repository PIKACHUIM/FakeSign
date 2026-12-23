# TSA Worker 開発

## アーキテクチャ

```
TSWorker/src/
├── index.ts              # Hono ルート
├── types.ts              # 型定義
├── asn1/                 # ASN.1 DER コーデック
├── crypto/               # 鍵のインポートと署名
├── timestamp/            # レスポンス生成
└── pages/                # インデックスページ HTML
```

## 環境変数

| 変数 | 必須 | 説明 |
|------|----------|-------------|
| `TSA_CERT` | はい | PEM 形式の証明書 |
| `TSA_KEYS` | はい | PEM 形式の秘密鍵 |
| `TSA_TYPE` | いいえ | 鍵の種類（デフォルト：RSA） |
| `TSA_FAKE` | いいえ | 偽の時刻を許可（デフォルト：false） |

## API

| メソッド | パス | 説明 |
|--------|------|-------------|
| GET | `/` | サービスページ |
| GET | `/info` | 設定 JSON |
| POST | `/` | タイムスタンプ（実時刻） |
| POST | `/{datetime}` | タイムスタンプ（カスタム時刻） |

## ローカル開発

```bash
cd TSWorker && npm install && npm run dev
```
