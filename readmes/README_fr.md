<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Boîte à outils de falsification de signature de pilotes Windows basée sur un service d'horodatage (TSA) auto-hébergé</em></p>
  <p>Associez-la à un certificat EV contresigné (cross-signed) pour obtenir la certification de signature du pilote en choisissant librement l'heure de signature</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/licence-MIT-blue.svg" alt="Licence" /></a>
<img src="https://img.shields.io/badge/plateforme-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Plateformes" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%C3%89toiles&color=%23ED8936&logo=github" alt="Étoiles" /></a>

📖 [Documentation en ligne](https://fakesign.pages.dev) · 🔑 [Demander un certificat d'horodatage](https://testca.524228.xyz/) · ⚠️ [Avertissement](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | Français

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Ce projet est destiné uniquement à la recherche en sécurité réseau, à l'apprentissage et au développement/débogage de pilotes. Toute utilisation illégale ou non conforme est strictement interdite.

## Démarrage rapide

1. Exécutez l'[outil d'installation du certificat](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) pour approuver les certificats racine ; avec les droits administrateur, vous pouvez ajouter `/VERYSILENT` pour une installation silencieuse.
2. Préparez un certificat de signature de code EV contresigné (cross-signed) (ce projet ne fournit aucun certificat).

Choisissez l'une des méthodes de signature ci-dessous :

### Avec l'outil de signature TrustAsia (par défaut)

Décompressez l'[outil de signature TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), modifiez `TimeStamp` et `ServerURL` dans `hook.ini`, choisissez « Horodatage défini » dans `DSignTool.exe`, puis signez en mode pilote.

<details>
<summary>Signature en ligne de commande (signtool)</summary>

Signez avec `signtool` (RFC 3161, recommandé) :

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

Pour les systèmes plus anciens, vous pouvez utiliser un horodatage Authenticode avec SHA-1 :

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Les fichiers de pilote nécessitent en outre la génération et la signature d'un fichier CAT ; voir [Processus de signature des pilotes](#processus-de-signature-des-pilotes).

> Les adresses d'horodatage et les heures dans `hook.ini` sont exprimées en UTC ; par exemple, `2015-01-01T00:00:00` correspond à `2015-01-01 08:00:00` heure de Beijing.

## Services d'horodatage publics

Les services publics suivants sont directement utilisables ; leurs certificats racine sont inclus dans l'outil d'installation du certificat :

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

Format d'adresse : `http://<adresse-serveur>/<yyyy-MM-ddTHH:mm:ss>` ; si l'heure est omise, l'heure actuelle du serveur est utilisée.

## Présentation des fonctionnalités

L'achat d'un certificat de signature de code est coûteux, et Microsoft a suspendu en juillet 2019 la délivrance de certificats EV contresignés (cross-signed) par les CA ; les certificats EV contresignés délivrés auparavant peuvent encore signer directement des pilotes.

FakeSign utilise un service d'horodatage auto-hébergé pour spécifier une heure de signature arbitraire afin que l'horodatage se situe dans la période de validité du certificat, ce qui permet d'obtenir la certification de signature du pilote.

- Prend en charge les deux protocoles RFC 3161 (`/tr`) et Authenticode (`/t`)
- Prend en charge les condensés SHA-1, SHA-256, SHA-384, SHA-512, SM3 et les clés RSA, ECC, SM2
- Prend en charge le déploiement sur Cloudflare Workers, en service local Windows et avec Docker

## Processus de signature des pilotes

1. Modifiez `DriverVer` dans le `.inf` pour qu'il se situe dans la période de validité du certificat, par exemple `DriverVer = 01/01/2015,1.0.1.0`.
2. Signez les fichiers SYS et DLL comme indiqué ci-dessus ; l'heure de signature ne doit pas être antérieure à `DriverVer`.
3. Réglez l'heure du système à une date non antérieure à `DriverVer`.
4. Générez le fichier CAT avec `inf2cat` :

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Signez le fichier CAT ; l'heure de signature ne doit pas être antérieure à l'heure de création du CAT :

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Ordre chronologique : `heure de DriverVer` ≤ `heure de signature SYS/DLL` ≤ `heure de création du CAT` ≤ `heure de signature du CAT`. Pour davantage de paramètres de plateforme et les méthodes de désactivation de l'imposition de la signature des pilotes, voir la [documentation sur la signature des pilotes](../docs/fr/guide/driver-signing.md).

## Auto-héberger le service d'horodatage

En général, il suffit d'utiliser directement les services d'horodatage publics. Si vous avez besoin d'un certificat personnalisé ou d'un déploiement privé, vous pouvez choisir l'une des options suivantes :

- **Cloudflare Workers (recommandé)** : configurez `TSA_CERT`, `TSA_KEYS` (il est recommandé d'utiliser `wrangler secret`), `TSA_TYPE` et `TSA_FAKE` dans `TSWorker/wrangler.toml`, puis exécutez `cd TSWorker && npm install && npm run deploy`.
- **Service local Windows** : placez `TSA.crt` et `TSA.key` dans le même répertoire que `TimeStamping.exe`, modifiez `config.json` si nécessaire, puis exécutez en tant qu'administrateur.
- **Docker** : placez les certificats dans `DockerUI/app/`, exécutez `docker build -t tsa-server ./DockerUI`, puis `docker run --rm -p 80:80 tsa-server`.

Le certificat d'horodatage peut être demandé auprès de la [CA de test publique Pikachu](https://testca.524228.xyz/), ou délivré vous-même en suivant le [tutoriel XCA](https://code.52pika.cn/index.php/archives/330/). Le certificat doit inclure l'usage étendu de clé d'horodatage, configurer une adresse de liste de révocation ou de vérification de statut de certificat en ligne valide ; le service doit prendre en charge à la fois SHA-1 et SHA-256.

Pour plus de détails, voir la [documentation sur l'auto-hébergement](../docs/fr/guide/deploy-tsa.md).

## Compiler depuis les sources

- **TSWorker** : exécutez `cd TSWorker && npm install && npm run deploy`
- **TimeTool** : nécessite Visual Studio 2019 ou version ultérieure et .NET Framework 4.8 ; exécutez `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool** : après avoir installé Detours, ouvrez `SignTool/HookSigntool.sln` dans Visual Studio pour compiler ; la configuration est décrite dans [SignTool/README.md](../SignTool/README.md)
- **Site de documentation** : exécutez `cd docs && npm install && npm run dev`

Téléchargements précompilés : [outil d'installation du certificat](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [outil de signature TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [service d'horodatage](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [paquet tout-en-un](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Aide et support

- [Documentation en ligne](https://fakesign.pages.dev) · [Documentation française](../docs/fr/guide/introduction.md) · [Article de l'auteur](https://code.52pika.cn/index.php/archives/277/)
- Signaler un problème ou une suggestion : [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Licence open source

Ce projet est publié sous licence [MIT](../LICENSE).

## Références et remerciements

- [Bibliothèque de signature d'horodatage et serveur de démonstration local](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 吾爱破解
- [Version modifiée de l'outil de signature numérique 亚洲诚信](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 吾爱破解
- [Résumé de la certification de signature des pilotes Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Falsification et exploitation de certificats numériques](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Avertissement

Ce projet est destiné uniquement à la recherche en sécurité réseau, à l'apprentissage et au développement/débogage de pilotes. Toute utilisation illégale ou non conforme est strictement interdite. Pour les conditions complètes, voir l'[avertissement](../Argument/Disclaimer-English.MD).
