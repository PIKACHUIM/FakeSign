# Início rápido

## Pré-requisitos

1. Sistema Windows (7/8/10/11)
2. Certificado EV de assinatura de código com assinatura cruzada (este projeto **não fornece nenhum certificado**)
3. [Ferramenta de instalação de certificados digitais](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## Etapa 1: Instalar o certificado de confiança

Baixe e execute a [ferramenta de instalação de certificados digitais](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) e conclua a instalação seguindo as instruções.

Instalação silenciosa:
```cmd
PikachuTestCert.exe /VERYSILENT   # Totalmente silenciosa (requer privilégios de administrador)
PikachuTestCert.exe /SILENT       # Oculta apenas a caixa de confirmação
```

## Etapa 2: Assinar arquivos

### Usando a ferramenta de assinatura TrustAsia (padrão)

Baixe a [ferramenta de assinatura TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) e configure o `hook.ini`:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>Assinatura por linha de comando (signtool)</summary>

Assine com `signtool` (RFC 3161, recomendado):

**Timestamp RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Timestamp Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## Formato da URL de timestamp

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- Omitir a parte do horário usa o horário real atual
- O formato do horário é UTC

## Observações

::: warning Ordem do horário de assinatura
Horário da versão do driver ≤ horário de assinatura do sys/dll ≤ horário de criação do CAT ≤ horário de assinatura do CAT
:::

::: tip Sem necessidade de serviço próprio
Na maioria dos casos, basta usar diretamente o serviço de timestamp público; não é necessário hospedar o seu próprio.
:::
