# Compilation

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Développement local
npm run deploy   # Déployer sur Cloudflare
```

Technologies : TypeScript + Hono + Cloudflare Workers

## TimeTool (serveur d'horodatage Windows)

### Prérequis

- Visual Studio 2019+
- .NET Framework 4.8

### Compilation

```bash
cd TimeTool
# Ouvrez TimeStamping.sln avec Visual Studio
# Ou en ligne de commande :
msbuild TimeStamping.sln /p:Configuration=Release
```

Répertoire de sortie : `TimeTool/TimeStamping/bin/Release/`

## SignTool (HookSigntool)

### Configuration

Modifiez `SignTool/hook.ini` pour définir l'heure d'horodatage et l'adresse du serveur d'horodatage :

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

### Compilation

Après avoir installé Detours, ouvrez le projet `SignTool/HookSigntool.sln` dans Visual Studio, sélectionnez la configuration Release, puis compilez.
