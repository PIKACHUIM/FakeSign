# 빠른 시작

## 사전 준비

1. Windows (7/8/10/11)
2. 교차 서명된 EV 코드 서명 인증서(이 프로젝트는 **인증서를 제공하지 않습니다**)
3. [인증서 신뢰 설치 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## 1단계: 신뢰 인증서 설치

[인증서 신뢰 설치 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)를 다운로드하여 실행합니다.

자동 설치:
```cmd
PikachuTestCert.exe /VERYSILENT   # 완전 자동(관리자 권한 필요)
PikachuTestCert.exe /SILENT       # 확인 대화상자만 숨김
```

## 2단계: 파일 서명

### TrustAsia 서명 도구 사용(기본)

[TrustAsia 서명 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)를 다운로드하고 `hook.ini`를 설정합니다:

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>명령줄 서명(signtool)</summary>

`signtool`로 서명합니다(RFC 3161, 권장):

**RFC 3161 (SHA-256):**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode (SHA-1):**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## 타임스탬프 URL 형식

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- 시간을 생략하면 현재 실제 시간 사용
- 시간 형식은 UTC

## 주의 사항

::: warning 서명 시간 순서
드라이버 버전 시간 ≤ sys/dll 서명 시간 ≤ CAT 생성 시간 ≤ CAT 서명 시간
:::
