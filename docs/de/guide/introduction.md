# Einführung

## Hintergrund

Code-Signing-Zertifikate sind teuer – EV-Zertifikate kosten jährlich mehrere tausend Euro. Für einzelne Entwickler oder zum Testen von Treibern ist das nicht praktikabel.

Microsoft hat im Juli 2019 die Ausstellung von EV-Cross-Signing-Zertifikaten durch CAs ausgesetzt. Zertifikate, die vor diesem Zeitpunkt ausgestellt wurden, können weiterhin zum Signieren von Treibern verwendet werden. Mit einem selbst gehosteten Zeitstempelserver und diesen Zertifikaten können wir Signierzeitstempel fälschen und so die Treiber-Authentifizierung erreichen.

## Funktionsweise

1. Ein cross-signiertes EV-Code-Signing-Zertifikat besorgen (dieses Projekt stellt keine Zertifikate bereit)
2. Einen selbst gehosteten Zeitstempelserver (TSA) einrichten
3. Treiber mit einer benutzerdefinierten Zeitstempel-URL signieren und die Zeit in den Gültigkeitszeitraum des Zertifikats legen
4. Windows validiert den Zeitstempel und bestätigt, dass die Signatur während der Gültigkeit des Zertifikats erstellt wurde

## Komponenten

| Modul | Beschreibung | Technologie |
|--------|-------------|-------|
| **TSWorker** | Cloudflare-Workers-TSA-Dienst | TypeScript / Hono |
| **TimeTool** | Lokaler Windows-TSA-Server | C# / .NET / BouncyCastle |
| **SignTool** | Hook-Signierwerkzeug | C++ |
| **DockerUI** | Docker-Bereitstellung | Mono / Ubuntu |

## Unterstützte Protokolle & Algorithmen

**Zeitstempelprotokolle:** RFC 3161, Microsoft Authenticode

**Hash-Algorithmen:** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**Signieralgorithmen:** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## Öffentliche TSA-Server

| URL | Status |
|-----|--------|
| `http://timers.dns.navy/` | ✅ Aktiv |
| `http://timers.524228.xyz/` | ✅ Aktiv |
| `http://timers.us.kg/` | ✅ Aktiv |
