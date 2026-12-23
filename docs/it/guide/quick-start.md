# Avvio rapido

## Prerequisiti

1. Sistema Windows (7/8/10/11)
2. Certificato di firma del codice EV con firma incrociata (questo progetto **non fornisce alcun certificato**)
3. [Strumento di installazione dei certificati digitali](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## Passaggio 1: installare il certificato attendibile

Scarica ed esegui lo [strumento di installazione dei certificati digitali](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) e completa l'installazione seguendo le istruzioni.

Installazione silenziosa:
```cmd
PikachuTestCert.exe /VERYSILENT   # Completamente silenziosa (richiede privilegi di amministratore)
PikachuTestCert.exe /SILENT       # Nasconde solo la finestra di conferma
```

## Passaggio 2: firmare i file

### Uso dello strumento di firma TrustAsia (predefinito)

Scarica lo [strumento di firma TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) e configura `hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>Firma da riga di comando (signtool)</summary>

Firma con `signtool` (RFC 3161, consigliato):

**Timestamp RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Timestamp Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## Formato dell'URL timestamp

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- Se ometti la parte relativa all'orario viene usato l'orario reale corrente
- Il formato dell'orario è UTC

## Note importanti

::: warning Ordine degli orari di firma
Orario versione driver ≤ orario firma sys/dll ≤ orario creazione CAT ≤ orario firma CAT
:::

::: tip Nessun server auto-ospitato necessario
In genere è sufficiente utilizzare direttamente i server timestamp pubblici, senza necessità di self-hosting.
:::
