# Développement TSA Worker

## Aperçu de l'architecture

TSWorker est un service de signature d'horodatage basé sur le framework Hono, déployé sur Cloudflare Workers.

```
TSWorker/src/
├── index.ts              # Point d'entrée des routes (Hono)
├── types.ts              # Définitions de types
├── asn1/
│   ├── der.ts            # Encodage/décodage ASN.1 DER
│   └── oids.ts           # Constantes OID
├── crypto/
│   └── keys.ts           # Import des clés et signature
├── timestamp/
│   └── responder.ts      # Génération des réponses d'horodatage
└── pages/
    └── index.ts          # HTML de la page d'accueil
```

## Variables d'environnement

| Variable | Obligatoire | Description |
|----------|-------------|-------------|
| `TSA_CERT` | Oui | Certificat au format PEM |
| `TSA_KEYS` | Oui | Clé privée au format PEM |
| `TSA_TYPE` | Non | Type de clé (par défaut : RSA) |
| `TSA_FAKE` | Non | Autoriser une heure falsifiée (par défaut : false) |

## API

| Méthode | Chemin | Description |
|---------|--------|-------------|
| GET | `/` | Page d'accueil du service |
| GET | `/info` | Informations de configuration (JSON) |
| GET | `/health` | Vérification de l'état du service |
| POST | `/` | Signature d'horodatage (heure réelle) |
| POST | `/{datetime}` | Signature d'horodatage (heure personnalisée) |

## Développement local

```bash
cd TSWorker
npm install
npm run dev
```

Accédez à `http://localhost:8787`.
