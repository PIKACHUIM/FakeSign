# Sviluppo TSA Worker

## Panoramica dell'architettura

TSWorker è un servizio di firma timestamp basato sul framework Hono, distribuito su Cloudflare Workers.

```
TSWorker/src/
├── index.ts              # Punto di ingresso delle route
├── types.ts              # Definizioni dei tipi
├── asn1/
│   ├── der.ts            # Codec ASN.1 DER
│   └── oids.ts           # Costanti OID
├── crypto/
│   └── keys.ts           # Importazione chiavi e firma
├── timestamp/
│   └── responder.ts      # Generazione della risposta timestamp
└── pages/
    └── index.ts          # HTML della pagina iniziale
```

## Variabili d'ambiente

| Variabile | Obbligatoria | Descrizione |
|-----------|--------------|-------------|
| `TSA_CERT` | ✅ | Certificato in formato PEM |
| `TSA_KEYS` | ✅ | Chiave privata in formato PEM |
| `TSA_TYPE` | ❌ | Tipo di chiave (predefinito: RSA) |
| `TSA_FAKE` | ❌ | Consente di falsificare l'orario (predefinito: false) |

## API

| Metodo | Percorso | Descrizione |
|--------|----------|-------------|
| GET | `/` | Pagina iniziale del servizio |
| GET | `/info` | Informazioni di configurazione |
| GET | `/health` | Controllo di stato |
| POST | `/` | Firma timestamp (orario reale) |
| POST | `/{datetime}` | Firma timestamp (orario personalizzato) |

## Sviluppo locale

```bash
cd TSWorker
npm install
npm run dev
```

Accedi a `http://localhost:8787`
