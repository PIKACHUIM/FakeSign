# TSA サーバーのデプロイ

## 方法 1：Cloudflare Workers（推奨）

`TSWorker/wrangler.toml` を編集します：

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # 任意：RSA, EC-P256, EC-P384, EC-P521, SM2
```

デプロイ：
```bash
cd TSWorker && npm install && npm run deploy
```

## 方法 2：Windows ローカル

`config.json` を編集し、管理者として `TimeStamping.exe` を実行します。

## 方法 3：Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## TSA 証明書の取得

[ピカチュウ公共テスト CA](https://testca.524228.xyz/)にアクセスして、オンラインでタイムスタンプ証明書を取得します。
