# クイックスタート

## 前提条件

1. Windows（7/8/10/11）
2. クロス署名された EV コード署名証明書（本プロジェクトは**証明書を一切提供しません**）
3. [証明書信頼インストールツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)

## ステップ 1：信頼証明書のインストール

[証明書信頼インストールツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)をダウンロードして実行します。

サイレントインストール：
```cmd
PikachuTestCert.exe /VERYSILENT   # 完全サイレント（管理者権限が必要）
PikachuTestCert.exe /SILENT       # 確認ダイアログのみ非表示
```

## ステップ 2：ファイルへの署名

### TrustAsia 署名ツールの使用（デフォルト）

[TrustAsia 署名ツール](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) をダウンロードし、`hook.ini` を設定します：

```ini
[TimeStamp]
TimeStamp=2015-01-01T08:00:00
ServerURL=http://timers.524228.xyz/
```

<details>
<summary>コマンドライン署名（signtool）</summary>

`signtool` で署名します（RFC 3161 を推奨）：

**RFC 3161（SHA-256）：**
```cmd
signtool sign /f cert.pfx /p password /fd sha256 /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 file.sys
```

**Authenticode（SHA-1）：**
```cmd
signtool sign /f cert.pfx /p password /t "http://timers.524228.xyz/2015-01-01T00:00:00" file.sys
```

</details>

## タイムスタンプ URL の形式

```
http://<server>/<yyyy-MM-ddTHH:mm:ss>
```

- 日時を省略すると現在の実時刻が使用されます
- 時刻の形式は UTC です

## 注意事項

::: warning 署名時刻の順序
ドライバーバージョンの時刻 ≤ sys/dll の署名時刻 ≤ CAT の作成時刻 ≤ CAT の署名時刻
:::
