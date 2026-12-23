# Compilação

## TSWorker (serviço de timestamp do Cloudflare Workers)

```bash
cd TSWorker
npm install
npm run dev      # Desenvolvimento local
npm run deploy   # Implantar no Cloudflare
```

Pilha tecnológica: TypeScript + Hono + Cloudflare Workers

## TimeTool (servidor de timestamp do Windows)

### Requisitos de ambiente

- Visual Studio 2019+
- .NET Framework 4.8

### Compilação

```bash
cd TimeTool
# Abra TimeStamping.sln no Visual Studio
# Ou pela linha de comando:
msbuild TimeStamping.sln /p:Configuration=Release
```

Diretório de saída: `TimeTool/TimeStamping/bin/Release/`

## SignTool (HookSigntool)

### Modificar a configuração

Edite `SignTool/hook.ini` para configurar o endereço do servidor de timestamp:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

### Compilação

Abra o projeto `SignTool/HookSigntool.sln` no Visual Studio, selecione a configuração Release (x64) e compile.
