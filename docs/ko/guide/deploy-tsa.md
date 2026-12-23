# TSA 서버 배포

## 방법 1: Cloudflare Workers(권장)

`TSWorker/wrangler.toml`을 편집합니다:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
```

배포:
```bash
cd TSWorker && npm install && npm run deploy
```

## 방법 2: Windows 로컬

`config.json`을 편집한 뒤 `TimeStamping.exe`를 관리자 권한으로 실행합니다.

## 방법 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## TSA 인증서 발급

[피카츄 공용 테스트 CA](https://testca.524228.xyz/)를 방문하여 온라인으로 타임스탬프 인증서를 발급받으세요.
