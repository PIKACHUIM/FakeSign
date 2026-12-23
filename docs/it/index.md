---
layout: home
hero:
  name: FakeSign
  text: Firma dei driver tramite timestamp
  tagline: Realizza l'autenticazione della firma dei driver Windows tramite server timestamp auto-ospitati
  actions:
    - theme: brand
      text: Avvio rapido
      link: /it/guide/quick-start
    - theme: alt
      text: Principi
      link: /it/guide/principles
    - theme: alt
      text: GitHub
      link: https://github.com/PIKACHUIM/FakeSign

features:
  - icon: 🕐
    title: Falsificazione del timestamp
    details: Servizio timestamp RFC 3161 / Authenticode auto-ospitato con orario di firma personalizzato
  - icon: 🔐
    title: Supporto multi-algoritmo
    details: Supporta chiavi RSA / ECC / SM2 con digest SHA-1 / SHA-256 / SHA-384 / SHA-512 / SM3
  - icon: ☁️
    title: Deployment edge
    details: Basato su Cloudflare Workers, bassa latenza globale e zero cold start
  - icon: 🛡️
    title: Firma dei driver
    details: Firma dei driver del kernel Windows compatibile con Secure Boot
---
