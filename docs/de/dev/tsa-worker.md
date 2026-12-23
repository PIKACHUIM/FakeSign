# TSA-Worker-Entwicklung

## Architektur

```
TSWorker/src/
├── index.ts              # Hono-Routen
├── types.ts              # Typdefinitionen
├── asn1/                 # ASN.1-DER-Codec
├── crypto/               # Schlüsselimport & Signieren
├── timestamp/            # Antwortgenerierung
└── pages/                # HTML der Startseite
```

## Umgebungsvariablen

| Variable | Erforderlich | Beschreibung |
|----------|----------|-------------|
| `TSA_CERT` | Ja | PEM-Zertifikat |
| `TSA_KEYS` | Ja | PEM-Privatschlüssel |
| `TSA_TYPE` | Nein | Schlüsseltyp (Standard: RSA) |
| `TSA_FAKE` | Nein | Falsche Zeit erlauben (Standard: false) |

## API

| Methode | Pfad | Beschreibung |
|--------|------|-------------|
| GET | `/` | Dienstseite |
| GET | `/info` | Konfiguration als JSON |
| POST | `/` | Zeitstempel (Echtzeit) |
| POST | `/{datetime}` | Zeitstempel (benutzerdefinierte Zeit) |

## Lokale Entwicklung

```bash
cd TSWorker && npm install && npm run dev
```
