<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>Набор инструментов для псевдоподписи драйверов Windows на основе собственного сервера штампов времени (TSA)</em></p>
  <p>С EV-сертификатом с перекрёстной подписью позволяет пройти аутентификацию подписи драйвера, задав произвольное время подписи</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%D0%9B%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-MIT-blue.svg" alt="Лицензия" /></a>
<img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="Поддерживаемые платформы" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%D0%97%D0%B2%D1%91%D0%B7%D0%B4%D1%8B&color=%23ED8936&logo=github" alt="Звёзды" /></a>

📖 [Онлайн-документация](https://fakesign.pages.dev) · 🔑 [Получить сертификат TSA](https://testca.524228.xyz/) · ⚠️ [Отказ от ответственности](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | Русский | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> Проект предназначен только для исследований в области сетевой безопасности, обучения и отладки драйверов. Строго запрещено использовать его в любых незаконных или запрещённых целях.

## Быстрый старт

1. Запустите [установщик сертификатов](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe), чтобы установить доверие к корневым сертификатам; при запуске от имени администратора можно добавить `/VERYSILENT` для тихой установки.
2. Подготовьте EV-сертификат подписи кода с перекрёстной подписью (проект не предоставляет никаких сертификатов).

Выберите один из способов подписи ниже:

### С помощью инструмента подписи TrustAsia (по умолчанию)

Распакуйте [инструмент подписи TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip), измените `TimeStamp` и `ServerURL` в `hook.ini`, в `DSignTool.exe` выберите «Заданный штамп времени» и подпишите в режиме драйвера.

<details>
<summary>Подпись из командной строки (signtool)</summary>

Подпишите с помощью `signtool` (RFC 3161, рекомендуется):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

Для старых систем можно использовать штамп времени Authenticode с SHA-1:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

Для файлов драйвера также нужно создать и подписать CAT, см. [Процесс подписи драйвера](#процесс-подписи-драйвера).

> Адреса в URL штампов времени и время в `hook.ini` указываются в UTC, например, `2015-01-01T00:00:00` соответствует `2015-01-01 08:00:00` по пекинскому времени.

## Публичные серверы штампов времени

Можно напрямую использовать следующие публичные сервисы — корневые сертификаты уже включены в установщик сертификатов:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

Формат адреса: `http://<адрес сервера>/<yyyy-MM-ddTHH:mm:ss>`; если время не указано, используется текущее время сервера.

## Краткое описание возможностей

Покупка сертификата подписи кода обходится дорого, к тому же в июле 2019 года Microsoft приостановила выдачу EV-сертификатов с перекрёстной подписью от удостоверяющих центров; выданные ранее EV-сертификаты с перекрёстной подписью по-прежнему позволяют подписывать драйверы напрямую.

FakeSign с помощью собственного сервера штампов времени задаёт произвольное время подписи, чтобы штамп времени попадал в период действия сертификата, и таким образом проходит аутентификацию подписи драйвера.

- Поддержка двух протоколов: RFC 3161 (`/tr`) и Authenticode (`/t`)
- Поддержка дайджестов SHA-1, SHA-256, SHA-384, SHA-512, SM3 и ключей RSA, ECC, SM2
- Поддержка развёртывания на Cloudflare Workers, в локальной службе Windows и в Docker

## Процесс подписи драйвера

1. Измените `DriverVer` в `.inf` на дату в пределах срока действия сертификата, например `DriverVer = 01/01/2015,1.0.1.0`.
2. Подпишите файлы SYS и DLL описанным выше способом; время подписи должно быть не раньше `DriverVer`.
3. Переведите системное время на значение не раньше `DriverVer`.
4. Создайте CAT с помощью `inf2cat`:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. Подпишите CAT; время подписи должно быть не раньше времени создания CAT:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> Порядок времени: `время DriverVer` ≤ `время подписи SYS/DLL` ≤ `время создания CAT` ≤ `время подписи CAT`. Дополнительные параметры платформ и способ отключения обязательной проверки подписи драйверов см. в [документации по подписи драйверов](../docs/ru/guide/driver-signing.md).

## Собственный сервер штампов времени

В большинстве случаев достаточно пользоваться публичным сервером штампов времени. Если требуются собственные сертификаты или частное развёртывание, выберите один из способов:

- **Cloudflare Workers (рекомендуется)**: настройте `TSA_CERT`, `TSA_KEYS` (рекомендуется использовать `wrangler secret`), `TSA_TYPE` и `TSA_FAKE` в `TSWorker/wrangler.toml`, затем выполните `cd TSWorker && npm install && npm run deploy`.
- **Локальная служба Windows**: поместите `TSA.crt` и `TSA.key` в один каталог с `TimeStamping.exe`, при необходимости измените `config.json`, запустите от имени администратора.
- **Docker**: поместите сертификат в `DockerUI/app/`, выполните `docker build -t tsa-server ./DockerUI`, затем `docker run --rm -p 80:80 tsa-server`.

Сертификат для штампов времени можно заказать в [Публичном тестовом корневом центре Пикачу](https://testca.524228.xyz/) или выпустить самостоятельно по [руководству по XCA](https://code.52pika.cn/index.php/archives/330/). Сертификат должен содержать расширенное назначение ключа «Штамп времени», а также действующие адреса CRL или OCSP; сервер должен поддерживать SHA-1 и SHA-256.

Подробнее см. в [документации по развёртыванию собственного сервиса](../docs/ru/guide/deploy-tsa.md).

## Сборка из исходного кода

- **TSWorker**: выполните `cd TSWorker && npm install && npm run deploy`
- **TimeTool**: требуются Visual Studio 2019 или новее и .NET Framework 4.8; выполните `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**: установите Detours, откройте `SignTool/HookSigntool.sln` в Visual Studio и соберите; настройка описана в [SignTool/README.md](../SignTool/README.md)
- **Документационный сайт**: выполните `cd docs && npm install && npm run dev`

Готовые сборки: [установщик сертификатов](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [инструмент подписи TrustAsia](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [сервер штампов времени](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [комплексный пакет «два в одном»](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## Помощь и поддержка

- [Онлайн-документация](https://fakesign.pages.dev) · [Документация на русском](../docs/ru/guide/introduction.md) · [Статья автора](https://code.52pika.cn/index.php/archives/277/)
- Сообщить о проблеме или предложении: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## Лицензия

Проект распространяется по лицензии [MIT](../LICENSE).

## Материалы и благодарности

- [Библиотека подписи штампов времени и локальный демонстрационный сервер](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [Модифицированная версия инструмента цифровой подписи Asia Trust](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Краткое резюме об аутентификации подписи драйверов Windows](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [Подделка и использование цифровых сертификатов](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## Отказ от ответственности

Проект предназначен только для исследований в области сетевой безопасности, обучения и отладки драйверов; строго запрещено использовать его в любых незаконных или запрещённых целях. Полные условия см. в [Отказе от ответственности](../Argument/Disclaimer-English.MD).
