# Introducción

## Antecedentes

Los certificados de firma de código resultan caros: un certificado EV cuesta varios miles de yuanes al año. Para desarrolladores individuales o necesidades de depuración de controladores, esto no es nada rentable.

Microsoft suspendió en julio de 2019 la emisión de CA de certificados EV de firma cruzada de controladores. Los certificados emitidos antes de esa fecha todavía pueden usarse para la autenticación de firma de controladores. Con un servidor de marcas de tiempo autoalojado y estos certificados, es posible falsificar la hora de firma para lograr la firma de controladores.

## Cómo funciona

1. Prepare un certificado EV de firma de código con firma cruzada (este proyecto no proporciona ningún certificado)
2. Monte un servidor de marcas de tiempo autoalojado (TSA)
3. Al firmar, especifique una URL de marca de tiempo personalizada y fije la hora dentro del periodo de validez del certificado
4. Al verificar la firma, Windows comprueba la marca de tiempo y confirma que la firma se completó dentro del periodo de validez del certificado

## Componentes del proyecto

| Módulo | Descripción | Tecnologías |
|--------|-------------|-------------|
| **TSWorker** | Servicio de marcas de tiempo en Cloudflare Workers | TypeScript / Hono |
| **TimeTool** | Servidor local de marcas de tiempo para Windows | C# / .NET / BouncyCastle |
| **SignTool** | Herramienta de firma con Hook | C++ |
| **DockerUI** | Despliegue en contenedores Docker | Mono / Ubuntu |

## Protocolos y algoritmos compatibles

**Protocolos de marca de tiempo:** RFC 3161, Microsoft Authenticode

**Algoritmos de resumen:** SHA-1, SHA-256, SHA-384, SHA-512, SM3

**Algoritmos de firma:** RSA 2048/3072/4096, ECC P-256/P-384/P-521, SM2

## Servidores TSA públicos

| URL | Estado |
|-----|--------|
| `http://timers.dns.navy/` | ✅ Activo |
| `http://timers.524228.xyz/` | ✅ Activo |
| `http://timers.us.kg/` | ✅ Activo |
