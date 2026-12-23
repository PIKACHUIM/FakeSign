# Self-hosting del servizio

::: tip
In genere è sufficiente utilizzare direttamente i server timestamp pubblici. Il self-hosting è necessario solo quando servono certificati personalizzati o un deployment privato.
:::

## Opzione 1: Cloudflare Workers (consigliato)

Soluzione di deployment serverless basata su TypeScript + Hono.

### Configurazione

Modifica `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # Opzionale: RSA, EC-P256, EC-P384, EC-P521, SM2
```

### Deployment

```bash
cd TSWorker
npm install
npm run deploy
```

## Opzione 2: servizio locale Windows

### Configurazione

Modifica `config.json`:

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

### Esecuzione

```cmd
TimeStamping.exe
```

## Opzione 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## Ottenere un certificato TSA

Visita la [CA di test pubblica Pikachu](https://testca.524228.xyz/) per richiedere online un certificato timestamp, oppure emettilo autonomamente con XCA.

Requisiti del certificato:
- Utilizzo della chiave: Digital Signature
- Utilizzo esteso della chiave: Timestamping (1.3.6.1.5.5.7.3.8)
- Configurare indirizzi CRL o OCSP
