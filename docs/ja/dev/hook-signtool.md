# HookSigntool

## 仕組み

HookSigntool は signtool のタイムスタンプ URL をフックし、カスタム TSA サーバーのアドレスに置き換えます。

## 設定

`SignTool/hook.ini` を編集します：

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

## ビルド

Visual Studio でプロジェクト `SignTool/HookSigntool.sln` を開き、x64/Release を選択してコンパイルします。
