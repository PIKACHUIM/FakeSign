# Principios

## Idea central

La lógica central de la verificación de firmas de controladores de Windows es: **una firma es válida si la marca de tiempo está dentro del periodo de validez del certificado.**

Mediante un servidor de marcas de tiempo autoalojado podemos devolver marcas de tiempo de cualquier momento, haciendo que la firma parezca haberse completado dentro del periodo de validez del certificado.

![Diagrama de principios](https://github.com/PIKACHUIM/FakeSign/raw/main/Pictures/20230425160222.jpg)

## Protocolos de marca de tiempo

### RFC 3161

Protocolo estándar de marcas de tiempo, invocado por signtool con el parámetro `/tr`:

1. El cliente envía `TimeStampRequest` (contiene el hash del archivo)
2. El servidor genera `TSTInfo` (hora, número de serie, política, etc.)
3. Lo envuelve en CMS SignedData y lo firma
4. Devuelve `TimeStampResponse`

### Authenticode

Protocolo de marcas de tiempo antiguo de Microsoft, invocado por signtool con el parámetro `/t`:

1. El cliente envía los datos de firma codificados en Base64
2. El servidor extrae el contenido de la firma
3. Genera un CMS SignedData con la hora de firma
4. Devuelve una respuesta codificada en Base64

## Requisitos de la TSA propia

1. **Certificado de la TSA**: debe incluir el uso extendido de clave (EKU) de sellado de tiempo
2. **CRL/OCSP**: el certificado debe tener direcciones válidas para la comprobación de revocación
3. **Algoritmos de firma**: debe admitir al menos SHA-1 y SHA-256

## Por qué se puede eludir la verificación

Los certificados EV de firma cruzada emitidos por Microsoft antes de julio de 2019 tienen la capacidad de firmar controladores directamente. Siempre que la marca de tiempo indique que la firma se completó dentro del periodo de validez del certificado, Windows aceptará dicha firma.

::: danger Advertencia
Esta técnica está destinada únicamente a la investigación en seguridad y a la depuración en el desarrollo de controladores, y no debe usarse para ningún fin ilegal.
:::
