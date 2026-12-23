# Build

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Local development
npm run deploy   # Deploy to Cloudflare
```

## TimeTool (Windows TSA Server)

Requires Visual Studio 2019+ with .NET Framework 4.8.

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool (HookSigntool)

Edit `SignTool/hook.ini` to set your timestamp server URL, then open `SignTool/HookSigntool.sln` in Visual Studio and build.
