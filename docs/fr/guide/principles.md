# Principes

## Idée centrale

La logique centrale de la vérification des signatures de pilotes Windows est la suivante : **une signature est valide si son heure de signature se trouve dans la période de validité du certificat**.

En mettant en place un serveur d'horodatage auto-hébergé, nous pouvons renvoyer une réponse d'horodatage à une heure arbitraire, de sorte que la signature semble avoir été effectuée pendant la période de validité du certificat.

![Schéma de principe](https://github.com/PIKACHUIM/FakeSign/raw/main/Pictures/20230425160222.jpg)

## Protocoles d'horodatage

### RFC 3161

Protocole d'horodatage standard, appelé par signtool avec le paramètre `/tr` :

1. Le client envoie un `TimeStampRequest` (contenant le hachage du fichier)
2. Le serveur génère un `TSTInfo` (contenant l'heure, le numéro de série, la politique, etc.)
3. Encapsulation dans un CMS SignedData et signature
4. Retourne un `TimeStampResponse`

### Authenticode

Ancien protocole d'horodatage Microsoft, appelé par signtool avec le paramètre `/t` :

1. Le client envoie les données de signature encodées en Base64
2. Le serveur extrait le contenu de la signature
3. Génère un CMS SignedData contenant l'heure de signature
4. Retourne une réponse encodée en Base64

## Exigences pour un TSA auto-hébergé

1. **Certificat TSA** : doit inclure l'usage étendu de clé (EKU) d'horodatage
2. **CRL/OCSP** : le certificat doit disposer d'une adresse de vérification de révocation valide
3. **Algorithmes de signature** : prendre en charge au moins SHA-1 et SHA-256

## Pourquoi cela permet de contourner la vérification

Les certificats EV contresignés (cross-signed) délivrés par Microsoft avant juillet 2019 permettent de signer directement des pilotes. Tant que l'horodatage indique que la signature a été effectuée pendant la période de validité du certificat, Windows accepte cette signature.

::: danger Attention
Cette technique est réservée à la recherche en sécurité et au débogage de développement de pilotes ; elle ne doit être utilisée à aucune fin illégale.
:::
