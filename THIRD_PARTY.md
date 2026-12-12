# 来源、许可证和对应源码

本项目独立于各上游，保留上游版权、商标及许可证。根目录 MIT 只覆盖新增适配代码及构建工具，不改变随 SPK 或网页分发的第三方代码许可。

## Transmission Web Control

- 作者：栽培者 / ronggang。
- 仓库：https://github.com/ronggang/transmission-web-control
- 基线提交：`054e2edf7ee1ec859cec3ee5661a550481321a27`，版本 1.6.1。
- MIT 许可及原署名保留在 `licenses/Transmission-Web-Control-MIT.txt`、生成网页的 `LICENSE-transmission-web-control.txt` 中。
- 原源码中的第三方网页资源保留原文件及嵌入声明。本项目没有将其重新许可。所有公开修改可从 `src/`、`tools/build_twc.py` 和 `patches/` 审阅，固定上游可按 `sources.lock.json` 获取。

## Transmission 4.1.5

- 上游：https://github.com/transmission/transmission/tree/4.1.5
- 原作者允许按 GPLv2 或 GPLv3 分发，且有 OpenSSL 链接例外；声明保留在 `licenses/Transmission-COPYING.txt`，完整 GPL 文本在同目录。
- 本项目不修改核心程序和动态库。当前构建提取的 16 个核心文件 SHA256 记录在构建清单中。
- **对应上游源码**随 Release 提供 `transmission-4.1.5.tar.xz`，直接来自 [Transmission 4.1.5 官方源码发行包](https://github.com/transmission/transmission/releases/download/4.1.5/transmission-4.1.5.tar.xz)，含上游构建文件及 vendored 源码。下载无需 NAS 账号。

## SynoCommunity 套件构建工程

- 原包：https://synocommunity.com/package/transmission ，版本 4.1.5-33；确切下载 URL 和 SHA256 位于 `sources.lock.json`。
- 构建工程：https://github.com/SynoCommunity/spksrc
- Transmission 4.1.5-33 套件配方见 [SynoCommunity transmission Makefile](https://raw.githubusercontent.com/SynoCommunity/spksrc/master/spk/transmission/Makefile)。本地构建以官方 4.1.5-33 x64 SPK 为底包；这不是从头交叉编译。
- 构建没有使用本地完整 spksrc 交叉工具链；本项目只重打包 SynoCommunity 提供的 SPK，并替换网页文件。
- SynoCommunity 构建工程许可证保留于 `licenses/SynoCommunity-LICENSE.txt`。Transmission 自身仍使用其原许可证。

## 随原包携带的库

官方 SPK 中随包提供的 curl、OpenSSL、c-ares、zlib 及相关模块均原样保留。本项目没有重新编译或修改这些库；其版权声明和许可证仍以对应上游及原包中附带的许可文件为准。

对应上游源码：

- curl 8.4.0：https://curl.se/download/curl-8.4.0.tar.xz
- OpenSSL 3.5.7：https://github.com/openssl/openssl/releases/tag/openssl-3.5.7
- c-ares 1.34.2：https://github.com/c-ares/c-ares/releases/tag/v1.34.2
- zlib 1.3.2：https://zlib.net/fossils/zlib-1.3.2.tar.gz

Transmission 4.1.5 对应源码归档的 URL、大小及 SHA256 见 `corresponding-source.json`。SynoCommunity 原始 SPK 的下载地址和 SHA256 见 `sources.lock.json`。
