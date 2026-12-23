# HookSigntool

## 原理

HookSigntool 透過 Hook Windows signtool 的時間戳請求 URL，將其替換為自建時間戳伺服器位址，從而實現自訂時間戳簽名。

## 設定方式

### 方式一：修改 hook.ini（推薦）

編輯 `SignTool/hook.ini`：

```ini
[TimeStamp]
TimeStamp=2015-01-01T00:00:00
ServerURL=http://timers.524228.xyz/
```

### 方式二：修改原始碼

編輯 `SignTool/main.cpp` 中的 `ReplaceTimeStamp` 函式，可調整時間戳 URL 的組合方式（預設會將 `hook.ini` 讀取的 `ServerURL` 與 `TimeStamp` 串接後取代原本的時間戳網址）。

## 編譯

- 使用 Visual Studio 開啟 `SignTool/HookSigntool.sln`
- 選擇 x64 / Release 組態
- 編譯輸出到 `bin/Release/`
