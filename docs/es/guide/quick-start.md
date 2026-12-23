# Inicio rápido

## Requisitos previos

1. Windows (7/8/10/11)
2. Certificado EV de firma de código con firma cruzada (este proyecto **no proporciona ningún certificado**)
3. [Herramienta de instalación de certificados de confianza](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## Paso 1: Instalar el certificado de confianza

Descargue y ejecute la [herramienta de instalación de certificados de confianza](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe).

Instalación silenciosa:
```cmd
PikachuTestCert.exe /VERYSILENT   # Completamente silenciosa (requiere administrador)
PikachuTestCert.exe /SILENT       # Solo oculta la confirmación
```

## Paso 2: Firmar archivos

### Con la herramienta de firma TrustAsia (predeterminada)

Descargue la [herramienta de firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) y configure `hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>Firma por línea de comandos (signtool)</summary>

Firme con `signtool` (RFC 3161, recomendado):

**RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## Formato de la URL de marca de tiempo

```
http://<servidor>/<yyyy-MM-ddTHH:mm:ss>
```

- Si se omite la parte de fecha y hora, se usa la hora real actual
- El formato de hora es UTC

## Notas importantes

::: warning Orden de la hora de firma
Hora de versión del controlador ≤ hora de firma de sys/dll ≤ hora de creación del CAT ≤ hora de firma del CAT
:::

::: tip No es necesario montar un servicio propio
En general basta con usar directamente los servidores públicos de marcas de tiempo; no hace falta montar uno propio.
:::
