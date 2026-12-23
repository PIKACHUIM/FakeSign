# Prinzipien

## Kernkonzept

Logik der Windows-Treibersignaturprüfung: **Eine Signatur ist gültig, wenn der Zeitstempel in den Gültigkeitszeitraum des Zertifikats fällt.**

Durch einen selbst gehosteten Zeitstempelserver können wir beliebige Zeitstempel zurückgeben, sodass Signaturen so erscheinen, als wären sie während der Gültigkeit des Zertifikats erstellt worden.

## Zeitstempelprotokolle

### RFC 3161

Standard-Zeitstempelprotokoll, aufgerufen über `signtool /tr`:

1. Client sendet `TimeStampRequest` (enthält Datei-Hash)
2. Server erzeugt `TSTInfo` (Zeit, Seriennummer, Richtlinie)
3. Einbetten in CMS SignedData und signieren
4. Gibt `TimeStampResponse` zurück

### Authenticode

Älteres Microsoft-Protokoll, aufgerufen über `signtool /t`:

1. Client sendet Base64-kodierte Signaturdaten
2. Server extrahiert den Signaturinhalt
3. Erzeugt CMS SignedData mit Signierzeit
4. Gibt eine Base64-kodierte Antwort zurück

## Anforderungen an TSA-Zertifikate

- Key Usage: Digital Signature
- Enhanced Key Usage: Time Stamping (1.3.6.1.5.5.7.3.8)
- Gültiger CRL- oder OCSP-Endpunkt

::: danger Warnung
Diese Technik dient ausschließlich der Sicherheitsforschung und dem Debugging der Treiberentwicklung.
:::
