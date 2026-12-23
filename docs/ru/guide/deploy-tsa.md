# Развёртывание сервера TSA

## Вариант 1: Cloudflare Workers (рекомендуется)

Отредактируйте `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # необязательно: RSA, EC-P256, EC-P384, EC-P521, SM2
```

Развёртывание:
```bash
cd TSWorker && npm install && npm run deploy
```

## Вариант 2: локальный сервис Windows

Отредактируйте `config.json`, затем запустите `TimeStamping.exe` от имени администратора.

## Вариант 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## Получение сертификата TSA

Посетите [Публичный тестовый CA Пикачу](https://testca.524228.xyz/), чтобы онлайн получить сертификат для штампов времени.
