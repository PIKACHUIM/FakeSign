# Introdução

## Contexto

Comprar um certificado de assinatura de código é muito caro: um certificado EV de assinatura de código custa alguns milhares por ano. Para desenvolvedores individuais ou para necessidades de depuração de drivers, isso é extremamente desvantajoso.

A Microsoft suspendeu a emissão de certificados CA de assinatura cruzada EV em julho de 2019. Os certificados emitidos antes disso ainda podem ser usados para autenticação de assinatura de drivers. Usando um servidor de timestamp próprio junto com esses certificados, é possível falsificar o horário de assinatura para obter a assinatura de drivers.

## Como funciona

1. Prepare um certificado EV de assinatura de código com assinatura cruzada (este projeto não fornece nenhum certificado)
2. Montar um servidor de timestamp próprio (TSA)
3. Ao assinar, especificar uma URL de timestamp personalizada, definindo o horário dentro da validade do certificado
4. Ao validar a assinatura, o Windows verifica o timestamp e confirma que a assinatura foi concluída dentro da validade do certificado

## Componentes do projeto

| Módulo | Descrição | Pilha tecnológica |
|--------|-----------|-------------------|
| **TSWorker** | Serviço de timestamp no Cloudflare Workers | TypeScript / Hono |
| **TimeTool** | Servidor de timestamp local do Windows | C# / .NET / BouncyCastle |
| **SignTool** | Ferramenta de assinatura com Hook | C++ |
| **DockerUI** | Implantação em contêiner Docker | Mono / Ubuntu |

## Protocolos e algoritmos suportados

**Protocolos de timestamp:**
- RFC 3161 (signtool `/tr`)
- Microsoft Authenticode (signtool `/t`)

**Algoritmos de resumo:** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**Algoritmos de assinatura:** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## Serviços públicos disponíveis

| Endereço de timestamp | Status |
|---|---|
| `http://timers.dns.navy/` | ✅ Disponível |
| `http://timers.524228.xyz/` | ✅ Disponível |
| `http://timers.us.kg/` | ✅ Disponível |
