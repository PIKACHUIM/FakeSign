<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Kit di strumenti per la falsificazione della firma dei driver Windows basato su un servizio timestamp (TSA) auto-ospitato</em></p>
  <p>Con un certificato EV con firma incrociata, completa l'autenticazione della firma dei driver scegliendo un orario di firma personalizzato</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="Licenza open source" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Piattaforme supportate" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="Stelle" /></a>

📖 [Documentazione online](https://fakesign.pages.dev) · 🔑 [Richiedi un certificato timestamp](https://testca.524228.xyz/) · ⚠️ [Dichiarazione di non responsabilità](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | Italiano | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Questo progetto è destinato esclusivamente alla ricerca sulla sicurezza informatica, allo studio e al debug dello sviluppo di driver. È severamente vietato qualsiasi uso illegale o in violazione di leggi e regolamenti.

## Avvio rapido

1. Esegui lo [strumento di installazione dei certificati](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) per considerare attendibili i certificati radice; con privilegi di amministratore puoi aggiungere `/VERYSILENT` per un'installazione silenziosa.
2. Prepara un certificato di firma del codice EV con firma incrociata (questo progetto non fornisce alcun certificato).

Scegli uno dei metodi di firma seguenti:

### Uso dello strumento di firma TrustAsia (predefinito)

Decomprimi lo [strumento di firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), modifica `TimeStamp` e `ServerURL` in `hook.ini`, seleziona «Timestamp definito» in `DSignTool.exe` e firma in modalità driver.

<details>
<summary>Firma da riga di comando (signtool)</summary>

Firma con `signtool` (RFC 3161, consigliato):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

Per i sistemi meno recenti puoi usare il timestamp Authenticode con SHA-1:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Anche i file dei driver richiedono la generazione e la firma di un file CAT; vedi [Procedura di firma dei driver](#procedura-di-firma-dei-driver).

> Gli indirizzi dei timestamp e gli orari in `hook.ini` sono in UTC; ad esempio `2015-01-01T00:00:00` corrisponde alle `2015-01-01 08:00:00` ora di Pechino.

## Server timestamp pubblici

Puoi usare direttamente i seguenti server pubblici; i certificati radice sono già inclusi nello strumento di installazione dei certificati:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

Formato dell'indirizzo: `http://<server>/<yyyy-MM-ddTHH:mm:ss>`; se ometti l'orario viene usato l'orario corrente del server.

## Panoramica delle funzionalità

L'acquisto di un certificato di firma del codice è costoso e, inoltre, da luglio 2019 Microsoft ha sospeso l'emissione di certificati CA con firma incrociata EV; i certificati EV con firma incrociata emessi in precedenza possono comunque firmare direttamente i driver.

FakeSign utilizza un servizio timestamp auto-ospitato per specificare un orario di firma arbitrario, in modo che il timestamp ricada nel periodo di validità del certificato e l'autenticazione della firma del driver venga superata.

- Supporta entrambi i protocolli RFC 3161 (`/tr`) e Authenticode (`/t`)
- Supporta i digest SHA-1, SHA-256, SHA-384, SHA-512, SM3 e le chiavi RSA, ECC, SM2
- Supporta il deployment su Cloudflare Workers, servizio locale Windows e Docker

## Procedura di firma dei driver

1. Modifica `DriverVer` nel file `.inf` portandolo all'interno del periodo di validità del certificato, ad esempio `DriverVer = 01/01/2015,1.0.1.0`.
2. Firma i file SYS e DLL come descritto sopra; l'orario di firma non deve essere precedente a `DriverVer`.
3. Imposta l'ora di sistema a un valore non precedente a `DriverVer`.
4. Genera il file CAT con `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Firma il file CAT; l'orario di firma non deve essere precedente all'orario di creazione del file CAT:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Ordine temporale: `orario DriverVer` ≤ `orario di firma SYS/DLL` ≤ `orario di creazione CAT` ≤ `orario di firma CAT`. Per ulteriori parametri di piattaforma e per disabilitare l'imposizione della firma dei driver, consulta la [documentazione sulla firma dei driver](../docs/it/guide/driver-signing.md).

## Self-hosting del servizio timestamp

In genere è sufficiente usare direttamente i server timestamp pubblici. Se hai bisogno di un certificato personalizzato o di un deployment privato, puoi scegliere una delle seguenti opzioni:

- **Cloudflare Workers (consigliato)**: configura `TSA_CERT`, `TSA_KEYS` (si consiglia di usare `wrangler secret`), `TSA_TYPE` e `TSA_FAKE` in `TSWorker/wrangler.toml`, poi esegui `cd TSWorker && npm install && npm run deploy`.
- **Servizio locale Windows**: copia `TSA.crt` e `TSA.key` nella stessa directory di `TimeStamping.exe`, modifica `config.json` se necessario ed esegui come amministratore.
- **Docker**: copia i certificati in `DockerUI/app/`, esegui `docker build -t tsa-server ./DockerUI`, poi `docker run --rm -p 80:80 tsa-server`.

Il certificato timestamp può essere richiesto alla [CA di test pubblica Pikachu](https://testca.524228.xyz/) oppure puoi emetterlo autonomamente seguendo la [guida a XCA](https://code.52pika.cn/index.php/archives/330/). Il certificato deve includere l'utilizzo esteso della chiave per il timestamping e configurare indirizzi CRL o OCSP validi; il servizio deve supportare sia SHA-1 sia SHA-256.

Per i dettagli consulta la [documentazione sul self-hosting](../docs/it/guide/deploy-tsa.md).

## Compilazione dai sorgenti

- **TSWorker**: esegui `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: richiede Visual Studio 2019 o versione successiva e .NET Framework 4.8; esegui `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: dopo aver installato Detours, apri `SignTool/HookSigntool.sln` con Visual Studio e compila; per la configurazione vedi [SignTool/README.md](../SignTool/README.md)
- **Sito di documentazione**: esegui `cd docs && npm install && npm run dev`

Download precompilati: [strumento di installazione dei certificati](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [strumento di firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [servizio timestamp](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [pacchetto integrato tutto-in-uno](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Supporto

- [Documentazione online](https://fakesign.pages.dev) · [Documentazione in italiano](../docs/it/guide/introduction.md) · [Articoli dell'autore](https://code.52pika.cn/index.php/archives/277/)
- Segnala problemi o suggerimenti: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Licenza

Questo progetto è rilasciato con licenza [MIT](../LICENSE).

## Riferimenti e ringraziamenti

- [Libreria di firma timestamp e server demo locale](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Strumento di firma digitale TrustAsia (versione modificata)](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Breve riassunto sull'autenticazione della firma dei driver Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Falsificazione e sfruttamento dei certificati digitali](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Dichiarazione di non responsabilità

Questo progetto è destinato esclusivamente alla ricerca sulla sicurezza informatica, allo studio e al debug dello sviluppo di driver; è severamente vietato qualsiasi uso illegale o in violazione di leggi e regolamenti. Per i termini completi vedi la [dichiarazione di non responsabilità](../Argument/Disclaimer-English.MD).
