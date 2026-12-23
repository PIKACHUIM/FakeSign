# HookSigntool

## 작동 원리

HookSigntool은 Windows signtool의 타임스탬프 요청 URL을 후킹하여 자체 구축 타임스탬프 서버 주소로 바꿔치기합니다. 이를 통해 사용자 지정 시간으로 타임스탬프 서명을 수행합니다.

## 설정

`SignTool/hook.ini`를 편집합니다:

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## 빌드

Visual Studio에서 `SignTool/HookSigntool.sln` 프로젝트를 열고 x64/Release 구성을 선택한 뒤 컴파일합니다.
