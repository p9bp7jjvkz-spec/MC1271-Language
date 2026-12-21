# MC1271 Languages

[下载最新版 / Download the latest release](https://github.com/p9bp7jjvkz-spec/MC1271-Language/releases/latest) · Windows x64 · [MIT License](LICENSE)

## 安装 / Installation

独立 EXE 和原生 MSI 二选一。两者均需管理员批准，默认安装到 `C:\Program Files\MC1271 STUDIO\MC1271 Languages`。EXE 不调用 MSI；验证安装文件所需的材料已内置。

Choose either signed installer. The standalone EXE does not wrap the MSI. Studio requires a compatible x64 .NET Desktop Runtime (10 or later). From the old 0.5 per-user EXE, close Studio and its updater, uninstall the old copy, then run the new installer manually.

新开 PowerShell 后运行 `mc1271lang version`。`.mc1271` 文件和首行 `mc1271` 不变。Studio 内置编辑、构建、诊断和示例页；其它编程语言提供语法高亮，不表示能直接运行。

## 源码 / Source

完整源码和构建说明请用最新版 Releases 中单独附带的 `MC1271-Languages-…-Source.zip`，而不是 GitHub 自动生成的快照。源码不包含签名私钥。

Use the named source ZIP from Latest Releases. On Windows, `pwsh -File ./build.ps1` builds the SDK, CLI and Studio, and runs the regression tests after extraction. `mc1271lang sdk-info` shows the newest compatible installed SDK selected for script builds.

[历史 0.4 源码 / 0.4 source archive](MC1271-Language-0.4.0-Source.zip) · [历史中文教程 / Chinese tutorial](TUTORIAL-zh-CN.md)
