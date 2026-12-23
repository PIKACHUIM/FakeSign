<div align="center">
  <img src="../Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>自前のタイムスタンプサービス（TSA）を利用した Windows ドライバー署名ツールキット</em></p>
  <p>EV クロス署名証明書と組み合わせ、署名時刻を自由に指定してドライバー署名の認証を実現</p>

<a href="../LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="オープンソースライセンス" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="対応プラットフォーム" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="スター" /></a>

📖 [オンラインドキュメント](https://fakesign.pages.dev) · 🔑 [タイムスタンプ証明書を申請](https://testca.524228.xyz/) · ⚠️ [免責事項](../Argument/Disclaimer-English.MD)

</div>

<div align="center">

[简体中文](../README.md) | [繁體中文](README_zh-TW.md) | [English](README_en.md) | 日本語 | [한국어](README_ko.md) | [Français](README_fr.md)

[Deutsch](README_de.md) | [Español](README_es.md) | [Português](README_pt.md) | [Italiano](README_it.md) | [Русский](README_ru.md) | [العربية](README_ar.md)

</div>

---

> [!WARNING]
> 本プロジェクトはネットワークセキュリティ技術の調査・学習、およびドライバー開発・デバッグにのみ使用してください。いかなる違法・不正行為にも使用してはなりません。

## クイックスタート

1. [証明書インストールツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) を実行してルート証明書を信頼します。管理者権限で `/VERYSILENT` を付けるとサイレントインストールができます。
2. クロス署名された EV コード署名証明書を用意します（本プロジェクトはいかなる証明書も提供しません）。

以下のいずれかの方法で署名します：

### TrustAsia 署名ツールの使用（デフォルト）

[TrustAsia 署名ツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) を解凍し、`hook.ini` の `TimeStamp` と `ServerURL` を編集してから、`DSignTool.exe` で「定義済みタイムスタンプ」を選択し、ドライバーモードで署名します。

<details>
<summary>コマンドライン署名（signtool）</summary>

`signtool` で署名します（RFC 3161 を推奨）：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

旧システムでは SHA-1 の Authenticode タイムスタンプを利用できます：

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

ドライバーファイルは CAT を生成して署名する必要もあります。[ドライバー署名の手順](#ドライバー署名の手順)を参照してください。

> タイムスタンプアドレスと `hook.ini` 内の時刻はすべて UTC です。たとえば `2015-01-01T00:00:00` は北京時間の `2015-01-01 08:00:00` に相当します。

## 公開タイムスタンプサービス

以下の公開サービスをそのまま利用できます。ルート証明書は証明書インストールツールに含まれています：

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

アドレス形式：`http://<サーバーアドレス>/<yyyy-MM-ddTHH:mm:ss>`。時刻を省略するとサーバーの現在時刻が使用されます。

## 機能概要

コード署名証明書の購入はコストが高く、マイクロソフトは 2019 年 7 月に EV クロス署名証明書 CA の新規発行を停止しました。それ以前に発行された EV クロス署名証明書は、引き続きドライバーを直接署名できます。

FakeSign は自前のタイムスタンプサービスで任意の署名時刻を指定し、タイムスタンプを証明書の有効期間内に収めることで、ドライバー署名の認証を実現します。

- RFC 3161（`/tr`）と Authenticode（`/t`）の両プロトコルに対応
- SHA-1、SHA-256、SHA-384、SHA-512、SM3 ダイジェストと RSA、ECC、SM2 鍵に対応
- Cloudflare Workers、Windows ローカルサービス、Docker でのデプロイに対応

## ドライバー署名の手順

1. `.inf` の `DriverVer` を証明書の有効期間内に変更します。例：`DriverVer = 01/01/2015,1.0.1.0`。
2. 上記の方法で SYS と DLL ファイルに署名します。署名時刻は `DriverVer` より早くしてはいけません。
3. システム時刻を `DriverVer` 以降の時刻に調整します。
4. `inf2cat` で CAT を生成します：

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. CAT に署名します。署名時刻は CAT の作成時刻より早くしてはいけません：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> 時刻の順序：`DriverVer の時刻` ≤ `SYS/DLL の署名時刻` ≤ `CAT の作成時刻` ≤ `CAT の署名時刻`。その他のプラットフォームパラメータやドライバー署名の強制を無効にする方法は[ドライバー署名ドキュメント](../docs/ja/guide/driver-signing.md)を参照してください。

## 自前のタイムスタンプサービスの構築

通常は公開タイムスタンプサービスをそのまま利用するだけで十分です。証明書をカスタマイズしたい場合やプライベートにデプロイしたい場合は、以下の方法を選択できます：

- **Cloudflare Workers（推奨）**：`TSWorker/wrangler.toml` で `TSA_CERT`、`TSA_KEYS`（`wrangler secret` の使用を推奨）、`TSA_TYPE`、`TSA_FAKE` を設定し、`cd TSWorker && npm install && npm run deploy` を実行します。
- **Windows ローカルサービス**：`TSA.crt` と `TSA.key` を `TimeStamping.exe` と同じディレクトリに置き、必要に応じて `config.json` を編集し、管理者権限で実行します。
- **Docker**：証明書を `DockerUI/app/` に置き、`docker build -t tsa-server ./DockerUI` を実行してから `docker run --rm -p 80:80 tsa-server` を実行します。

タイムスタンプ証明書は[ピカチュウ公共サービス試験用ルート証明書](https://testca.524228.xyz/)で申請するか、[XCA チュートリアル](https://code.52pika.cn/index.php/archives/330/)を参考に自前で発行できます。証明書にはタイムスタンプ拡張鍵用途（EKU）を含め、有効な CRL または OCSP アドレスを設定する必要があり、サービスは SHA-1 と SHA-256 の両方に対応している必要があります。

詳細は[自前サービスドキュメント](../docs/ja/guide/deploy-tsa.md)を参照してください。

## ソースからビルド

- **TSWorker**：`cd TSWorker && npm install && npm run deploy` を実行
- **TimeTool**：Visual Studio 2019 以上と .NET Framework 4.8 が必要。`msbuild TimeStamping.sln /p:Configuration=Release` を実行
- **SignTool**：Detours をインストールした後、Visual Studio で `SignTool/HookSigntool.sln` を開いてコンパイル。設定は [SignTool/README.md](../SignTool/README.md) を参照
- **ドキュメントサイト**：`cd docs && npm install && npm run dev` を実行

ビルド済みダウンロード：[証明書インストールツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [TrustAsia 署名ツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [タイムスタンプサービス](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [2-in-1 統合パッケージ](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## ヘルプ・サポート

- [オンラインドキュメント](https://fakesign.pages.dev) · [日本語ドキュメント](../docs/ja/guide/introduction.md) · [作者の記事](https://code.52pika.cn/index.php/archives/277/)
- 問題や提案の報告：[Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## オープンソースライセンス

本プロジェクトは [MIT](../LICENSE) ライセンスでオープンソース化されています。

## 参考・謝辞

- [タイムスタンプ署名ライブラリとローカルデモサーバー](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny、吾愛破解
- [アジア信誠デジタル署名ツール改変版](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny、吾愛破解
- [Windows ドライバー署名認証の概要まとめ](https://www.bilibili.com/read/cv17812616) — ANY_LNK、BiliBili
- [デジタル証明書の偽造と悪用](https://www.bilibili.com/read/cv9802857/) — MIAIONE、BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## 免責事項

本プロジェクトはネットワークセキュリティ技術の調査・学習、およびドライバー開発・デバッグにのみ使用してください。いかなる違法・不正行為にも使用してはなりません。完全な条項は[免責事項](../Argument/Disclaimer-English.MD)を参照してください。
