# Desenvolvimento do TSA Worker

## Visão geral da arquitetura

O TSWorker é um serviço de assinatura de timestamp baseado no framework Hono, implantado no Cloudflare Workers.

```
TSWorker/src/
├── index.ts              # Ponto de entrada das rotas
├── types.ts              # Definições de tipos
├── asn1/
│   ├── der.ts            # Codificação/decodificação ASN.1 DER
│   └── oids.ts           # Constantes OID
├── crypto/
│   └── keys.ts           # Importação de chaves e assinatura
├── timestamp/
│   └── responder.ts      # Geração da resposta de timestamp
└── pages/
    └── index.ts          # HTML da página inicial
```

## Variáveis de ambiente

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `TSA_CERT` | ✅ | Certificado no formato PEM |
| `TSA_KEYS` | ✅ | Chave privada no formato PEM |
| `TSA_TYPE` | ❌ | Tipo de chave (padrão: RSA) |
| `TSA_FAKE` | ❌ | Permitir falsificação de horário (padrão: false) |

## API

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/` | Página inicial do serviço |
| GET | `/info` | Informações de configuração |
| GET | `/health` | Verificação de integridade |
| POST | `/` | Assinatura de timestamp (horário real) |
| POST | `/{datetime}` | Assinatura de timestamp (horário personalizado) |

## Desenvolvimento local

```bash
cd TSWorker
npm install
npm run dev
```

Acesse `http://localhost:8787`
