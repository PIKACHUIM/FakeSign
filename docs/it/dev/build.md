# Compilazione

## TSWorker (servizio timestamp Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Sviluppo locale
npm run deploy   # Deployment su Cloudflare
```

Stack tecnologico: TypeScript + Hono + Cloudflare Workers

## TimeTool (server timestamp Windows)

### Requisiti di ambiente

- Visual Studio 2019+
- .NET Framework 4.8

### Compilazione

```bash
cd TimeTool
# Apri TimeStamping.sln con Visual Studio
# Oppure da riga di comando:
msbuild TimeStamping.sln /p:Configuration=Release
```

Directory di output: `TimeTool/TimeStamping/bin/Release/`

## SignTool (HookSigntool)

### Modifica della configurazione

Modifica `SignTool/hook.ini` per impostare l'indirizzo del server timestamp:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://your-server/path/
```

### Compilazione

Apri il progetto `SignTool/HookSigntool.sln` con Visual Studio, seleziona la configurazione Release e compila.
