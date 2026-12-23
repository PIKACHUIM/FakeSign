# Princípios

## Ideia central

A lógica central da verificação de assinatura de drivers do Windows é: **a assinatura é válida se o horário de assinatura estiver dentro da validade do certificado**.

Montando um servidor de timestamp próprio, podemos retornar respostas de timestamp para qualquer horário, fazendo com que a assinatura pareça ter sido concluída dentro da validade do certificado.

![Diagrama de princípio](https://github.com/PIKACHUIM/FakeSign/raw/main/Pictures/20230425160222.jpg)

## Protocolos de timestamp

### RFC 3161

Protocolo de timestamp padrão, chamado pelo signtool com o parâmetro `/tr`:

1. O cliente envia `TimeStampRequest` (contendo o hash do arquivo)
2. O servidor gera `TSTInfo` (contendo horário, número de série etc.)
3. Empacota em CMS SignedData e assina
4. Retorna `TimeStampResponse`

### Authenticode

Protocolo de timestamp legado da Microsoft, chamado pelo signtool com o parâmetro `/t`:

1. O cliente envia dados de assinatura codificados em Base64
2. O servidor extrai o conteúdo da assinatura
3. Gera um CMS SignedData contendo o horário de assinatura
4. Retorna a resposta codificada em Base64

## Requisitos para hospedar o próprio TSA

1. **Certificado TSA**: deve conter o uso estendido de chave (EKU) de timestamp
2. **CRL/OCSP**: o certificado deve ter endereços válidos de verificação de revogação
3. **Algoritmo de assinatura**: deve suportar pelo menos SHA-1 e SHA-256

## Por que é possível contornar a verificação

Os certificados EV com assinatura cruzada emitidos pela Microsoft antes de julho de 2019 têm a capacidade de assinar drivers diretamente. Contanto que o timestamp indique que a assinatura foi concluída dentro da validade do certificado, o Windows aceitará essa assinatura.

::: danger Atenção
Esta técnica destina-se apenas a pesquisa de segurança e depuração de desenvolvimento de drivers, e não pode ser usada para qualquer finalidade ilegal.
:::
