# 命令参考

参见：[元数据开关参考](metadata-reference.zh-CN.md) | [English command reference](commands.md)

## 全局选项

| 选项 | 说明 |
|------|------|
| `-v, --verbose` | 详细模式：stdout 打印每条 `details`；stderr 日志级别 `debug` |
| `-q, --quiet` | 安静模式：抑制 stdout 摘要；stderr 仅 warn/error |
| `--json` | 在 stdout 输出紧凑单行统一 JSON 封装（覆盖所有子命令、`capabilities`、`--dry-run` 及 CLI 错误） |
| `--log-format text\|json\|off` | stderr 诊断日志格式（默认：`text`；启用 `--json` 时默认 `off`） |
| `-j, --jobs N` | 并行工作线程数（`0` = 按 CPU 核心数与内存预算自动决定） |
| `-o, --output-dir DIR` | 输出目录（文件名仍为 `*.otool.ext`） |
| `-r, --recursive` | 递归目录 |
| `--from-list FILE` | 从列表文件读取路径（每行一个） |
| `--non-interactive` | 禁止交互式提示；缺少凭据时立即快速失败 |
| `--dry-run` | 仅规划 `输入 -> 输出` 路径并执行预检，不写入磁盘或创建目录 |
| `--compact` | 输出紧凑 `k=v` 单行文本（失败时 stderr 仅输出单行 `error code=... hint=...`） |
| `--fields FIELDS` | 逗号分隔字段投影（支持点分路径，如 `summary,files.input,files.status`） |
| `--max-lines N` | `stdout` 最大行数上限；超出后触发两级折叠并将全量结果落盘 |
| `--max-bytes BYTES` | `stdout` 最大字节上限；超出后触发两级折叠并将全量结果落盘 |
| `--full-out PATH` | 触发 `--max-lines` 或 `--max-bytes` 折叠时全量结果的写入路径 |

环境变量：

- `OTOOL_PASSWORD`：`decrypt`、`encrypt`、`metadata strip`、`metadata show` 以及 `rekey`（旧密码）的回退密码；用于 `encrypt` 时不能为空。
- `OTOOL_NEW_PASSWORD`：`rekey` 的新密码回退环境变量（不能为空）。
- `RUST_LOG`：覆盖 `otool_*` 各 crate 的默认 tracing 日志过滤规则（如 `RUST_LOG=otool_core=debug`）。

## 子命令

### `otool capabilities`（别名 `otool schema`）

输出机器可读的 CLI 能力描述，包含支持格式、全局与子命令参数、环境变量、退出码、错误码与安全不变量。`otool schema` 为可见别名。

```bash
otool capabilities
otool capabilities --json
otool schema --json
```

在 `--json` 模式下，`data` 包含：

- `name`、`version`、`schema_version`、`license`
- `formats`（`docx`、`pptx`、`xlsx`、`pdf`）与 `out_of_scope_extensions`
- `global_flags`、`commands`（含 `mutates_disk`、`supports_dry_run`、`accepts_password`、`password_sources`、`flags`、`strip_groups`、`metadata_categories`）
- `env_vars`、`exit_codes`（`0`..`3`）、`error_codes`（`code`、`category`、`exit_code`、`default_hint`）
- `safety_invariants`（`never_overwrites_inputs`、`default_output_suffix`、`encrypted_strip_reencrypts_by_default`、`decrypt_output_flag`、`secret_redaction`、`non_tty_never_prompts`、`dry_run_modifies_disk` 及文件/内存上限）

### `otool probe`

探测文件，不修改内容。报告格式（`docx` / `pptx` / `xlsx` / `pdf`）、加密状态、各类包元数据（或 PDF `/Info` 字典与 XMP `/Metadata`）是否存在，以及 `word/media/`、`ppt/media/`、`xl/media/` 内嵌文件概况。

```bash
otool probe deck.pptx
otool probe --json report.docx
otool probe budget.xlsx document.pdf
```

### `otool decrypt`

解密受密码保护的 OOXML（`.docx` / `.pptx` / `.xlsx`）或标准密码保护 PDF（`.pdf`）。

```bash
otool decrypt -p PASS file.docx
otool decrypt -p PASS locked.xlsx
otool decrypt -p PASS secret.pdf
printf '%s\n' "$PASS" | otool decrypt --password-stdin secret.pdf
OTOOL_PASSWORD="$PASS" otool decrypt --json --non-interactive secret.pdf
otool decrypt --prompt file1.docx file2.pdf           # 每个文件单独提示（仅 TTY）
otool decrypt --prompt-once file1.xlsx file2.xlsx     # 只问一次（仅 TTY）
otool decrypt -p alpha -p beta a.docx b.pptx          # 每个文件对应一个密码
otool decrypt --passwords-file pw.txt --from-list files.txt
```

| 选项 | 说明 |
|------|------|
| `-p` / `--passwords` | 可重复：与输入文件一一对应；只写一次则用于全部文件 |
| `--passwords-file` | 每行一个密码，顺序与输入一致（保留首尾空格） |
| `--password-stdin` | 从标准输入读取密码：单行用于全部文件，或与输入文件一一对应（保留首尾空格） |
| `--prompt` | 每个文件单独交互输入密码（仅 TTY；`--non-interactive` 或非 TTY 下立即报错） |
| `--prompt-once` | 只问一次，所有文件共用（仅 TTY；`--non-interactive` 或非 TTY 下立即报错） |

未加密文件默认**跳过**（`--skip-plain`，默认 `true`）；传 `--no-skip-plain` 或 `--skip-plain false` 可改为报错。

### `otool encrypt`

使用密码加密未加密的 `.docx` / `.pptx` / `.xlsx`（OOXML zip）或 `.pdf` 文件。

```bash
otool encrypt -p PASS plain.docx
otool encrypt -p PASS budget.xlsx
otool encrypt -p PASS report.pdf
printf '%s\n' "$PASS" | otool encrypt --password-stdin plain.docx
OTOOL_PASSWORD="$PASS" otool encrypt --json --non-interactive plain.docx
otool encrypt -p one -p two a.docx b.xlsx
otool encrypt --prompt files/*.pdf
```

密码选项与 `decrypt` 一致（`-p`、`--passwords-file`、`--password-stdin`、`OTOOL_PASSWORD`、`--prompt`、`--prompt-once`）。空密码会被拒绝（`EMPTY_PASSWORD`，退出码 `2`）。已加密输入会报错 `ALREADY_ENCRYPTED`（退出码 `1`）。

### `otool rekey`

使用旧密码解密并用新密码重新加密。

```bash
otool rekey --old-passwords old --new-passwords new file.docx
printf '%s\n' "$OLD" | OTOOL_NEW_PASSWORD="$NEW" otool rekey --old-password-stdin --json file.docx
OTOOL_PASSWORD="$OLD" OTOOL_NEW_PASSWORD="$NEW" otool rekey --non-interactive --json file.docx
otool rekey --old-password-prompt --new-password-prompt a.docx b.docx
otool rekey --old-passwords-file old.txt --new-passwords-file new.txt --from-list files.txt
otool rekey --prompt file.docx   # 旧/新密码各只问一次（仅 TTY）
```

旧/新密码列表规则与 `-p` / `--passwords-file` 相同。非交互方式支持 `--old-password-stdin`、`--new-password-stdin`（两者互斥，因均读取 stdin）、`OTOOL_PASSWORD`（旧密码）和 `OTOOL_NEW_PASSWORD`（新密码，不能为空）。交互式输入可使用 `--old-password-prompt` / `--new-password-prompt` 或 `-*-prompt-once` / `--prompt`。

### `otool metadata strip`

按类别开关清理元数据（非 preset level），支持 `.docx`、`.pptx`、`.xlsx` 与 `.pdf`。**默认开启**：`--strip-core`、`--strip-app`、`--strip-custom`、`--strip-people`。

#### 简写分组（`-W` / `--with`、`--without`、`--privacy`）

用分组代替大量单独开关；单独 `--strip-*` / `--keep-*` 仍可覆盖分组。

| 分组 | 等价开关 |
|------|----------|
| `props` | core、app、custom、thumbnail |
| `people` | `--strip-people` |
| `review` | 评论、修订、PPT 标签、演讲者备注 |
| `media` | 全部内嵌 image/audio/video 元数据 |
| `images` | 图片元数据 + alt 文本 + `--reset-crop` |
| `bindings` | `--strip-custom-xml` |
| `privacy` | 同 `--strip-all`（不含 `--reset-crop`） |

```bash
# 默认仅清理文档属性
otool metadata strip report.docx

# 审阅痕迹 + 内嵌媒体
otool metadata strip -W review,media deck.pptx

# 完整隐私清理
otool metadata strip --privacy file.docx

# 全开但保留评论
otool metadata strip -W privacy --without review file.docx
```

加密输入需提供密码（`-p`、`--passwords-file`、`--password-stdin`、`OTOOL_PASSWORD`、`--prompt`、`--prompt-once`，规则同 `decrypt`）。**默认输出仍保持加密**（清理后用原密码重新加密）；若要输出解密后的文件，加 **`--decrypt-output`**：

```bash
otool metadata strip -p SECRET locked.docx
otool metadata strip -p SECRET --decrypt-output locked.pdf
```

详细说明见 [metadata-reference.zh-CN.md](metadata-reference.zh-CN.md)。

### `otool metadata show`

以人类可读的文本报告（或在 `--json` 下以结构化 `data.reports` 数组）展示元数据，供隐私审查使用。**只读**，不修改文件，也不生成 `*.otool.*` 输出。

**默认**显示**全部**类别（core/app/custom、people、评论、修订、内嵌媒体、标签、custom XML、演讲者备注、图片描述、裁剪、缩略图）。

类别开关与 `metadata strip` **完全相同**（`-W` / `--with`、`--without`、`--privacy`、`--strip-*`、`--keep-*`），用于选择报告中包含的内容。例如 `--privacy` 仅显示与 `--strip-all` 相同的类别；`--without review` 可排除评论与修订。

```bash
# 完整元数据报告
otool metadata show report.docx

# 结构化 JSON 元数据报告
otool metadata show --json report.docx

# 仅隐私相关类别
otool metadata show --privacy deck.pptx

# 文档属性 + 内嵌媒体
otool metadata show -W props,media file.docx

# 加密文件（需提供密码，规则同 strip/decrypt）
otool metadata show -p SECRET locked.docx
```

未提供密码时，加密文件仅报告加密状态；使用 `-p`、`--passwords-file`、`--password-stdin`、`OTOOL_PASSWORD` 或 `--prompt` 可解密后查看包内或 PDF 元数据。

### `otool media`（`probe` | `show` | `strip`）

在独立通道中检测、查看并无损清理**独立媒体文件**（图片、音频、视频）的元数据，与 Office/PDF 文档严格隔离。

- **支持扩展名（28 种）：**
  - 图片：`.jpg`、`.jpeg`、`.png`、`.webp`、`.tiff`、`.tif`、`.gif`、`.bmp`、`.svg`、`.heic`、`.heif`、`.avif`
  - 音频：`.mp3`、`.flac`、`.ogg`、`.opus`、`.wav`、`.m4a`、`.aac`、`.wma`
  - 视频：`.mp4`、`.m4v`、`.mov`、`.mkv`、`.webm`、`.avi`、`.mpg`、`.mpeg`
- **严格域隔离：**
  - 使用 `otool metadata strip` / `otool probe` 扫描目录或 glob 时，仅收集 `.docx`/`.pptx`/`.xlsx`/`.pdf`，绝不触碰独立媒体文件。
  - 使用 `otool media strip` / `otool media probe` 扫描目录或 glob 时，仅收集独立媒体文件，绝不触碰 Office/PDF 文档。
  - 显式传入跨类型文件路径（如 `otool metadata strip photo.jpg` 或 `otool media strip report.docx`）会直接以 `DOMAIN_MISMATCH`（退出码 `2`）拒绝，不写入磁盘。

`otool media show` 与 `otool media strip` 的类别过滤选项（默认三类全开）：

| 选项 | 说明 |
|------|------|
| `--images` / `--no-images` | 包含或排除图片文件 |
| `--audio` / `--no-audio` | 包含或排除音频文件 |
| `--video` / `--no-video` | 包含或排除视频文件 |

当显式指定任一正向标志（`--images`、`--audio`、`--video`）时，仅启用所选类别（并应用 `--no-*` 覆盖）；被过滤的媒体文件会标记为 `skipped`。

示例：

```bash
# 探测独立媒体文件（只读）
otool media probe photo.heic clip.mp4 song.flac
otool media probe --json ./photos/

# 查看 EXIF、GPS、XMP、SVG、ID3/Vorbis 与容器元数据（只读）
otool media show photo.jpg
otool media show --json diagram.svg

# 递归清理目录内全部媒体元数据（输出 *.otool.<ext>）
otool media strip -r ./media/

# 仅清理图片（跳过音频与视频）
otool media strip --images -r ./mixed-media/

# 清理图片与音频，跳过视频
otool media strip --no-video -r ./mixed-media/

# 预检规划，不修改磁盘
otool --dry-run --json media strip photo.jpg clip.mp4
```

## 自动化与脚本集成（`--json`、`--dry-run`、`--non-interactive`）

### 统一 `--json` 封装

所有 `--json` 调用（`capabilities`、`probe`、`metadata show`、`metadata strip`、`media probe`、`media show`、`media strip`、`encrypt`、`decrypt`、`rekey`、`--dry-run` 以及顶层或参数解析错误）都会在 `stdout` 输出单行紧凑 JSON 对象，固定包含 7 个顶层字段：

```json
{"schema_version":"1","ok":true,"command":"metadata strip","dry_run":false,"exit_code":0,"data":{...},"error":null}
```

- `schema_version`：当前为 `"1"`。
- `ok`：当 `exit_code == 0` 时为 `true`，否则为 `false`。
- `command`：规范命令名（`"capabilities"`、`"probe"`、`"decrypt"`、`"encrypt"`、`"rekey"`、`"metadata strip"`、`"metadata show"`、`"media probe"`、`"media show"`、`"media strip"`，或无法识别参数时的 `"cli"`）。
- `dry_run`：是否启用了 `--dry-run`。
- `exit_code`：确定性进程退出码（`0`、`1`、`2` 或 `3`）。
- `data`：命令负载（`CapabilitiesReport`、`DryRunPlan` 或 `{summary, files, probes, media_probes?, reports?}`）；顶层/CLI 错误时为 `null`。
- `error`：成功时为 `null`，失败时为结构化 `{code, category, message, hint}`；批处理中单个失败项在 `data.files[]` 内也带有结构化 `error` 对象。

在 `--json` 模式下，`stderr` 默认不输出任何日志（0 字节），除非显式传入 `-v`/`--verbose`、`--log-format text|json` 或设置 `RUST_LOG`。

### 使用 `--dry-run` 进行预检规划

对任意文件处理子命令加上 `--dry-run`，即可计算计划的 `输入 -> 输出` 路径并执行预检（格式探测、加密状态、输出路径冲突与防覆盖检查），**绝不写入文件或创建输出目录**：

```bash
otool --dry-run --json -o out/ metadata strip dir1/dup.docx dir2/dup.docx
otool --dry-run --json encrypt plain.docx
```

`--dry-run` 遵循与正常执行完全一致的退出码规则（就绪/跳过返回 `0`，`ALREADY_ENCRYPTED` 等状态错误返回 `1`，`OUTPUT_COLLISION` 等预检/用法错误返回 `2`）。

### `--non-interactive` 与非 TTY 快速失败

- 传入 `--non-interactive` 时，任何交互式提示标志（`--prompt`、`--prompt-once` 及 `rekey` 提示选项）都会立即以 `INVALID_INPUT`（退出码 `2`）失败。
- 即使未显式传 `--non-interactive`，只要 `stdin` 不是终端（如管道、CI 或自动化执行器），`otool` 也**绝不会**阻塞等待交互输入，而是立即以 `PASSWORD_REQUIRED`（退出码 `2`）失败。
- 非交互场景请使用 `--password-stdin`、`--old-password-stdin` / `--new-password-stdin`、`--passwords-file`、`OTOOL_PASSWORD`、`OTOOL_NEW_PASSWORD` 或 `-p`。

### 省 Token 输出与两级折叠（`--compact`、`--fields`、`--max-lines`、`--max-bytes`、`--full-out`）

- `--compact`：在 `stdout` 输出单行 `k=v` 摘要，在 `stderr` 仅输出单行 `error code=... category=... message=... hint=...`。
- `--fields <CSV>`：对 `--json` 的 `data`（保留 7 字段外层信封）或 `--compact` 的 `k=v` 字段按需投影（例如 `--fields summary.total,files.input,files.status`）。
- `--max-lines <N>` / `--max-bytes <BYTES>` / `--full-out <PATH>`：对 `stdout` 施加上限并启用两级折叠。超出阈值时将全量内容写入 `--full-out`（未指定则写入临时文件），`stdout` 仅返回带 `truncated=true`、计数及 `full_output_path` 的有界摘要。

## 输出命名

`report.docx` -> `report.otool.docx`、`budget.xlsx` -> `budget.otool.xlsx`、`document.pdf` -> `document.otool.pdf`（同目录，或通过 `-o` 指定输出目录）。原文件不会被覆盖。

## 日志与用户可见输出

| 模式 | stdout | stderr（tracing） |
|------|--------|-------------------|
| 默认 | `ok 输入 -> 输出`、probe 行、`metadata show` 报告 | `info` 开始/完成；`warn` 跳过；`error` 失败；批处理摘要 |
| `-v` | 上述 + 缩进 `details` | `debug`/`info` 清理动作与媒体路径 |
| `-q` | 抑制（`--json` 除外） | 仅 `warn`/`error` |
| `--json` | 仅单行 JSON 封装 | 默认静默（`--log-format off`）；传 `--log-format json -v` 或 `RUST_LOG` 可输出结构化 stderr 日志 |

## 密码安全

- `-p` 可能残留在 shell 历史或进程列表中，生产与自动化环境优先使用 `--password-stdin`、`OTOOL_PASSWORD` / `OTOOL_NEW_PASSWORD`、`--passwords-file` 或交互式 `--prompt`
- 交互式提示不会回显输入内容
- 密码存储在自动清零（zeroize）缓冲区中，且绝不会出现在日志、JSON 输出、报错消息或提示中

## 退出码

| 码 | 含义 |
|----|------|
| 0 | 成功（全部文件成功或已跳过） |
| 1 | 运行时、加解密、格式、I/O 或混合批处理失败（如 `WRONG_PASSWORD`、`CORRUPT_FILE`、`ALREADY_ENCRYPTED`） |
| 2 | 用法错误、缺少或空密码、未找到输入或预检/安全错误（如 `INVALID_INPUT`、`NO_INPUTS_FOUND`、`PASSWORD_REQUIRED`、`EMPTY_PASSWORD`、`OUTPUT_COLLISION`） |
| 3 | 操作已取消（`CANCELLED`） |
