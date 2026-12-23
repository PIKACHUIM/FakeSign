# HookSigntool

## Funktionsweise

HookSigntool hookt die Zeitstempel-URL von signtool und ersetzt sie durch die Adresse eines benutzerdefinierten TSA-Servers.

## Konfiguration

Bearbeiten Sie `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Build

Öffnen Sie das Projekt `SignTool/HookSigntool.sln` in Visual Studio, wählen Sie x64/Release und kompilieren Sie.
