<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>자체 구축 타임스탬프 서비스(TSA) 기반 Windows 드라이버 위조 서명 도구 모음</em></p>
  <p>EV 교차 서명 인증서와 함께 사용자 지정 서명 시간을 적용하여 드라이버 서명 인증 통과</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="오픈소스 라이선스" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="지원 플랫폼" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="별표" /></a>

📖 [온라인 문서](https://fakesign.pages.dev) · 🔑 [타임스탬프 인증서 신청](https://testca.524228.xyz/) · ⚠️ [면책 조항](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | [日本語](README_ja.md) | 한국어 | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> 이 프로젝트는 사이버 보안 기술 연구, 학습 및 드라이버 개발 디버깅 용도로만 사용해야 하며, 어떠한 불법적이거나 규정 위반 목적으로도 사용을 엄격히 금지합니다.

## 빠른 시작

1. [인증서 설치 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)를 실행하여 루트 인증서를 신뢰하도록 설정합니다. 관리자 권한으로 `/VERYSILENT`를 추가하면 자동(무음) 설치가 가능합니다.
2. 교차 서명된 EV 코드 서명 인증서를 준비합니다(이 프로젝트는 인증서를 제공하지 않습니다).

아래 두 가지 서명 방법 중 하나를 선택합니다:

### TrustAsia 서명 도구 사용(기본)

[TrustAsia 서명 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)의 압축을 풀고 `hook.ini`의 `TimeStamp`와 `ServerURL`을 수정한 뒤, `DSignTool.exe`에서 「지정된 타임스탬프」를 선택하고 드라이버 모드로 서명합니다.

<details>
<summary>명령줄 서명(signtool)</summary>

`signtool`로 서명합니다(RFC 3161, 권장):

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

구형 시스템에서는 SHA-1 Authenticode 타임스탬프를 대신 사용할 수 있습니다:

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

드라이버 파일은 CAT 파일도 생성하고 서명해야 합니다. [드라이버 서명 절차](#드라이버-서명-절차)를 참고하세요.

> 타임스탬프 주소와 `hook.ini`의 시간은 모두 UTC입니다. 예를 들어 `2015-01-01T00:00:00`은 베이징 시간 `2015-01-01 08:00:00`에 해당합니다.

## 공용 타임스탬프 서비스

아래 공용 서비스를 바로 사용할 수 있으며, 해당 루트 인증서는 인증서 설치 도구에 포함되어 있습니다:

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

주소 형식: `http://<server>/<yyyy-MM-ddTHH:mm:ss>`, 시간을 생략하면 서버의 현재 시간을 사용합니다.

## 기능 개요

코드 서명 인증서 구매 비용은 높으며, 마이크로소프트는 2019년 7월에 EV 교차 서명 인증서 CA의 발급을 중단했습니다. 그 이전에 발급된 EV 교차 서명 인증서는 여전히 드라이버에 직접 서명할 수 있습니다.

FakeSign은 자체 구축 타임스탬프 서비스로 임의의 서명 시간을 지정하여 타임스탬프가 인증서 유효기간 내에 위치하도록 함으로써 드라이버 서명 인증을 완료합니다.

- RFC 3161(`/tr`) 및 Authenticode(`/t`) 두 프로토콜 지원
- SHA-1, SHA-256, SHA-384, SHA-512, SM3 다이제스트와 RSA, ECC, SM2 키 지원
- Cloudflare Workers, Windows 로컬 서비스 및 Docker 배포 지원

## 드라이버 서명 절차

1. `.inf` 파일의 `DriverVer`를 인증서 유효기간 내로 수정합니다. 예: `DriverVer = 01/01/2015,1.0.1.0`.
2. 위 방법으로 SYS와 DLL 파일을 서명하며, 서명 시간은 `DriverVer`보다 이르지 않아야 합니다.
3. 시스템 시간을 `DriverVer`보다 이르지 않은 시간으로 조정합니다.
4. `inf2cat`로 CAT 파일을 생성합니다:

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. CAT 파일을 서명하며, 서명 시간은 CAT 생성 시간보다 이르지 않아야 합니다:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> 시간 순서: `DriverVer 시간` ≤ `SYS/DLL 서명 시간` ≤ `CAT 생성 시간` ≤ `CAT 서명 시간`. 더 많은 플랫폼 인자와 드라이버 서명 강제 비활성화 방법은 [드라이버 서명 문서](../docs/ko/guide/driver-signing.md)를 참고하세요.

## 자체 타임스탬프 서비스 구축

일반적으로는 공용 타임스탬프 서비스를 바로 사용하면 됩니다. 사용자 지정 인증서나 사설 배포가 필요한 경우 다음 방법 중 선택할 수 있습니다:

- **Cloudflare Workers(권장)**: `TSWorker/wrangler.toml`에서 `TSA_CERT`, `TSA_KEYS`(`wrangler secret` 사용 권장), `TSA_TYPE`, `TSA_FAKE`를 설정한 뒤 `cd TSWorker && npm install && npm run deploy`를 실행합니다.
- **Windows 로컬 서비스**: `TSA.crt`와 `TSA.key`를 `TimeStamping.exe`와 같은 디렉터리에 두고, 필요에 따라 `config.json`을 수정한 뒤 관리자 권한으로 실행합니다.
- **Docker**: 인증서를 `DockerUI/app/`에 넣고 `docker build -t tsa-server ./DockerUI`를 실행한 뒤 `docker run --rm -p 80:80 tsa-server`를 실행합니다.

타임스탬프 인증서는 [피카츄 공용 서비스 테스트 루트 인증서](https://testca.524228.xyz/)에서 신청하거나 [XCA 튜토리얼](https://code.52pika.cn/index.php/archives/330/)을 참고하여 직접 발급할 수 있습니다. 인증서에는 타임스탬프 확장 키 사용(EKU)이 포함되어야 하고, 유효한 CRL 또는 온라인 인증서 상태 조회(OCSP) 주소가 설정되어야 하며, 서비스는 SHA-1과 SHA-256을 모두 지원해야 합니다.

자세한 설명은 [자체 구축 서비스 문서](../docs/ko/guide/deploy-tsa.md)를 참고하세요.

## 소스에서 빌드

- **TSWorker**: `cd TSWorker && npm install && npm run deploy` 실행
- **TimeTool**: Visual Studio 2019 이상 및 .NET Framework 4.8 필요, `msbuild TimeStamping.sln /p:Configuration=Release` 실행
- **SignTool**: Detours 설치 후 Visual Studio로 `SignTool/HookSigntool.sln`을 열어 컴파일, 설정은 [SignTool/README.md](../SignTool/README.md) 참고
- **문서 사이트**: `cd docs && npm install && npm run dev` 실행

미리 컴파일된 다운로드: [인증서 설치 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [TrustAsia 서명 도구](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [타임스탬프 서비스](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [올인원 통합 패키지](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## 도움 및 지원

- [온라인 문서](https://fakesign.pages.dev) · [한국어 문서](../docs/ko/guide/introduction.md) · [작성자 글](https://code.52pika.cn/index.php/archives/277/)
- 문제 또는 제안 제출: [Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## 오픈소스 라이선스

이 프로젝트는 [MIT](../LICENSE) 라이선스로 오픈소스입니다.

## 참고 및 감사

- [타임스탬프 서명 라이브러리 및 로컬 데모 서버](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny, 52pojie
- [아시아신용(亚洲诚信) 디지털 서명 도구 수정 버전](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny, 52pojie
- [Windows 드라이버 서명 인증에 관한 간략 정리](https://www.bilibili.com/read/cv17812616) — ANY_LNK, BiliBili
- [디지털 인증서 위조와 악용](https://www.bilibili.com/read/cv9802857/) — MIAIONE, BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## 면책 조항

이 프로젝트는 사이버 보안 기술 연구, 학습 및 드라이버 개발 디버깅 용도로만 사용해야 하며, 어떠한 불법적이거나 규정 위반 목적으로도 사용을 엄격히 금지합니다. 전체 약관은 [면책 조항](../Argument/Disclaimer-English.MD)을 참고하세요.
