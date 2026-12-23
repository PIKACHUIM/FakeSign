# HookSigntool

## Как это работает

HookSigntool перехватывает URL штампа времени в signtool и заменяет его на адрес собственного сервера TSA.

## Настройка

Отредактируйте `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Сборка

Откройте `SignTool/HookSigntool.sln` в Visual Studio, выберите конфигурацию x64/Release и соберите проект.
