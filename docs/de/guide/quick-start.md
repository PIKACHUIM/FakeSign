# Schnellstart

## Voraussetzungen

1. Windows (7/8/10/11)
2. Cross-signiertes EV-Code-Signing-Zertifikat (dieses Projekt **stellt keine Zertifikate bereit**)
3. [Installationsprogramm für vertrauenswürdige Zertifikate](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## Schritt 1: Vertrauenswürdiges Zertifikat installieren

Laden Sie das [Installationsprogramm für vertrauenswürdige Zertifikate](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) herunter und führen Sie es aus.

Stille Installation:
```cmd
PikachuTestCert.exe /VERYSILENT   # Vollständig still (Administratorrechte erforderlich)
PikachuTestCert.exe /SILENT       # Nur Bestätigungsdialog ausblenden
```

## Schritt 2: Dateien signieren

### Mit dem TrustAsia-Signier-Tool (Standard)

Laden Sie das [TrustAsia-Signier-Tool](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) herunter und konfigurieren Sie `hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>Kommandozeilen-Signierung (signtool)</summary>

Mit `signtool` signieren (RFC 3161, empfohlen):

**RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## Zeitstempel-URL-Format

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- Ohne Datum/Uhrzeit wird die aktuelle echte Zeit verwendet
- Das Zeitformat ist UTC

## Wichtige Hinweise

::: warning Reihenfolge der Signierzeiten
Treiberversionszeit ≤ sys/dll-Signierzeit ≤ CAT-Erstellungszeit ≤ CAT-Signierzeit
:::
