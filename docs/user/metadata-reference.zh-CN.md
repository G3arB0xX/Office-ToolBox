# 元数据开关参考

本文列出 `otool` 可从 `.docx` / `.pptx` / `.xlsx` / `.pdf` 中清理的**全部元数据类别**、各 CLI 开关具体删除的内容，以及默认选项。OOXML 依据 ECMA-376 / ISO 29500 OPC 包结构与常见 Office 行为；PDF 覆盖标准 `/Info` 字典与 XMP `/Metadata` 流。

参见：[命令参考](commands.zh-CN.md) | [English metadata reference](metadata-reference.md)

## 默认总览

| CLI 开关 | 默认 | docx | pptx | xlsx | pdf |
|----------|:----:|:----:|:----:|:----:|:---:|
| `--strip-core` / `--no-strip-core` | **开** | 支持 | 支持 | 支持 | 支持 (1) |
| `--strip-app` / `--no-strip-app` | **开** | 支持 | 支持 | 支持 | 支持 (1) |
| `--strip-custom` / `--no-strip-custom` | **开** | 支持 | 支持 | 支持 | 支持 (1) |
| `--strip-people` / `--no-strip-people` | **开** | 支持 | 支持 | 支持 | - |
| `--strip-comments` / `--keep-comments` | 关 | 支持 | 支持 | 支持 | - |
| `--strip-revisions` / `--keep-revisions` | 关 | 支持 | 支持 | 支持 | - |
| `--strip-media-meta` 及图/音/视频子开关 | 关 | 支持 | 支持 | 支持 | - |
| `--strip-image-desc`、`--reset-crop` | 关 | 支持 | 支持 | 支持 | - |
| `--strip-thumbnail` | 关 | 支持 | 支持 | 支持 | - |
| `--strip-tags` | 关 | - | 支持 | - | - |
| `--strip-custom-xml` | 关 | 支持 | 支持 | 支持 | - |
| `--strip-speaker-notes` | 关 | - | 支持 | - | - |
| `--strip-all` | 全开上述（`--reset-crop` 仍须单独指定） | 支持 | 支持 | 支持 | 支持 |

(1) 在 `.pdf` 上，`--strip-core`、`--strip-app` 与 `--strip-custom` 控制清理 PDF `/Info` 字典与 XMP `/Metadata` 流；详见下文"PDF 元数据"。

---

## 包级属性（OOXML 共有）

### `--strip-core` -> `docProps/core.xml`

清除 **Dublin Core / OPC 核心属性**：作者 (`dc:creator`)、最后修改者、创建/修改/打印时间、修订号、标题/主题/说明/关键词/类别/状态、标识符、语言、版本等。保留空壳 part 文件。

### `--strip-app` -> `docProps/app.xml`

清除 **扩展属性**：应用程序名称与版本、公司、经理、模板、总编辑时间、页数/字数/字符数/段落/行数（Word）；幻灯片数、隐藏幻灯片、备注页数、演示格式、多媒体剪辑数（PowerPoint）；超链接列表与基址、文档安全标志、数字签名块等。

### `--strip-custom` -> `docProps/custom.xml`

**整 part 删除**用户自定义属性（键值对，如部门、内部编号）。

### `--strip-thumbnail` -> `docProps/thumbnail.emf`

删除文档缩略图预览。

### `--strip-custom-xml` -> `customXml/*`

删除全部 **Custom XML** 部件（可能含加载项绑定、XML 映射）。**可能破坏**依赖自定义 XML 的文档。

---

## 协作与审阅

### `--strip-people` -> `word/people.xml` / `ppt/people.xml` / `xl/people.xml` / `xl/persons/*`

删除共同作者/联机编辑及电子表格人员相关 part。

### `--strip-comments`

| 范围 | docx | pptx | xlsx |
|------|:----:|:----:|:----:|
| `word/comments*.xml` 等 | 支持 | - | - |
| `ppt/comments/*`、`commentAuthors.xml` | - | 支持 | - |
| `xl/comments*.xml`、`xl/threadedComments/*` | - | - | 支持 |

删除评论正文、审阅者姓名、时间戳、作者颜色表。

### `--strip-revisions`

从 `word/*`、`ppt/*`、`xl/*` XML 中剥离修订标记上的 **作者/日期属性**（`w:author`、`w:date`、`p:author` 及工作簿修订作者属性等）。不执行接受/拒绝修订。

---

## PowerPoint 特有

### `--strip-tags` -> `ppt/tags/*`

删除通过关系挂接的 **形状/幻灯片自定义标签** part。

### `--strip-speaker-notes` -> `ppt/notesSlides/*`、`ppt/notesMasters/*`

删除 **演讲者备注** part（常含内部说明，属于内容 part 而不仅是属性）。

---

## PDF 元数据（`/Info` 与 XMP `/Metadata`）

对于 `.pdf` 文件，`otool` 支持查看并清理标准 PDF 文档元数据：

- **文档 `/Info` 字典**：标准字段（`Title`、`Author`、`Subject`、`Keywords`、`Creator`、`Producer`、`CreationDate`、`ModDate`、`Trapped`）及自定义 `/Info` 键值。
- **XMP `/Metadata` 流**：文档目录中的 `/Metadata` XML 数据包（Dublin Core、XMP 基础属性、PDF/Producer 字段）。

开启 `--strip-core`、`--strip-app` 或 `--strip-custom`（或 `-W props` / `--strip-all` / `--privacy`）时，将清理对应的 `/Info` 条目与 XMP `/Metadata` 流，且不改动页面内容。加密 PDF 默认保持加密输出，除非显式传入 `--decrypt-output`。

---

## 绘图与内嵌对象（OOXML）

### `--strip-image-desc`

删除形状/图片非视觉属性上的 **`descr`、`title`（替代文字/标题）**。

### `--reset-crop`

删除 **`<a:srcRect/>` 裁剪矩形**，恢复为未裁剪显示。

---

## 内嵌媒体（`word/media/`、`ppt/media/`、`xl/media/`）

### 简写：`-W media`

等价于同时开启 `--strip-image-meta`、`--strip-audio-meta`、`--strip-video-meta`。清理为**无损**（不重编码像素/音频/视频流）。

| 开关 | 说明 |
|------|------|
| `--strip-media-meta` | 清理所有支持的内嵌媒体 |
| `--strip-image-meta` | JPEG APP1-15/COM（含 EXIF/GPS/XMP）；PNG tEXt/iTXt/eXIf；GIF/WebP/TIFF/BMP；SVG `<metadata>`/注释/编辑器属性；HEIC/HEIF/AVIF ISOBMFF `meta` EXIF/XMP |
| `--strip-audio-meta` | MP3 ID3；WAV LIST/INFO；bext；FLAC 元数据块；M4A/OGG/Opus/AAC/WMA（lofty） |
| `--strip-video-meta` | MP4/M4V/MOV meta/udta/uuid；MKV/WebM Tags；AVI INFO 等 |

---

## 独立媒体文件（`otool media`）

独立图片、音频与视频文件通过专用 `otool media` 子命令（`media probe`、`media show`、`media strip`）与桌面端**媒体清理**通道处理，与 Office/PDF 文档严格域隔离，防止批处理误删另一类文件的元数据。

- **支持格式（28 种扩展名）**：
  - 图片：`.jpg`/`.jpeg`、`.png`、`.webp`、`.tiff`/`.tif`、`.gif`、`.bmp`、`.svg`、`.heic`/`.heif`、`.avif`
  - 音频：`.mp3`、`.flac`、`.ogg`/`.opus`、`.wav`、`.m4a`/`.aac`、`.wma`
  - 视频：`.mp4`/`.m4v`、`.mov`、`.mkv`、`.webm`、`.avi`、`.mpg`/`.mpeg`
- **结构化查看（`media show`）**：解析并展示 EXIF IFD0/ExifIFD/GPS 字段（相机品牌/型号、镜头、拍摄时间、GPS 坐标）、XMP 数据包、SVG 元数据与编辑器属性、ID3/Vorbis/iTunes 音频标签及容器原子信息。
- **无损清理（`media strip`）**：不重编码像素或音视频流，保留原始输入并输出 `*.otool.<ext>`；对 HEIC/AVIF 采用偏移保持的 `iinf`/`iloc`/`iref` 原地清零；已干净的文件自动跳过。
- **按类过滤**：支持 `--images`、`--audio`、`--video` 与 `--no-*` 组合筛选（默认全开）。

---

## 覆盖范围说明

**已覆盖**：OOXML docProps 三类属性、PDF `/Info` 与 XMP `/Metadata`、缩略图、people、评论、修订作者、PPT 标签与备注、Custom XML、绘图 alt 文本/裁剪、内嵌媒体容器元数据。

**不在范围内**：`.doc`/`.ppt`/`.xls` 二进制、`.docm`/`.pptm`/`.xlsm` 宏启用格式、`vbaProject`、IRM 权限管理、正文/幻灯片/表格/PDF 页面可见内容（除非 `--strip-speaker-notes`）、主题与字体表（属格式而非个人信息）。

---

## 示例

```bash
otool metadata strip --strip-all --reset-crop report.docx
otool metadata strip --strip-all --keep-speaker-notes deck.pptx
otool metadata strip -W props --strip-comments budget.xlsx
otool metadata strip -p SECRET locked.pdf
otool probe --json deck.pptx
```
