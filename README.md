# 采编台 · Crawl Desk

把一个**公开网页**拆成八类可归档素材的 Windows 小工具。单个 exe，双击即用：不启动浏览器、不监听任何端口、不上传任何数据。

![平台](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-1E4C3F?style=flat-square)
![体积](https://img.shields.io/badge/%E4%BD%93%E7%A7%AF-%E7%BA%A6%2054%20KB-1E4C3F?style=flat-square)
![依赖](https://img.shields.io/badge/%E4%BE%9D%E8%B5%96-%E6%97%A0%EF%BC%88%E7%B3%BB%E7%BB%9F%E8%87%AA%E5%B8%A6%20.NET%204.x%EF%BC%89-1E4C3F?style=flat-square)

> [!IMPORTANT]
> **先读这两句**：本项目只处理"你自己指定的那一个页面"，不做站内爬取。
> 请在**合法且已获授权**的前提下使用。完整条款见 **[DISCLAIMER.md](DISCLAIMER.md)**。

---

## 这是什么

一个采编归档用的小工具。你把一个公开网页的地址填进去，程序取回这个页面的 HTML，按你勾选的类别拆成一张张"编目卡"：正文、图片、视频、音频、源代码、数据表格、链接、文档附件。每一条都能单独预览、复制、保存，整批可以导出成 JSON 或 CSV。

设计目标就三个字：**别越界**。所以它从骨子里是个"单页提取器"，不是爬虫框架：

- 不开 HTTP 服务、不监听端口，局域网里没人能连到你这台电脑；
- 不启动浏览器，也不依赖任何运行时（Node、Python 都不用装）；
- 不联网上传任何东西，包括统计、崩溃报告、账号信息；
- 一次只抓你填的那一个 URL，**不会顺着链接往里爬**；
- 抓之前先读目标站的 `robots.txt`，明确禁止就直接停下并告诉你原因。

## 它不是什么

把边界写清楚，比多写十个功能更值钱：

| 它不是 | 说明 |
| --- | --- |
| 不是全站爬虫 | 没有队列、没有深度、没有并发调度，只处理当前这一个页面 |
| 不是采集器 / 群发器 | 没有批量 URL、没有代理池、没有账号体系、没有定时任务 |
| 不解验证码 | 不识别、不绕过任何验证码 |
| 不绕登录与付费墙 | 需要登录才能看的内容取不到，也不提供绕过手段 |
| 不采集个人信息 | 不以手机号、身份证、住址、私信、人脸等为目标 |
| 不渲染 JavaScript | 只解析服务器直接返回的 HTML；前端动态加载出来的内容可能取不到 |
| 只有 Windows 版 | macOS / Linux 暂不提供；也**不开放局域网访问**，手机连不上（这是"不开端口"的代价） |

## 功能一览

八类内容，每类有自己的编号前缀，导出时一眼能分清：

| 类别 | 编号 | 提取什么 | 产出形式 |
| --- | --- | --- | --- |
| 正文文字 | `TXT-` | 优先取 `article` / `main` 区域，去掉脚本、样式、导航噪音 | 纯文本，可存 `.txt` |
| 图片 | `IMG-` | `img src`、`data-src`、`srcset`、`og:image`，自动补全为绝对地址 | 图片直链，可下载 |
| 视频 | `VID-` | `video` / `source`、`og:video`、媒体扩展名链接、嵌入播放器 | 直链可下载；嵌入播放器只能打开播放 |
| 音频 | `AUD-` | `audio` / `source`、`og:audio`、音频扩展名链接 | 直链，可下载 |
| 源代码 | `SRC-` | `<pre>` 区块与多行 `<code>` 区块 | 原样文本，保留缩进 |
| 数据表格 | `TAB-` | `<table>` 拍平成竖线分隔的文本表格 | 可直接粘进 Excel |
| 链接 | `LNK-` | 页面内全部 `<a>` 链接，去重并绝对化 | 地址清单 |
| 文档附件 | `DOC-` | `pdf / doc / xls / ppt / zip / epub` 等附件链接 | 可批量下载 |

其它能力：

- **单条保存**：文本类存 `.txt`，媒体类直接下载到本地；
- **导出全部 JSON**：带分类、计数、备注、正文全文，适合二次处理；
- **导出 CSV**：UTF-8 带 BOM，Windows 版 Excel 打开不乱码；
- **批量下载文件**：把某一类的图片/音视频/附件一次下到指定文件夹（有数量上限保护）；
- **自动留档**：每次采集自动写一份 JSON 到本地历史记录文件夹，误关了还能找回；
- **贴源码模式**：站点拦自动访问时，把网页源码整段粘进来，一样能拆（不联网，纯本地解析）。

## 快速开始

1. 到 [Releases](https://github.com/<你的 GitHub 用户名>/<仓库名>/releases) 下载 `采编台-桌面版.exe`；
2. 双击运行。首次可能弹"Windows 已保护你的电脑"——程序未做数字签名，点**更多信息 → 仍要运行**；
3. 填一个公开网页地址 → 勾要采的类别（默认全选）→ 勾一下合规确认 → 点**开始采集**；
4. 左边"编目单"按类别分组，点一条，右边看内容；
5. 用底部按钮保存单条、导出 JSON / CSV，或批量下载文件。

> 提示：程序不会修改系统、不写注册表、不装服务。整个软件就是这个 exe 文件，删掉它就等于卸载；本地历史记录在 `%APPDATA%\采编台\history`。

## 界面

<!-- TODO: 把界面截图放到 docs/screenshot.png，然后取消下面这行的注释 -->
<!-- ![界面截图](docs/screenshot.png) -->

上：地址栏与八类勾选；左：编目单（按类别分组、带编号）；右：单选预览；下：保存、导出、下载、历史、说明。

## 合规：它按什么规矩工作

1. **先查 robots.txt**：抓取前读取目标站 `/robots.txt`，用最长匹配规则判断当前路径是否被 `Disallow`。
   命中禁止就**阻断**，不取页面，并说明是哪条规则挡住的。
   （实测：百度、知乎首页这类对通用爬虫写了 `Disallow: /` 的站点，会被直接拦下。）
2. **robots.txt 不是许可**：它只代表站点的爬虫偏好，不代表你有权使用页面内容。授权、版权、个人信息，仍需你自己判断。
3. **请求直接来自你的电脑**：目标站点会看到你的公网 IP 与 User-Agent，并可能记录进日志或风控系统；被拦截时同样如此。这一点必须知情。
4. **内容版权归原权利人**：本工具不改变任何版权状态，转载、商用、二次分发前请先取得授权。

以上只是摘要，正式条款请看 **[DISCLAIMER.md](DISCLAIMER.md)**；数据怎么处理请看 **[PRIVACY.md](PRIVACY.md)**。

## 已知限制

- 只处理一个页面，不展开站内链接；
- 不执行 JavaScript，动态渲染的内容取不到；
- 编码自动识别（BOM / 响应头 / meta / UTF-8 校验 / GB18030 兜底），极少数站点仍可能乱码；
- 媒体能否下载取决于目标站是否允许直连，防盗链会导致失败（会明确报错，不会静默丢数据）；
- 解析基于正则，对畸形 HTML 的容错有限，复杂页面建议人工复核；
- 无数字签名，首次运行会有 SmartScreen 提示；
- 仅 Windows 10 / 11，依赖系统自带的 .NET Framework 4.x。

## 从源码构建（可选）

源码三个文件，用 Windows 自带的 C# 编译器即可编译，不需要安装 Visual Studio 或 .NET SDK：

```bat
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe ^
  /target:winexe /optimize+ /codepage:65001 /langversion:5 ^
  /win32icon:app.ico ^
  /out:采编台-桌面版.exe ^
  /r:System.Windows.Forms.dll /r:System.Drawing.dll ^
  Core.cs MainForm.cs Program.cs
```

| 文件 | 职责 |
| --- | --- |
| `Core.cs` | 页面抓取、编码识别、robots 判定、八类解析、JSON 输出 |
| `MainForm.cs` | WinForms 界面与交互 |
| `Program.cs` | 程序入口；附带无界面自检模式 |

无界面自检（便于验证解析是否正常，不需要点界面）：

```bat
rem 解析本地 HTML 并输出 JSON
采编台-桌面版.exe /selftest sample.html out.json

rem 完整链路：查 robots → 取页面 → 解析，日志写到 out.json.log
采编台-桌面版.exe /run https://example.com/ out.json
```

## 目录

```
README.md           本文件
DISCLAIMER.md       免责与合规声明（使用前必读）
USAGE.md            详细使用说明与常见问题
PRIVACY.md          数据处理与隐私说明
CONTRIBUTING.md     反馈与贡献方式
CHANGELOG.md        更新日志
LICENSE             开源许可
```

## 免责

本项目按"现状"提供，不附带任何明示或默示担保。使用本项目产生的一切后果与法律责任由使用者自行承担，作者不承担任何连带责任。**本项目不构成法律意见**，涉及具体合规判断请咨询专业人士。

如果权利人认为本项目或其内容侵犯了你的权益，请通过 [Issues](https://github.com/<你的 GitHub 用户名>/<仓库名>/issues) 联系，我会及时处理。

## License

[MIT](LICENSE) © 2026 <你的名字>

<details>
<summary>English (brief)</summary>

**Crawl Desk** is a small Windows desktop tool that splits one public web page into eight archivable categories — text, images, video, audio, source code, tables, links and document attachments.

It is intentionally **not** a crawler: it processes a single URL you type, never follows links, never starts a local port or a browser, uploads nothing, and stops when `robots.txt` disallows the path. Single ~54 KB exe, no runtime required (uses the built-in .NET Framework 4.x), Windows 10/11 only.

Read [DISCLAIMER.md](DISCLAIMER.md) before use. Use it only on pages you are authorized to access, and respect copyright and personal data laws.

</details>
