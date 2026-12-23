# Сборка

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Локальная разработка
npm run deploy   # Развёртывание на Cloudflare
```

## TimeTool (сервер TSA для Windows)

Требуется Visual Studio 2019+ с .NET Framework 4.8.

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool (HookSigntool)

Отредактируйте `SignTool/hook.ini`, указав адрес вашего сервера, затем соберите проект в Visual Studio (`SignTool/HookSigntool.sln`).
