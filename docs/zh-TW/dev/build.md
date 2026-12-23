# 編譯構建

## TSWorker（Cloudflare Workers 時間戳服務）

```bash
cd TSWorker
npm install
npm run dev      # 本機開發
npm run deploy   # 部署到 Cloudflare
```

技術堆疊：TypeScript + Hono + Cloudflare Workers

## TimeTool（Windows 時間戳伺服器）

### 環境需求

- Visual Studio 2019+
- .NET Framework 4.8

### 編譯

```bash
cd TimeTool
# 使用 Visual Studio 開啟 TimeStamping.sln
# 或命令列：
msbuild TimeStamping.sln /p:Configuration=Release
```

輸出目錄：`TimeTool/TimeStamping/bin/Release/`

## SignTool（HookSigntool）

### 修改設定

編輯 `SignTool/hook.ini`，修改時間戳伺服器位址：

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://your-server/path/
```

### 編譯

使用 Visual Studio 開啟 `SignTool/HookSigntool.sln`，選擇 Release 組態編譯。
