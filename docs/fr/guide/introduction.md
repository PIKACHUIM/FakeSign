# Introduction

## Contexte

Les certificats de signature de code sont coûteux — un certificat EV coûte plusieurs milliers par an. Pour un développeur individuel ou pour le débogage de pilotes, ce n'est guère intéressant.

Microsoft a suspendu en juillet 2019 la délivrance de certificats EV contresignés (cross-signed) par les CA. Les certificats délivrés avant cette date peuvent encore être utilisés pour la signature de pilotes. En combinant ces certificats avec un service d'horodatage auto-hébergé, on peut falsifier l'heure de signature afin d'obtenir la certification de signature du pilote.

## Principe de fonctionnement

1. Préparer un certificat de signature de code EV contresigné (cross-signed) (ce projet ne fournit aucun certificat)
2. Mettre en place un service d'horodatage auto-hébergé (TSA)
3. Signer les pilotes avec une URL d'horodatage personnalisée, en fixant l'heure dans la période de validité du certificat
4. Windows vérifie l'horodatage et confirme que la signature a été effectuée pendant la période de validité du certificat

## Composants du projet

| Module | Description | Technologies |
|--------|-------------|--------------|
| **TSWorker** | Service TSA sur Cloudflare Workers | TypeScript / Hono |
| **TimeTool** | Serveur d'horodatage local Windows | C# / .NET / BouncyCastle |
| **SignTool** | Outil de signature avec Hook | C++ |
| **DockerUI** | Déploiement Docker | Mono / Ubuntu |

## Protocoles et algorithmes pris en charge

**Protocoles d'horodatage :** RFC 3161 (signtool `/tr`), Microsoft Authenticode (signtool `/t`)

**Algorithmes de hachage :** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**Algorithmes de signature :** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## Serveurs TSA publics

| URL | État |
|-----|------|
| `http://timers.dns.navy/` | ✅ Disponible |
| `http://timers.524228.xyz/` | ✅ Disponible |
| `http://timers.us.kg/` | ✅ Disponible |
