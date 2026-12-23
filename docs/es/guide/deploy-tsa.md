# Alojar el servidor TSA

::: tip
En general basta con usar directamente los servidores públicos de marcas de tiempo. Solo es necesario montar uno propio cuando se requieren certificados personalizados o un despliegue privado.
:::

## Opción 1: Cloudflare Workers (recomendado)

Solución de despliegue sin servidor basada en TypeScript + Hono.

### Configuración

Edite `TSWorker/wrangler.toml`:

```toml
[vars]
TSA_FAKE = "true"
TSA_CERT = "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----"
TSA_KEYS = "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
# TSA_TYPE = "RSA"  # Opcional: RSA, EC-P256, EC-P384, EC-P521, SM2
```

### Despliegue

```bash
cd TSWorker
npm install
npm run deploy
```

## Opción 2: Servicio local de Windows

### Configuración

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

### Ejecución

```cmd
TimeStamping.exe
```

Ejecute `TimeStamping.exe` como administrador.

## Opción 3: Docker

```bash
docker build -t tsa-server ./DockerUI
docker run -p 80:80 tsa-server
```

## Obtener un certificado TSA

Visite la [CA pública de pruebas de Pikachu](https://testca.524228.xyz/) para solicitar en línea un certificado de marca de tiempo, o emítalo usted mismo con XCA.

Requisitos del certificado:
- Uso de la clave: Digital Signature
- Uso extendido de la clave: Sellado de tiempo (1.3.6.1.5.5.7.3.8)
- Configurar una dirección CRL o OCSP
