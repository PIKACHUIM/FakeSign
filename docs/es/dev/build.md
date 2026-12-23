# Compilación

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Desarrollo local
npm run deploy   # Desplegar en Cloudflare
```

Tecnologías: TypeScript + Hono + Cloudflare Workers

## TimeTool (servidor TSA de Windows)

Requiere Visual Studio 2019+ y .NET Framework 4.8.

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool (HookSigntool)

Edite `SignTool/hook.ini` para configurar la dirección del servidor de marcas de tiempo y abra `SignTool/HookSigntool.sln` en Visual Studio para compilar.

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```
