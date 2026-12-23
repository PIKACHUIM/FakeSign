# 빌드

## TSWorker (Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # 로컬 개발
npm run deploy   # Cloudflare에 배포
```

## TimeTool (Windows TSA 서버)

Visual Studio 2019 이상과 .NET Framework 4.8이 필요합니다.

```bash
msbuild TimeTool/TimeStamping.sln /p:Configuration=Release
```

## SignTool (HookSigntool)

`SignTool/hook.ini`에서 서버 URL을 설정한 뒤, Visual Studio에서 `SignTool/HookSigntool.sln` 프로젝트를 열어 빌드합니다.
