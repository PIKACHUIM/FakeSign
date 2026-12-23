# Desarrollo de TSA Worker

## Arquitectura

TSWorker es un servicio de firma de marcas de tiempo basado en el marco Hono, desplegado en Cloudflare Workers.

```
TSWorker/src/
├── index.ts              # Rutas de Hono
├── types.ts              # Definiciones de tipos
├── asn1/                 # Códec ASN.1 DER
├── crypto/               # Importación de claves y firma
├── timestamp/            # Generación de respuestas
└── pages/                # HTML de la página de inicio
```

## Variables de entorno

| Variable | Obligatoria | Descripción |
|----------|-------------|-------------|
| `TSA_CERT` | Sí | Certificado en formato PEM |
| `TSA_KEYS` | Sí | Clave privada en formato PEM |
| `TSA_TYPE` | No | Tipo de clave (por defecto: RSA) |
| `TSA_FAKE` | No | Permitir hora falsificada (por defecto: false) |

## API

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/` | Página del servicio |
| GET | `/info` | JSON de configuración |
| GET | `/health` | Comprobación de estado |
| POST | `/` | Marca de tiempo (hora real) |
| POST | `/{datetime}` | Marca de tiempo (hora personalizada) |

## Desarrollo local

```bash
cd TSWorker && npm install && npm run dev
```

Visite `http://localhost:8787`
