# HookSigntool

## Come funziona

HookSigntool intercetta l'URL della richiesta timestamp di Windows signtool e lo sostituisce con l'indirizzo del server timestamp auto-ospitato, consentendo così la firma con timestamp personalizzato.

## Configurazione

Modifica il file `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Compilazione

- Apri il progetto `SignTool/HookSigntool.sln` con Visual Studio
- Seleziona la configurazione x64 / Release
- L'output della compilazione viene generato in `bin/Release/`
