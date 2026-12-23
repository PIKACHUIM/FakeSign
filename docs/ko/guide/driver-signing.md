# 드라이버 서명

## 전체 드라이버 서명 절차

### 1. INF 파일 수정

`DriverVer` 날짜를 서명 인증서의 유효기간 내로 설정합니다:

```inf
DriverVer = 01/01/2015,1.0.1.0
```

### 2. SYS/DLL 파일 서명

서명 시간은 **DriverVer 시간 이상**이어야 합니다:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T08:00:00" /td sha256 ^
  driver.sys
```

### 3. 시스템 시간 설정

```cmd
date 2015/01/01 && time 08:00:00
```

### 4. CAT 파일 생성

[Windows 드라이버 키트(WDK)](https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk)가 필요합니다.

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

### 5. CAT 파일 서명

서명 시간은 **CAT 생성 시간 이상**이어야 합니다:

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T09:00:00" /td sha256 ^
  driver.cat
```

## 드라이버 서명 강제 비활성화

### Secure Boot 사용 시 (Win10 1607+)

- EFIGuard 또는 유사 도구 사용
- 고급 옵션으로 부팅 → 드라이버 서명 강제 비활성화

### Secure Boot 미사용 시

```cmd
bcdedit /set testsigning on
bcdedit /set nointegritychecks on
```
