# Démarrage rapide

## Prérequis

1. Windows (7/8/10/11)
2. Certificat de signature de code EV contresigné (cross-signed) (ce projet **ne fournit aucun certificat**)
3. [Outil d'installation du certificat](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## Étape 1 : installer le certificat de confiance

Téléchargez et exécutez l'[outil d'installation du certificat](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe), puis suivez les instructions affichées.

Installation silencieuse :
```cmd
PikachuTestCert.exe /VERYSILENT   # Totalement silencieux (droits administrateur requis)
PikachuTestCert.exe /SILENT       # Masque uniquement la boîte de confirmation
```

## Étape 2 : signer des fichiers

### Avec l'outil de signature TrustAsia (par défaut)

Téléchargez l'[outil de signature TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), puis configurez `hook.ini` :

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>Signature en ligne de commande (signtool)</summary>

Signez avec `signtool` (RFC 3161, recommandé) :

**Horodatage RFC 3161 (SHA-256) :**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Horodatage Authenticode (SHA-1) :**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## Format de l'URL d'horodatage

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- Si la partie heure est omise, l'heure réelle actuelle est utilisée
- Le format d'heure est UTC

## Remarques importantes

::: warning Ordre des heures de signature
Heure de version du pilote ≤ heure de signature sys/dll ≤ heure de création du CAT ≤ heure de signature du CAT
:::

::: tip Pas besoin d'auto-hébergement
En général, il suffit d'utiliser directement un service d'horodatage public ; aucun auto-hébergement n'est nécessaire.
:::
