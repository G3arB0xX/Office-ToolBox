# Office ToolBox - otool

[![SPDX: GPL-3.0-or-later](https://img.shields.io/badge/SPDX-GPL--3.0--or--later-blue.svg)](LICENSE)

面向 **Word（`.docx`）**、**PowerPoint（`.pptx`）**、**Excel（`.xlsx`）**、**PDF（`.pdf`）** 与**独立媒体文件**（图片、音频、视频）的批处理命令行工具与桌面应用：解密、加密、改密，查看元数据以排查隐私泄露，以及按类别开关清理元数据；Office/PDF 文档与独立媒体采用严格域隔离，批量处理时绝不会误删另一类文件的元数据。默认输出为同目录下的 **`*.otool.ext`**，不会覆盖原文件。

[English](README.md) | 简体中文

## 快速开始

```bash
cargo build --release
./target/release/otool --help

# Office 与 PDF 通道
otool probe report.docx
otool metadata show budget.xlsx
otool metadata strip report.pdf
otool decrypt -p 'secret' locked.docx
otool encrypt -p 'secret' draft.xlsx

# 独立媒体清理通道（与 Office/PDF 严格隔离）
otool media probe photo.heic clip.mp4
otool media show photo.jpg
otool media strip --images ./photos/
```

## 功能概览

- Office 与 PDF 子命令：`probe`、`decrypt`、`encrypt`、`rekey`、`metadata show`、`metadata strip`
- 独立媒体子命令：`media probe`、`media show`、`media strip`（支持 `--images`、`--audio`、`--video`、`--no-*`）
- 严格域隔离：Office/PDF 与独立媒体在命令行子命令和桌面端通道中完全分离；显式跨类型传入会直接以 `DOMAIN_MISMATCH`（退出码 `2`）拒绝
- Office 与 PDF 格式：OOXML（`.docx`、`.pptx`、`.xlsx`）与标准密码保护 PDF（`.pdf`）
- 独立媒体格式：覆盖 28 种常见扩展名，包括图片（`jpg/jpeg`、`png`、`webp`、`tiff/tif`、`gif`、`bmp`、`svg`、`heic/heif`、`avif`）、音频（`mp3`、`flac`、`ogg/opus`、`wav`、`m4a/aac`、`wma`）与视频（`mp4/m4v`、`mov`、`mkv`、`webm`、`avi`、`mpg/mpeg`）
- 批处理：多路径、目录（`-r`）、glob、`--from-list`
- 元数据：分项开关，覆盖 `.docx`/`.pptx`/`.xlsx`/`.pdf` 各类元数据与独立媒体 EXIF/GPS/XMP/SVG/ID3/容器标签（见 [元数据参考](docs/user/metadata-reference.zh-CN.md)）
- 内嵌媒体：清理 `word/media/`、`ppt/media/`、`xl/media/` 下容器元数据
- 桌面端：`apps/desktop/` 跨平台纯 Rust Native Shell（NSH）应用，基于 GTK4 / Win32 / AppKit 原生渲染与 OKLCH 自适应 Material 3 + WinUI 3 样式，提供顶栏 `Office & PDF` | `媒体清理` 双通道切换
- `--json` 脚本输出；每条文件结果含 `details` 处理说明
- 分级日志：`-v` / `-q`，或 `RUST_LOG=otool=debug`

## 文档

| 文档                                                                       | 说明                                       |
| ------------------------------------------------------------------------ | ---------------------------------------- |
| [docs/user/commands.zh-CN.md](docs/user/commands.zh-CN.md)                           | 命令参考                                     |
| [docs/user/metadata-reference.zh-CN.md](docs/user/metadata-reference.zh-CN.md)       | 元数据开关、默认值与格式覆盖范围（`.docx`/`.pptx`/`.xlsx`/`.pdf`） |

## 构建与测试

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace -- -D warnings

# 或通过 Makefile 运行全仓库校验与纯 Rust NSH 桌面端目标
make check
make desktop-test
make desktop-lint
make desktop-dev
```

## 许可证

SPDX：[GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)

本项目采用 [GNU General Public License v3.0 或更高版本](LICENSE)（GPL-3.0-or-later）。完整许可证文本另见 [COPYING](COPYING) 与 [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt)。