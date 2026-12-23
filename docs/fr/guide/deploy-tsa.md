# Héberger un service TSA

::: tip
En général, il suffit d'utiliser directement un service d'horodatage public. L'auto-hébergement n'est nécessaire que pour un certificat personnalisé ou un déploiement privé.
:::

## Option 1 : Cloudflare Workers (recommandé)

Solution de déploiement sans serveur basée sur TypeScript + Hono.

### Configuration

Modifiez `TSWorker/wrangler.toml` :

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # Facultatif : RSA, EC-P256, EC-P384, EC-P521, SM2
```

### Déploiement

```bash
cd TSWorker
npm install
npm run deploy
```

## Option 2 : service local Windows

### Configuration

Modifiez `config.json` :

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

### Exécution

```cmd
TimeStamping.exe
```

## Option 3 : Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## Obtenir un certificat TSA

Rendez-vous sur la [CA racine de test publique Pikachu](https://testca.524228.xyz/) pour demander en ligne un certificat d'horodatage, ou utilisez XCA pour l'émettre vous-même.

Exigences du certificat :
- Usage de la clé : Digital Signature
- Usage étendu de la clé : horodatage (1.3.6.1.5.5.7.3.8)
- Configurer une adresse CRL ou OCSP
