---
layout: home
hero:
  name: FakeSign
  text: タイムスタンプによるドライバー署名
  tagline: 自前のタイムスタンプサーバーで Windows ドライバー署名を実現
  actions:
    - theme: brand
      text: クイックスタート
      link: /ja/guide/quick-start
    - theme: alt
      text: 技術原理
      link: /ja/guide/principles
    - theme: alt
      text: GitHub
      link: https://github.com/PIKACHUIM/FakeSign

features:
  - icon: 🕐
    title: タイムスタンプ偽造
    details: 署名時刻をカスタマイズできる自前の RFC 3161 / Authenticode タイムスタンプサービス
  - icon: 🔐
    title: マルチアルゴリズム対応
    details: RSA / ECC / SM2 鍵と SHA-1 / SHA-256 / SHA-384 / SHA-512 / SM3 に対応
  - icon: ☁️
    title: エッジデプロイ
    details: Cloudflare Workers ベースで、世界的に低遅延・コールドスタートなし
  - icon: 🛡️
    title: ドライバー署名
    details: Windows カーネルドライバーの署名に対応し、セキュアブートと互換
---
