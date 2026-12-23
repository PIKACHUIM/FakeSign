<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Windows-Treiber-Fälschungssignatur-Toolkit auf Basis eines selbst gehosteten Zeitstempeldienstes (TSA)</em></p>
  <p>Mit einem EV-Cross-Signing-Zertifikat und einer frei wählbaren Signierzeit die Treibersignatur-Authentifizierung abschließen</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/Lizenz-MIT-blue.svg" alt="Lizenz" /></a>
<img src="https://img.shields.io/badge/Plattform-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Unterstützte Plattformen" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=Sterne&color=%23ED8936&logo=github" alt="Sterne" /></a>

📖 [Online-Dokumentation](https://fakesign.pages.dev) · 🔑 [Zeitstempel-Zertifikat beantragen](https://testca.524228.xyz/) · ⚠️ [Haftungsausschluss](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

Deutsch | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Dieses Projekt dient ausschließlich der Forschung, dem Lernen und der Debugging-Entwicklung von Windows-Treibern im Bereich der Netzwerksicherheit. Jede illegale oder regelwidrige Nutzung ist streng verboten.

## Schnellstart

1. Führen Sie das [Zertifikat-Installationstool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) aus, um den Root-Zertifikaten zu vertrauen. Mit Administratorrechten kann `/VERYSILENT` für eine stille Installation verwendet werden.
2. Besorgen Sie ein cross-signiertes EV-Code-Signing-Zertifikat (dieses Projekt stellt keine Zertifikate bereit).

Wählen Sie eine der folgenden Signiermethoden:

### Mit dem TrustAsia-Signier-Tool (Standard)

Entpacken Sie das [TrustAsia-Signier-Tool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), ändern Sie `TimeStamp` und `ServerURL` in `hook.ini`, wählen Sie in `DSignTool.exe` „Definierter Zeitstempel“ und signieren Sie im Treibermodus.

<details>
<summary>Kommandozeilen-Signierung (signtool)</summary>

Mit `signtool` signieren (RFC 3161, empfohlen):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

Bei älteren Systemen kann alternativ ein Authenticode-Zeitstempel mit SHA-1 verwendet werden:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Treiberdateien benötigen zusätzlich eine generierte und signierte CAT-Datei, siehe [Treiber-Signatur-Workflow](#treiber-signatur-workflow).

> Die Zeitstempel-URLs und die Zeiten in `hook.ini` sind in UTC; zum Beispiel entspricht `2015-01-01T00:00:00` der Pekinger Zeit `2015-01-01 08:00:00`.

## Öffentliche Zeitstempeldienste

Die folgenden öffentlichen Dienste können direkt verwendet werden; die Root-Zertifikate sind bereits im Zertifikat-Installationstool enthalten:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

URL-Format: `http://<Serveradresse>/<yyyy-MM-ddTHH:mm:ss>`; wird die Zeit weggelassen, wird die aktuelle Serverzeit verwendet.

## Funktionsübersicht

Der Kauf von Code-Signing-Zertifikaten ist teuer, und Microsoft hat im Juli 2019 die Ausstellung von EV-Cross-Signing-Zertifikaten durch CAs ausgesetzt; zuvor ausgestellte EV-Cross-Signing-Zertifikate können jedoch weiterhin direkt zum Signieren von Treibern verwendet werden.

FakeSign legt über einen selbst gehosteten Zeitstempeldienst eine beliebige Signierzeit fest, sodass der Zeitstempel in den Gültigkeitszeitraum des Zertifikats fällt und die Treibersignatur-Authentifizierung abgeschlossen wird.

- Unterstützt sowohl RFC 3161 (`/tr`) als auch Authenticode (`/t`)
- Unterstützt SHA-1, SHA-256, SHA-384, SHA-512, SM3 sowie RSA-, ECC- und SM2-Schlüssel
- Unterstützt die Bereitstellung auf Cloudflare Workers, als lokalem Windows-Dienst und mit Docker

## Treiber-Signatur-Workflow

1. Ändern Sie `DriverVer` in der `.inf`-Datei auf einen Zeitpunkt innerhalb des Gültigkeitszeitraums des Zertifikats, z. B. `DriverVer = 01/01/2015,1.0.1.0`.
2. Signieren Sie SYS- und DLL-Dateien wie oben beschrieben; die Signierzeit darf nicht vor `DriverVer` liegen.
3. Stellen Sie die Systemzeit auf einen Zeitpunkt ein, der nicht vor `DriverVer` liegt.
4. Generieren Sie die CAT-Datei mit `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Signieren Sie die CAT-Datei; die Signierzeit darf nicht vor der Erstellungszeit der CAT-Datei liegen:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Zeitreihenfolge: `DriverVer-Zeit` ≤ `SYS/DLL-Signierzeit` ≤ `CAT-Erstellungszeit` ≤ `CAT-Signierzeit`. Weitere Plattformparameter und Methoden zum Deaktivieren der erzwungenen Treibersignatur finden Sie in der [Treiber-Signatur-Dokumentation](../docs/de/guide/driver-signing.md).

## Selbst gehosteter Zeitstempeldienst

In der Regel reicht die direkte Nutzung der öffentlichen Zeitstempeldienste aus. Wenn Sie ein eigenes Zertifikat oder eine private Bereitstellung benötigen, stehen folgende Möglichkeiten zur Verfügung:

- **Cloudflare Workers (empfohlen)**: Konfigurieren Sie in `TSWorker/wrangler.toml` `TSA_CERT`, `TSA_KEYS` (vorzugsweise über `wrangler secret`), `TSA_TYPE` und `TSA_FAKE`, und führen Sie dann `cd TSWorker && npm install && npm run deploy` aus.
- **Lokaler Windows-Dienst**: Legen Sie `TSA.crt` und `TSA.key` in dasselbe Verzeichnis wie `TimeStamping.exe`, passen Sie `config.json` bei Bedarf an und führen Sie die Datei mit Administratorrechten aus.
- **Docker**: Legen Sie die Zertifikate in `DockerUI/app/` ab, führen Sie `docker build -t tsa-server ./DockerUI` aus und starten Sie dann `docker run --rm -p 80:80 tsa-server`.

Zeitstempel-Zertifikate können Sie bei der [Pikachu-öffentlichen-Test-Root-CA](https://testca.524228.xyz/) beantragen oder gemäß der [XCA-Anleitung](https://code.52pika.cn/index.php/archives/330/) selbst ausstellen. Das Zertifikat muss die erweiterte Schlüsselverwendung für Zeitstempel enthalten sowie eine gültige Sperrliste (CRL) oder Online-Zertifikatstatus-URL konfiguriert haben; der Dienst muss sowohl SHA-1 als auch SHA-256 unterstützen.

Weitere Details finden Sie in der [Dokumentation zur Selbstbereitstellung](../docs/de/guide/deploy-tsa.md).

## Aus dem Quellcode erstellen

- **TSWorker**: `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: erfordert Visual Studio 2019 oder neuer und .NET Framework 4.8; führen Sie `msbuild TimeStamping.sln /p:Configuration=Release` aus
- **SignTool**: Installieren Sie Detours, öffnen Sie `SignTool/HookSigntool.sln` in Visual Studio und kompilieren Sie; Konfiguration siehe [SignTool/README.md](../SignTool/README.md)
- **Dokumentationsseite**: `cd docs && npm install && npm run dev`

Vorkompilierte Downloads: [Zertifikat-Installationstool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [TrustAsia-Signier-Tool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [Zeitstempeldienst](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [2-in-1-Komplettpaket](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Hilfe und Support

- [Online-Dokumentation](https://fakesign.pages.dev) · [Deutsche Dokumentation](../docs/de/guide/introduction.md) · [Artikel des Autors](https://code.52pika.cn/index.php/archives/277/)
- Probleme oder Vorschläge melden: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Open-Source-Lizenz

Dieses Projekt ist unter der [MIT](../LICENSE)-Lizenz quelloffen.

## Referenzen und Danksagungen

- [Zeitstempel-Signaturbibliothek und lokaler Demo-Server](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Modifizierte Version des AsiaTrust-Digital-Signaturtools](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Kurze Zusammenfassung zur Windows-Treibersignatur-Authentifizierung](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Fälschung und Nutzung digitaler Zertifikate](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Haftungsausschluss

Dieses Projekt dient ausschließlich der Forschung, dem Lernen und der Debugging-Entwicklung von Treibern im Bereich der Netzwerksicherheit. Jede illegale oder regelwidrige Nutzung ist streng verboten. Die vollständigen Bedingungen finden Sie im [Haftungsausschluss](../Argument/Disclaimer-English.MD).
