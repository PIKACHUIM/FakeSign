<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Windows driver signature forging toolkit based on a self-hosted timestamp authority (TSA)</em></p>
  <p>Authenticate drivers with an EV cross-signed certificate by choosing any signing time inside its validity period</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License" /></a>
<img src="https://img.shields.io/badge/platform-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Platform" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?color=%23ED8936&logo=github" alt="Stars" /></a>

📖 [Documentation](https://fakesign.pages.dev) · 🔑 [Request TSA Certificate](https://testca.524228.xyz/) · ⚠️ [Disclaimer](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | English | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> This project is provided for network security research, learning, and driver development/debugging only. Any use for illegal or unauthorized activities is strictly prohibited.

## Quick Start

1. Run the [certificate installer](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) to trust the root certificates. Run as administrator with `/VERYSILENT` for a silent install.
2. Prepare a cross-signed EV code signing certificate (this project does not provide certificates).

Choose either signing method below:

### Using the TrustAsia signing tool (default)

Extract the [TrustAsia signing tool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), edit `TimeStamp` and `ServerURL` in `hook.ini`, choose "Defined Timestamp" in `DSignTool.exe`, and sign in driver mode.

<details>
<summary>Command-line signing (signtool)</summary>

Sign with `signtool` (RFC 3161, recommended):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

For legacy systems, use an Authenticode timestamp with SHA-1:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Driver files also need a signed CAT file. See [Driver Signing Workflow](#driver-signing-workflow).

> Timestamps in URLs and `hook.ini` are in UTC. For example, `2015-01-01T00:00:00` equals `2015-01-01 08:00:00` Beijing time.

## Public TSA Servers

Use any of the public servers below; their root certificates are included in the certificate installer:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

URL format: `http://<server>/<yyyy-MM-ddTHH:mm:ss>`. Omit the time to use the server's current time.

## Overview

Code signing certificates are expensive, and Microsoft suspended EV cross-signing certificate CA issuance in July 2019. EV cross-signed certificates issued before that date can still sign drivers directly.

FakeSign uses a self-hosted timestamp server to choose any signing time within the certificate validity period, so the driver signature passes authentication.

- Supports RFC 3161 (`/tr`) and Authenticode (`/t`)
- Supports SHA-1, SHA-256, SHA-384, SHA-512, SM3 with RSA, ECC, and SM2 keys
- Deploys on Cloudflare Workers, a local Windows service, or Docker

## Driver Signing Workflow

1. Set `DriverVer` in the `.inf` file within the certificate validity period, e.g. `DriverVer = 01/01/2015,1.0.1.0`.
2. Sign SYS and DLL files as above, with a time no earlier than `DriverVer`.
3. Set the system time to no earlier than `DriverVer`.
4. Generate the CAT file with `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Sign the CAT file with a time no earlier than its creation time:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Time order: `DriverVer time` ≤ `SYS/DLL signing time` ≤ `CAT creation time` ≤ `CAT signing time`. For more platform arguments and disabling driver signature enforcement, see the [driver signing docs](../docs/en/guide/driver-signing.md).

## Self-Hosting the TSA Server

In most cases the public servers are sufficient. For custom certificates or private deployments:

- **Cloudflare Workers (recommended)**: configure `TSA_CERT`, `TSA_KEYS` (via `wrangler secret` is recommended), `TSA_TYPE`, and `TSA_FAKE` in `TSWorker/wrangler.toml`, then run `cd TSWorker && npm install && npm run deploy`.
- **Local Windows service**: place `TSA.crt` and `TSA.key` next to `TimeStamping.exe`, edit `config.json` as needed, and run as administrator.
- **Docker**: place the certificate files into `DockerUI/app/`, then run `docker build -t tsa-server ./DockerUI` and `docker run --rm -p 80:80 tsa-server`.

Request a timestamp certificate from the [Pikachu Public Test CA](https://testca.524228.xyz/), or follow the [XCA guide](https://code.52pika.cn/index.php/archives/330/) to issue your own. The certificate must include the time stamping extended key usage, valid CRL or OCSP URLs, and the server must support SHA-1 and SHA-256.

See the [self-hosting docs](../docs/en/guide/deploy-tsa.md) for details.

## Build from Source

- **TSWorker**: `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: requires Visual Studio 2019+ and .NET Framework 4.8; run `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: install Detours, open `SignTool/HookSigntool.sln` in Visual Studio, and build; see [SignTool/README.md](../SignTool/README.md)
- **Documentation site**: `cd docs && npm install && npm run dev`

Downloads: [certificate installer](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [TrustAsia signing tool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [timestamp server](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [all-in-one package](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Support

- [Online documentation](https://fakesign.pages.dev) · [English docs](../docs/en/guide/introduction.md) · [Author's article](https://code.52pika.cn/index.php/archives/277/)
- Report issues or suggestions: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## License

This project is licensed under the [MIT](../LICENSE) License.

## Acknowledgements

- [Timestamp signing library and local demo server](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Modified DSignTool with custom timestamp support](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Summary of Windows driver signing authentication](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Digital certificate forgery and exploitation](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Disclaimer

This project is provided for network security research, learning, and driver development/debugging only. Any use for illegal or unauthorized activities is strictly prohibited. See the full [Disclaimer](../Argument/Disclaimer-English.MD).
