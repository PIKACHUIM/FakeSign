---
layout: home
hero:
  name: FakeSign
  text: 타임스탬프 기반 드라이버 서명
  tagline: 자체 구축 타임스탬프 서버로 Windows 드라이버 서명 인증 구현
  actions:
    - theme: brand
      text: 빠른 시작
      link: /ko/guide/quick-start
    - theme: alt
      text: 기술 원리
      link: /ko/guide/principles
    - theme: alt
      text: GitHub
      link: https://github.com/PIKACHUIM/FakeSign

features:
  - icon: 🕐
    title: 타임스탬프 위조
    details: 자체 구축 RFC 3161 / Authenticode 타임스탬프 서비스, 사용자 지정 서명 시간 지원
  - icon: 🔐
    title: 다중 알고리즘 지원
    details: RSA / ECC / SM2 키와 SHA-1 / SHA-256 / SHA-384 / SHA-512 / SM3 다이제스트 지원
  - icon: ☁️
    title: 엣지 배포
    details: Cloudflare Workers 기반, 전 세계 저지연 및 제로 콜드 스타트
  - icon: 🛡️
    title: 드라이버 서명
    details: Secure Boot와 호환되는 Windows 커널 드라이버 서명 지원
---
