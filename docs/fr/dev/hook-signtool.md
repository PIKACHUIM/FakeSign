# HookSigntool

## Principe

HookSigntool intercepte (hook) l'URL de la requête d'horodatage de signtool sous Windows et la remplace par l'adresse d'un serveur d'horodatage auto-hébergé, permettant ainsi une signature avec un horodatage personnalisé.

## Configuration

Modifiez `SignTool/hook.ini` :

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Compilation

- Ouvrez le projet `SignTool/HookSigntool.sln` dans Visual Studio
- Sélectionnez la configuration x64 / Release
- La compilation génère la sortie dans `bin/Release/`
