# Быстрый старт

## Предварительные требования

1. Windows (7/8/10/11)
2. EV-сертификат подписи кода с перекрёстной подписью (проект **не предоставляет сертификаты**)
3. [Установщик доверенных сертификатов](https://github.com/PIKACHUIM/FakeSign/raw/refs/heads/main/Releases/PikachuTestCert.exe)

## Шаг 1: Установите доверенный сертификат

Скачайте и запустите [установщик доверенных сертификатов](https://github.com/PIKACHUIM/FakeSign/raw/refs/heads/main/Releases/PikachuTestCert.exe).

Тихая установка:
```cmd
PikachuTestCert.exe /VERYSILENT   # Полностью тихо (требуются права администратора)
PikachuTestCert.exe /SILENT       # Скрыть только подтверждение
```

## Шаг 2: Подпишите файлы

### С помощью signtool

**RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

## Формат URL штампа времени

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- Если время не указано, используется текущее реальное время
- Время задаётся в UTC

## Важные замечания

::: warning Порядок времени подписи
Время версии драйвера ≤ время подписи sys/dll ≤ время создания CAT ≤ время подписи CAT
:::
