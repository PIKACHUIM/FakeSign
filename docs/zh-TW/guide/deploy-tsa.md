# 自建服務

::: tip
一般情況下直接使用公共時間戳服務即可。只有在需要自訂憑證或私有部署時才需要自建。
:::

## 方式一：Cloudflare Workers（推薦）

基於 TypeScript + Hono 的 Serverless 部署方案。

### 設定

編輯 `TSWorker/wrangler.toml`：

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # 可選: RSA, EC-P256, EC-P384, EC-P521, SM2
```

### 部署

```bash
cd TSWorker
npm install
npm run deploy
```

## 方式二：Windows 本機服務

### 設定

編輯 `config.json`：

```json
{
  "listen_path": "/",
  "listen_addr": "localhost",
  "listen_port": "1003",
  "server_cert": "TSA.crt",
  "server_keys": "TSA.key",
  "server_fake": "true"
}
```

### 執行

```cmd
TimeStamping.exe
```

## 方式三：Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## 取得 TSA 憑證

前往 [皮卡丘公共服務測試根憑證](https://testca.524228.xyz/) 線上申請時間戳憑證，或使用 XCA 自行簽發。

憑證要求：
- 金鑰用途：Digital Signature
- 增強型金鑰用法：時間戳 (1.3.6.1.5.5.7.3.8)
- 設定 CRL 或 OCSP 位址
