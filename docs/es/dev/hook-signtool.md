# HookSigntool

## Cómo funciona

HookSigntool intercepta (hook) la URL de la solicitud de marca de tiempo de signtool de Windows y la reemplaza por la dirección de un servidor de marcas de tiempo propio, logrando así una firma con marca de tiempo personalizada.

## Configuración

Edite `SignTool/hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## Compilación

Abra el proyecto en Visual Studio, seleccione la configuración x64/Release y compile. La salida se genera en `bin/Release/`.
