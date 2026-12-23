# ビルド

## TSWorker（Cloudflare Workers）

```bash
cd TSWorker
npm install
npm run dev      # ローカル開発
npm run deploy   # Cloudflare へデプロイ
```

## TimeTool（Windows TSA サーバー）

Visual Studio 2019 以上と .NET Framework 4.8 が必要です。

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool（HookSigntool）

`SignTool/hook.ini` を編集してサーバー URL を設定し、Visual Studio でプロジェクト `SignTool/HookSigntool.sln` を開いてビルドします。
