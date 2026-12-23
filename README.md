<div align="center">
  <img src="Pictures/20241114143520.png" width="640" alt="FakeSign" />

  <p><em>基于自建时间戳服务（TSA）的 Windows 驱动伪签名工具集</em></p>
  <p>配合 EV 交叉签名证书，通过自定义签名时间完成驱动签名认证</p>

<a href="LICENSE"><img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF-MIT-blue.svg" alt="开源许可" /></a>
<img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20Cloudflare%20Workers-lightgrey.svg" alt="支持平台" />
<a href="https://github.com/PIKACHUIM/FakeSign/stargazers"><img src="https://img.shields.io/github/stars/PIKACHUIM/FakeSign?label=%E6%A0%87%E6%98%9F&color=%23ED8936&logo=github" alt="标星" /></a>

📖 [在线文档](https://fakesign.pages.dev) · 🔑 [申请时间戳证书](https://testca.524228.xyz/) · ⚠️ [免责声明](Argument/Disclaimer-Chinese.MD)

</div>

<div align="center">

简体中文 | [繁體中文](readmes/README_zh-TW.md) | [English](readmes/README_en.md) | [日本語](readmes/README_ja.md) | [한국어](readmes/README_ko.md) | [Français](readmes/README_fr.md)

[Deutsch](readmes/README_de.md) | [Español](readmes/README_es.md) | [Português](readmes/README_pt.md) | [Italiano](readmes/README_it.md) | [Русский](readmes/README_ru.md) | [العربية](readmes/README_ar.md)

</div>

---

> [!WARNING]
> 本项目仅供网络安全技术研究、学习和驱动开发调试使用，严禁用于任何违法违规用途。

## 快速开始

1. 运行[证书安装工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe)信任根证书，管理员权限下可加 `/VERYSILENT` 静默安装。
2. 准备带交叉签名的 EV 代码签名证书（本项目不提供任何证书）。

选择以下任一方式签名：

### 使用亚洲诚信签名工具（默认）

解压[亚洲诚信签名工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip)，修改 `hook.ini` 中的 `TimeStamp` 与 `ServerURL`，在 `DSignTool.exe` 中选择「定义的时间戳」后以驱动模式签名。

<details>
<summary>命令行签名（signtool）</summary>

使用 `signtool` 签名（RFC 3161，推荐）：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T00:00:00" /td sha256 /v driver.sys
```

旧系统可改用 SHA-1 的 Authenticode 时间戳：

```cmd
signtool sign /f cert.pfx /p password ^
  /t "http://timers.524228.xyz/2015-01-01T00:00:00" /v driver.sys
```

</details>

驱动文件还需生成并签名 CAT，见[驱动签名流程](#驱动签名流程)。

> 时间戳地址与 `hook.ini` 中的时间均为 UTC，例如 `2015-01-01T00:00:00` 对应北京时间 `2015-01-01 08:00:00`。

## 公共时间戳服务

可直接使用以下公共服务，根证书已包含在证书安装工具中：

- `http://timers.dns.navy/`
- `http://timers.524228.xyz/`

地址格式：`http://<服务器地址>/<yyyy-MM-ddTHH:mm:ss>`，省略时间则使用服务器当前时间。

## 功能简介

购买代码签名证书成本较高，且微软已于 2019 年 7 月暂停 EV 交叉签名证书 CA 的签发；此前签发的 EV 交叉签名证书仍可直接签署驱动。

FakeSign 通过自建时间戳服务指定任意签名时间，使时间戳落在证书有效期内，从而完成驱动签名认证。

- 支持 RFC 3161（`/tr`）与 Authenticode（`/t`）双协议
- 支持 SHA-1、SHA-256、SHA-384、SHA-512、SM3 摘要与 RSA、ECC、SM2 密钥
- 支持 Cloudflare Workers、Windows 本地服务与 Docker 部署

## 驱动签名流程

1. 修改 `.inf` 中的 `DriverVer` 到证书有效期内，例如 `DriverVer = 01/01/2015,1.0.1.0`。
2. 按上述方式签名 SYS 与 DLL 文件，签名时间不早于 `DriverVer`。
3. 将系统时间调整到不早于 `DriverVer` 的时间。
4. 使用 `inf2cat` 生成 CAT：

```cmd
inf2cat /v /os:Vista_X86,Vista_X64,7_X86,7_X64,8_X86,8_X64,6_3_X86,6_3_X64,10_X86,10_X64 /driver:.
```

5. 签名 CAT，签名时间不早于 CAT 创建时间：

```cmd
signtool sign /f cert.pfx /p password /fd sha256 ^
  /tr "http://timers.524228.xyz/2015-01-01T01:00:00" /td sha256 /v driver.cat
```

> 时间顺序：`DriverVer 时间` ≤ `SYS/DLL 签名时间` ≤ `CAT 创建时间` ≤ `CAT 签名时间`。更多平台参数与禁用驱动强制签名的方法见[驱动签名文档](docs/zh/guide/driver-signing.md)。

## 自建时间戳服务

一般情况下直接使用公共时间戳服务即可。需要自定义证书或私有部署时，可选择以下方式：

- **Cloudflare Workers（推荐）**：在 `TSWorker/wrangler.toml` 中配置 `TSA_CERT`、`TSA_KEYS`（建议使用 `wrangler secret`）、`TSA_TYPE` 与 `TSA_FAKE`，然后执行 `cd TSWorker && npm install && npm run deploy`。
- **Windows 本地服务**：将 `TSA.crt` 与 `TSA.key` 放到 `TimeStamping.exe` 同目录，按需修改 `config.json`，以管理员权限运行。
- **Docker**：将证书放入 `DockerUI/app/`，执行 `docker build -t tsa-server ./DockerUI`，再运行 `docker run --rm -p 80:80 tsa-server`。

时间戳证书可在[皮卡丘公共服务测试根证书](https://testca.524228.xyz/)申请，或参考 [XCA 教程](https://code.52pika.cn/index.php/archives/330/)自行签发。证书需包含时间戳增强型密钥用法，配置有效的吊销列表或在线证书状态查询地址，服务需同时支持 SHA-1 与 SHA-256。

详细说明见[自建服务文档](docs/zh/guide/deploy-tsa.md)。

## 从源码构建

- **TSWorker**：执行 `cd TSWorker && npm install && npm run deploy`
- **TimeTool**：需要 Visual Studio 2019 及以上版本与 .NET Framework 4.8，执行 `msbuild TimeStamping.sln /p:Configuration=Release`
- **SignTool**：安装 Detours 后使用 Visual Studio 打开 `SignTool/HookSigntool.sln` 编译，配置见 [SignTool/README.md](SignTool/README.md)
- **文档站**：执行 `cd docs && npm install && npm run dev`

预编译下载：[证书安装工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/PikachuTestCert.exe) · [亚洲诚信签名工具](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampClient.zip) · [时间戳服务](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampServer.zip) · [二合一整合包](https://github.com/PIKACHUIM/FakeSign/releases/download/1.0/TimestampAllin1.zip)

## 帮助支持

- [在线文档](https://fakesign.pages.dev) · [中文文档](docs/zh/guide/introduction.md) · [作者文章](https://code.52pika.cn/index.php/archives/277/)
- 提交问题或建议：[Issues](https://github.com/PIKACHUIM/FakeSign/issues)

## 开源许可

本项目基于 [MIT](LICENSE) 许可证开源。

## 参考与致谢

- [时间戳签名库以及本地演示服务器](https://www.52pojie.cn/thread-908684-1-1.html) — JemmyloveJenny，吾爱破解
- [亚洲诚信数字签名工具修改版](https://www.52pojie.cn/thread-1027420-1-1.html) — JemmyloveJenny，吾爱破解
- [关于 Windows 驱动签名认证的大致总结](https://www.bilibili.com/read/cv17812616) — ANY_LNK，BiliBili
- [数字证书伪造与利用](https://www.bilibili.com/read/cv9802857/) — MIAIONE，BiliBili
- [DriverSigner](https://github.com/ArcticLampyrid/DriverSigner) — ArcticLampyrid

## 免责声明

本项目仅供网络安全技术研究、学习和驱动开发调试使用，严禁用于任何违法违规用途。完整条款见[免责声明](Argument/Disclaimer-Chinese.MD)。
