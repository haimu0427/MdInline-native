# MdInline Native

An experimental, opt-in Markdown inline mode for the **source editor** in [Winc v0.4.0](https://github.com/DEEIX-AI/Winc/tree/4b1a55ec1aafa154ffecc3122385d368af5623c8). This independent source patch includes the parser. Build it locally against the pinned upstream revision.

在 Code 或 Split 的源码窗格内阅读和编辑 Markdown。离开标记时收起语法，移入时显示原文。标题、折行、点击和选区共享布局坐标。默认关闭，可按窗格切换。

| 原始源码 | 开启行内渲染 | 点击「海」 |
| --- | --- | --- |
| ![Source](docs/source.png) | ![Inline](docs/inline.png) | ![Caret inside bold link text](docs/caret.png) |

以上为离屏测试截图。此项目提供独立的实验性源码补丁。只需要在原版 Winc 中着色，可使用 [MdInline Lite](https://github.com/haimu0427/MdInline)。

## 获取与构建

安装 [Winc 源码构建依赖](https://github.com/DEEIX-AI/Winc/blob/v0.4.0/README.zh-CN.md) 后，在空目录执行。以下示例使用 Bash 和 Linux，保留系统安装。

```bash
set -e
git clone --depth 1 --branch v0.1.0-preview.1 https://github.com/haimu0427/MdInline-native.git
git clone --depth 1 --branch v0.4.0 https://github.com/DEEIX-AI/Winc.git
(cd MdInline-native/patches && sha256sum -c winc-0.4.0-mdinline-0.1.0-preview.1.patch.sha256)
cd Winc
test "$(git rev-parse HEAD)" = 4b1a55ec1aafa154ffecc3122385d368af5623c8
patch=../MdInline-native/patches/winc-0.4.0-mdinline-0.1.0-preview.1.patch
git apply --check "$patch"
git apply "$patch"
export CARGO_PROFILE_DEV_DEBUG=0
cargo --config 'profile.dev.package.winc-editor.opt-level=2' build --locked -p winc
./target/debug/winc -n ../MdInline-native/sample.md
```

也可以从 [Releases](https://github.com/haimu0427/MdInline-native/releases/tag/v0.1.0-preview.1) 单独下载补丁和校验文件。独立进程仍会读取本机 Winc 设置。

## 试读

选择 Code 或 Split，点击源码窗格，打开命令面板，执行 **切换 Markdown 行内渲染**（Toggle Markdown Inline）。Linux 的 IDEA 键位为 Ctrl+Shift+A，VS Code 键位为 Ctrl+Shift+P 或 F1。

- 点空行，观察六级标题、行内样式、链接标签、列表和引用。再点「海」，查看内层粗体标记及外层链接的目标。重新执行命令可关闭。
- 支持粗体、斜体、删除线、行内代码及嵌套。任务框仅供阅读。此模式不新增打开链接、表格排版或图片预览交互。
- 只作用于可编辑的本地 Markdown 源码。组字、差异、合并、超出 256 KiB 或达到 16,384 行时回退到原文。文本变更仍会触发整篇解析。

## 验证

在应用补丁后的 Winc 根目录执行以下命令。

```sh
cargo test --locked -p mdinline-core -p winc-keymap
cargo test --locked -p winc-app -p winc-editor markdown_inline
```

已在 Linux x86_64 验证。离屏测试覆盖中英文和 emoji 点击、窄窗换行、多光标、撤销、分栏、合并隔离、超限回退和保存副本逐字节对比。真实输入法、字体回退、跨平台行为仍需手验。开发期间扩展回归有一项已知的上游测试失败，GNU coreutils 9.12 的 `printenv` 在终端为含空格的路径添加引号，影响 `winc-pty` 的 Python 环境断言，在未修改的 v0.4.0 同样复现。

## 许可与来源

Winc 的版权与第三方声明见 [NOTICE](NOTICE)。对 Winc 的补丁采用 [GPL-3.0-or-later](LICENSE)。补丁内的 `crates/mdinline-core` 来自 [MdInline v0.1.0](https://github.com/haimu0427/MdInline/tree/v0.1.0/crates/mdinline-core)，附 MIT 许可证。交互参考 [Markdown Inline Editor](https://github.com/SeardnaSchmid/markdown-inline-editor-vscode)。本项目独立维护，尚未合入 Winc 上游。
