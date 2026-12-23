# HookSigntool

## Como funciona

O HookSigntool faz hook da URL da solicitação de timestamp do signtool do Windows, substituindo-a pelo endereço de um servidor de timestamp próprio, possibilitando assim a assinatura com timestamp personalizado.

## Configuração

Edite `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Compilação

- Abra o projeto `SignTool/HookSigntool.sln` no Visual Studio
- Selecione a configuração x64 / Release
- Compile o projeto (o resultado é `HookSigntool.dll`)
