# Introduzione

## Contesto

L'acquisto di un certificato di firma del codice è molto costoso: un certificato EV costa migliaia di yuan l'anno. Per gli sviluppatori individuali o per esigenze di debug dei driver non è affatto conveniente.

Nel luglio 2019 Microsoft ha sospeso l'emissione di certificati CA con firma incrociata EV. I certificati emessi prima di tale data possono comunque essere utilizzati per l'autenticazione della firma dei driver. Sfruttando un server timestamp auto-ospitato insieme a questi certificati, è possibile falsificare l'orario di firma per ottenere la firma dei driver.

## Come funziona

1. Prepara un certificato di firma del codice EV con firma incrociata (questo progetto non fornisce alcun certificato)
2. Configurare un server timestamp auto-ospitato (TSA)
3. Specificare un URL timestamp personalizzato al momento della firma, impostando un orario all'interno del periodo di validità del certificato
4. Quando Windows verifica la firma controlla il timestamp e conferma che la firma è stata apposta durante il periodo di validità del certificato

## Componenti del progetto

| Modulo | Descrizione | Stack tecnologico |
|--------|-------------|-------|
| **TSWorker** | Servizio timestamp su Cloudflare Workers | TypeScript / Hono |
| **TimeTool** | Server timestamp locale per Windows | C# / .NET / BouncyCastle |
| **SignTool** | Strumento di firma con hook | C++ |
| **DockerUI** | Deployment in container Docker | Mono / Ubuntu |

## Protocolli e algoritmi supportati

**Protocolli timestamp:**
- RFC 3161 (signtool `/tr`)
- Microsoft Authenticode (signtool `/t`)

**Algoritmi di hash:** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**Algoritmi di firma:** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## Server pubblici disponibili

| Indirizzo timestamp | Stato |
|---|---|
| `http://timers.dns.navy/` | ✅ Disponibile |
| `http://timers.524228.xyz/` | ✅ Disponibile |
| `http://timers.us.kg/` | ✅ Disponibile |
