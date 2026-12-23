# Hospedar serviço TSA

::: tip
Na maioria dos casos, basta usar diretamente o serviço de timestamp público. Só é necessário hospedar o seu próprio quando precisar de um certificado personalizado ou de uma implantação privada.
:::

## Opção 1: Cloudflare Workers (recomendado)

Solução de implantação serverless baseada em TypeScript + Hono.

### Configuração

Edite `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # Opcional: RSA, EC-P256, EC-P384, EC-P521, SM2
```

### Implantação

```bash
cd TSWorker
npm install
npm run deploy
```

## Opção 2: Serviço local do Windows

### Configuração

Edite `config.json`:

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

### Execução

```cmd
TimeStamping.exe
```

## Opção 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## Obter um certificado TSA

Acesse o [Pikachu Public Test CA](https://testca.524228.xyz/) para solicitar um certificado de timestamp online, ou use o XCA para emitir o seu próprio.

Requisitos do certificado:
- Uso de chave: Digital Signature
- Uso estendido de chave: Timestamp (1.3.6.1.5.5.7.3.8)
- Configurar endereços de CRL ou OCSP
