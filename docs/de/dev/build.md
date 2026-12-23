# Build

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Lokale Entwicklung
npm run deploy   # Auf Cloudflare bereitstellen
```

## TimeTool (Windows-TSA-Server)

Erfordert Visual Studio 2019+ mit .NET Framework 4.8.

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool (HookSigntool)

Bearbeiten Sie `SignTool/hook.ini`, um Ihre Server-URL festzulegen, und erstellen Sie das Projekt dann mit Visual Studio.
