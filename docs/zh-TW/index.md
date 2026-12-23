---
layout: home
hero:
  name: FakeSign
  text: 自建時間戳驅動簽名
  tagline: 利用偽造時間戳實現 Windows 驅動程式簽名驗證
  actions:
    - theme: brand
      text: 快速開始
      link: /zh-TW/guide/quick-start
    - theme: alt
      text: 技術原理
      link: /zh-TW/guide/principles
    - theme: alt
      text: GitHub
      link: https://github.com/PIKACHUIM/FakeSign

features:
  - icon: 🕐
    title: 時間戳偽造
    details: 自建 RFC 3161 / Authenticode 時間戳服務，支援自訂簽名時間
  - icon: 🔐
    title: 多演算法支援
    details: 支援 RSA / ECC / SM2 金鑰，SHA-1 / SHA-256 / SHA-384 / SHA-512 / SM3 摘要
  - icon: ☁️
    title: 邊緣部署
    details: 基於 Cloudflare Workers，全球低延遲，零冷啟動
  - icon: 🛡️
    title: 驅動簽名
    details: 支援 Windows 核心驅動程式簽名，相容於安全開機
---
