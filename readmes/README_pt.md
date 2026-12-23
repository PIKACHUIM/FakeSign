<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Conjunto de ferramentas de falsificação de assinatura de drivers do Windows baseado em um serviço de timestamp próprio (TSA)</em></p>
  <p>Com um certificado EV com assinatura cruzada, conclua a autenticação de assinatura de drivers por meio de um horário de assinatura personalizado</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="Licença de código aberto" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Plataformas suportadas" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="Estrelas" /></a>

📖 [Documentação online](https://fakesign.pages.dev) · 🔑 [Solicitar certificado de timestamp](https://testca.524228.xyz/) · ⚠️ [Aviso legal](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | Português | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Este projeto destina-se apenas a pesquisa de tecnologia de segurança de redes, aprendizado e depuração de desenvolvimento de drivers, e é estritamente proibido para qualquer finalidade ilegal ou irregular.

## Início rápido

1. Execute a [ferramenta de instalação de certificados](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) para confiar no certificado raiz; com privilégios de administrador, adicione `/VERYSILENT` para instalação silenciosa.
2. Prepare um certificado EV de assinatura de código com assinatura cruzada (este projeto não fornece nenhum certificado).

Escolha um dos métodos de assinatura abaixo:

### Usando a ferramenta de assinatura TrustAsia (padrão)

Extraia a [ferramenta de assinatura TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), edite `TimeStamp` e `ServerURL` em `hook.ini` e, no `DSignTool.exe`, selecione "Timestamp definido" e assine no modo driver.

<details>
<summary>Assinatura por linha de comando (signtool)</summary>

Assine com `signtool` (RFC 3161, recomendado):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

Em sistemas antigos, você pode usar o timestamp Authenticode com SHA-1:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Os arquivos de driver também precisam gerar e assinar um CAT; veja [Fluxo de assinatura de drivers](#fluxo-de-assinatura-de-drivers).

> Os endereços de timestamp e o horário em `hook.ini` estão em UTC; por exemplo, `2015-01-01T00:00:00` corresponde a `2015-01-01 08:00:00` no horário de Pequim.

## Servidores de timestamp públicos

Você pode usar diretamente os seguintes serviços públicos; os certificados raiz já estão incluídos na ferramenta de instalação de certificados:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

Formato do endereço: `http://<endereço-do-servidor>/<yyyy-MM-ddTHH:mm:ss>`; se o horário for omitido, será usado o horário atual do servidor.

## Visão geral dos recursos

Comprar um certificado de assinatura de código tem um custo alto, e a Microsoft suspendeu a emissão de certificados CA de assinatura cruzada EV em julho de 2019; os certificados EV com assinatura cruzada emitidos anteriormente ainda podem assinar drivers diretamente.

O FakeSign permite especificar qualquer horário de assinatura por meio de um serviço de timestamp próprio, fazendo com que o timestamp fique dentro da validade do certificado e, assim, concluindo a autenticação de assinatura de drivers.

- Suporta os protocolos RFC 3161 (`/tr`) e Authenticode (`/t`)
- Suporta resumos SHA-1, SHA-256, SHA-384, SHA-512, SM3 e chaves RSA, ECC, SM2
- Suporta implantação em Cloudflare Workers, serviço local do Windows e Docker

## Fluxo de assinatura de drivers

1. Altere `DriverVer` no arquivo `.inf` para uma data dentro da validade do certificado, por exemplo `DriverVer = 01/01/2015,1.0.1.0`.
2. Assine os arquivos SYS e DLL conforme descrito acima, com horário de assinatura não anterior a `DriverVer`.
3. Ajuste o horário do sistema para um horário não anterior a `DriverVer`.
4. Gere o CAT com `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Assine o CAT com horário de assinatura não anterior ao horário de criação do CAT:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Ordem temporal: `horário do DriverVer` ≤ `horário de assinatura do SYS/DLL` ≤ `horário de criação do CAT` ≤ `horário de assinatura do CAT`. Para mais parâmetros de plataforma e métodos para desativar a imposição de assinatura de drivers, consulte a [documentação de assinatura de drivers](../docs/pt/guide/driver-signing.md).

## Serviço de timestamp próprio

Na maioria dos casos, basta usar diretamente o serviço de timestamp público. Caso precise de certificados personalizados ou de implantação privada, você pode escolher uma das seguintes formas:

- **Cloudflare Workers (recomendado)**: configure `TSA_CERT`, `TSA_KEYS` (recomenda-se usar `wrangler secret`), `TSA_TYPE` e `TSA_FAKE` em `TSWorker/wrangler.toml` e depois execute `cd TSWorker && npm install && npm run deploy`.
- **Serviço local do Windows**: coloque `TSA.crt` e `TSA.key` no mesmo diretório do `TimeStamping.exe`, edite `config.json` conforme necessário e execute como administrador.
- **Docker**: coloque os certificados em `DockerUI/app/`, execute `docker build -t tsa-server ./DockerUI` e depois `docker run --rm -p 80:80 tsa-server`.

O certificado de timestamp pode ser solicitado no [Pikachu Public Test CA](https://testca.524228.xyz/) (CA raiz pública de teste do Pikachu), ou você pode emiti-lo por conta própria seguindo o [tutorial do XCA](https://code.52pika.cn/index.php/archives/330/). O certificado deve incluir o uso estendido de chave de timestamp, configurar endereços válidos de CRL ou de consulta de status de certificado online, e o serviço deve suportar tanto SHA-1 quanto SHA-256.

Para mais detalhes, consulte a [documentação de hospedagem própria do serviço](../docs/pt/guide/deploy-tsa.md).

## Compilar a partir do código-fonte

- **TSWorker**: execute `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: requer Visual Studio 2019 ou superior e .NET Framework 4.8; execute `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: após instalar o Detours, abra `SignTool/HookSigntool.sln` no Visual Studio e compile; a configuração está em [SignTool/README.md](../SignTool/README.md)
- **Site de documentação**: execute `cd docs && npm install && npm run dev`

Downloads pré-compilados: [ferramenta de instalação de certificados](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [ferramenta de assinatura TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [serviço de timestamp](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [pacote tudo-em-um](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Suporte

- [Documentação online](https://fakesign.pages.dev) · [Documentação em português](../docs/pt/guide/introduction.md) · [Artigo do autor](https://code.52pika.cn/index.php/archives/277/)
- Relatar problemas ou sugestões: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Licença de código aberto

Este projeto é de código aberto sob a licença [MIT](../LICENSE).

## Referências e agradecimentos

- [Biblioteca de assinatura de timestamp e servidor de demonstração local](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Ferramenta de assinatura digital Asia Integrity (versão modificada)](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Resumo geral sobre autenticação de assinatura de drivers do Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Falsificação e uso de certificados digitais](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Aviso legal

Este projeto destina-se apenas a pesquisa de tecnologia de segurança de redes, aprendizado e depuração de desenvolvimento de drivers, e é estritamente proibido para qualquer finalidade ilegal ou irregular. Para os termos completos, consulte o [Aviso legal](../Argument/Disclaimer-English.MD).
