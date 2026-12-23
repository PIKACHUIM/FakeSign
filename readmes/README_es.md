<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Kit de herramientas de falsificación de firma de controladores de Windows basado en un servicio de marcas de tiempo (TSA) propio</em></p>
  <p>Con un certificado EV de firma cruzada, complete la autenticación de firma de controladores eligiendo una fecha de firma personalizada</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-blue.svg" alt="Licencia de código abierto" /></a>
<img src="https://img.shields.io/badge/plataforma-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Plataformas compatibles" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=Estrellas&color=%23ED8936&logo=github" alt="Estrellas" /></a>

📖 [Documentación en línea](https://fakesign.pages.dev) · 🔑 [Solicitar certificado de marca de tiempo](https://testca.524228.xyz/) · ⚠️ [Descargo de responsabilidad](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | Español | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Este proyecto está destinado únicamente a la investigación en seguridad informática, el aprendizaje y la depuración en el desarrollo de controladores. Queda estrictamente prohibido su uso para cualquier fin ilegal o irregular.

## Inicio rápido

1. Ejecute la [herramienta de instalación de certificados](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) para confiar en el certificado raíz; con permisos de administrador puede añadir `/VERYSILENT` para una instalación silenciosa.
2. Prepare un certificado EV de firma de código con firma cruzada (este proyecto no proporciona ningún certificado).

Elija uno de los métodos de firma siguientes:

### Con la herramienta de firma TrustAsia (predeterminada)

Descomprima la [herramienta de firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), modifique `TimeStamp` y `ServerURL` en `hook.ini`, seleccione «Marca de tiempo definida» en `DSignTool.exe` y firme en modo controlador.

<details>
<summary>Firma por línea de comandos (signtool)</summary>

Firme con `signtool` (RFC 3161, recomendado):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

En sistemas antiguos puede usar en su lugar una marca de tiempo Authenticode con SHA-1:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Los archivos de controlador también requieren generar y firmar un CAT; consulte [Flujo de firma de controladores](#flujo-de-firma-de-controladores).

> Las direcciones de marca de tiempo y las horas de `hook.ini` están en UTC; por ejemplo, `2015-01-01T00:00:00` corresponde a `2015-01-01 08:00:00` hora de Pekín.

## Servidores públicos de marcas de tiempo

Puede usar directamente los siguientes servidores públicos; sus certificados raíz ya están incluidos en la herramienta de instalación de certificados:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

Formato de dirección: `http://<dirección-del-servidor>/<yyyy-MM-ddTHH:mm:ss>`; si se omite la hora, se usa la hora actual del servidor.

## Resumen de funciones

Adquirir un certificado de firma de código tiene un coste elevado, y Microsoft suspendió en julio de 2019 la emisión de CA de certificados EV de firma cruzada; los certificados EV de firma cruzada emitidos con anterioridad aún pueden firmar controladores directamente.

FakeSign utiliza un servicio de marcas de tiempo propio para especificar cualquier hora de firma, haciendo que la marca de tiempo quede dentro del periodo de validez del certificado y completando así la autenticación de firma del controlador.

- Compatible con los dos protocolos RFC 3161 (`/tr`) y Authenticode (`/t`)
- Compatible con resúmenes SHA-1, SHA-256, SHA-384, SHA-512, SM3 y claves RSA, ECC y SM2
- Compatible con Cloudflare Workers, servicio local de Windows y despliegue con Docker

## Flujo de firma de controladores

1. Modifique `DriverVer` en el archivo `.inf` para que quede dentro del periodo de validez del certificado, por ejemplo `DriverVer = 01/01/2015,1.0.1.0`.
2. Firme los archivos SYS y DLL como se indica arriba, con una hora de firma no anterior a `DriverVer`.
3. Ajuste la hora del sistema a una fecha no anterior a `DriverVer`.
4. Genere el CAT con `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Firme el CAT con una hora de firma no anterior a la hora de creación del CAT:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Orden temporal: `hora de DriverVer` ≤ `hora de firma de SYS/DLL` ≤ `hora de creación del CAT` ≤ `hora de firma del CAT`. Para más parámetros de plataforma y métodos para deshabilitar la comprobación obligatoria de firma de controladores, consulte la [documentación de firma de controladores](../docs/es/guide/driver-signing.md).

## Servicio de marcas de tiempo propio

En general basta con usar directamente los servidores públicos de marcas de tiempo. Si necesita certificados personalizados o un despliegue privado, puede optar por lo siguiente:

- **Cloudflare Workers (recomendado)**: configure `TSA_CERT`, `TSA_KEYS` (se recomienda usar `wrangler secret`), `TSA_TYPE` y `TSA_FAKE` en `TSWorker/wrangler.toml`, y después ejecute `cd TSWorker && npm install && npm run deploy`.
- **Servicio local de Windows**: coloque `TSA.crt` y `TSA.key` en el mismo directorio que `TimeStamping.exe`, modifique `config.json` según sea necesario y ejecútelo con permisos de administrador.
- **Docker**: coloque los certificados en `DockerUI/app/`, ejecute `docker build -t tsa-server ./DockerUI` y luego `docker run --rm -p 80:80 tsa-server`.

El certificado de marca de tiempo puede solicitarse en [CA pública de pruebas de Pikachu](https://testca.524228.xyz/) o emitirlo usted mismo siguiendo el [tutorial de XCA](https://code.52pika.cn/index.php/archives/330/). El certificado debe incluir el uso extendido de clave de sellado de tiempo, configurar una lista de revocación o una dirección válida de consulta de estado de certificados en línea, y el servicio debe admitir tanto SHA-1 como SHA-256.

Para más detalles, consulte la [documentación del servicio propio](../docs/es/guide/deploy-tsa.md).

## Compilación desde el código fuente

- **TSWorker**: ejecute `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: requiere Visual Studio 2019 o superior y .NET Framework 4.8; ejecute `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: tras instalar Detours, abra `SignTool/HookSigntool.sln` en Visual Studio y compile; consulte la configuración en [SignTool/README.md](../SignTool/README.md)
- **Sitio de documentación**: ejecute `cd docs && npm install && npm run dev`

Descargas precompiladas: [herramienta de instalación de certificados](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [herramienta de firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [servidor de marcas de tiempo](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [paquete todo en uno](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Ayuda y soporte

- [Documentación en línea](https://fakesign.pages.dev) · [Documentación en español](../docs/es/guide/introduction.md) · [Artículo del autor](https://code.52pika.cn/index.php/archives/277/)
- Envíe problemas o sugerencias: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Licencia de código abierto

Este proyecto se publica bajo la licencia [MIT](../LICENSE).

## Referencias y agradecimientos

- [Biblioteca de firma de marcas de tiempo y servidor de demostración local](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Versión modificada de la herramienta de firma digital TrustAsia](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Resumen general sobre la autenticación de firma de controladores de Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Falsificación y aprovechamiento de certificados digitales](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Descargo de responsabilidad

Este proyecto está destinado únicamente a la investigación en seguridad informática, el aprendizaje y la depuración en el desarrollo de controladores, y queda estrictamente prohibido su uso para cualquier fin ilegal o irregular. Consulte los términos completos en el [Descargo de responsabilidad](../Argument/Disclaimer-English.MD).
