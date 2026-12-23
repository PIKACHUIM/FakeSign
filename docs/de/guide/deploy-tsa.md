# TSA-Server bereitstellen

## Option 1: Cloudflare Workers (empfohlen)

Bearbeiten Sie `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # Optional: RSA, EC-P256, EC-P384, EC-P521, SM2
```

Bereitstellen:
```bash
cd TSWorker && npm install && npm run deploy
```

## Option 2: Lokal unter Windows

Bearbeiten Sie `config.json` und führen Sie dann `TimeStamping.exe` als Administrator aus.

## Option 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## TSA-Zertifikat erhalten

Besuchen Sie die [Pikachu Public Test CA](https://testca.524228.xyz/), um online ein Zeitstempel-Zertifikat zu erhalten.
