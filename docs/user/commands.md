# Command reference

See also: [Metadata toggles reference](metadata-reference.md) | [中文命令参考](commands.zh-CN.md)

## Global options

| Option | Description |
|--------|-------------|
| `-v, --verbose` | Verbose logging: print per-file strip `details` on stdout; log level `debug` on stderr |
| `-q, --quiet` | Quiet: suppress stdout summary; stderr logs warnings/errors only |
| `--json` | Emit a compact single-line JSON envelope on stdout (all subcommands, capabilities, dry-run, and CLI errors) |
| `--log-format text\|json\|off` | Diagnostic log format on stderr (default: `text`, or `off` when `--json` is set) |
| `-j, --jobs N` | Parallel worker count (`0` = auto based on CPU cores and memory budget) |
| `-o, --output-dir DIR` | Output directory (filenames still `*.otool.ext`) |
| `-r, --recursive` | Recurse into directories |
| `--from-list FILE` | Read input paths from a file (one per line) |
| `--non-interactive` | Never prompt interactively; fail fast if credentials are missing |
| `--dry-run` | Plan `input -> output` paths and run preflight checks without modifying disk |
| `--compact` | Emit compact `k=v` single-line text output (and single-line `error code=... hint=...` on stderr) |
| `--fields FIELDS` | Comma-separated field projection (supports dotted paths such as `summary,files.input,files.status`) |
| `--max-lines N` | Maximum `stdout` lines before folding full output to a file |
| `--max-bytes BYTES` | Maximum `stdout` bytes before folding full output to a file |
| `--full-out PATH` | Destination file for full output when `--max-lines` or `--max-bytes` triggers folding |

Environment variables:

- `OTOOL_PASSWORD`: Fallback password for `decrypt`, `encrypt`, `metadata strip`, `metadata show`, and `rekey` (current password). Must be non-empty for `encrypt`.
- `OTOOL_NEW_PASSWORD`: Fallback new password for `rekey` (must be non-empty).
- `RUST_LOG`: Overrides default tracing log filters across `otool_*` crates (e.g. `RUST_LOG=otool_core=debug`).

## Subcommands

### `otool capabilities` (`otool schema`)

Output machine-readable CLI capabilities, supported formats, global and subcommand flags, environment variables, exit codes, error codes, and safety invariants. `otool schema` is a visible alias for `otool capabilities`.

```bash
otool capabilities
otool capabilities --json
otool schema --json
```

In `--json` mode, `data` includes:

- `name`, `version`, `schema_version`, `license`
- `formats` (`docx`, `pptx`, `xlsx`, `pdf`) and `out_of_scope_extensions`
- `global_flags`, `commands` (including `mutates_disk`, `supports_dry_run`, `accepts_password`, `password_sources`, `flags`, `strip_groups`, `metadata_categories`)
- `env_vars`, `exit_codes` (`0`..`3`), `error_codes` (`code`, `category`, `exit_code`, `default_hint`)
- `safety_invariants` (`never_overwrites_inputs`, `default_output_suffix`, `encrypted_strip_reencrypts_by_default`, `decrypt_output_flag`, `secret_redaction`, `non_tty_never_prompts`, `dry_run_modifies_disk`, memory/file limits)

### `otool probe`

Inspect files without modifying them.

Reports:

- Format (`docx` / `pptx` / `xlsx` / `pdf`) and encryption status
- Package metadata presence for OOXML (core, app, custom, people, comments, revisions, thumbnail, tags, custom XML, speaker notes) and PDF (`/Info` dictionary and XMP `/Metadata`)
- Embedded files under `word/media/`, `ppt/media/`, or `xl/media/` with metadata hints

Example:

```bash
otool probe deck.pptx
otool probe --json report.docx
otool probe budget.xlsx document.pdf
```

### `otool decrypt`

Decrypt password-protected OOXML (OLE / ECMA-376 Agile for `.docx` / `.pptx` / `.xlsx`) or standard password-protected PDF (`.pdf`).

```bash
otool decrypt -p PASS file.docx
otool decrypt -p PASS locked.xlsx
otool decrypt -p PASS secret.pdf
printf '%s\n' "$PASS" | otool decrypt --password-stdin secret.pdf
OTOOL_PASSWORD="$PASS" otool decrypt --json --non-interactive secret.pdf
otool decrypt --prompt file1.docx file2.pdf           # prompt per file (TTY only)
otool decrypt --prompt-once file1.xlsx file2.xlsx     # one password for all (TTY only)
otool decrypt -p alpha -p beta a.docx b.pptx          # one password per file
otool decrypt --passwords-file pw.txt --from-list files.txt
```

| Option | Description |
|--------|-------------|
| `-p`, `--passwords` | Repeat for one password per input (same order), or give once for all files |
| `--passwords-file` | One password per line, matching input order (preserves leading/trailing spaces) |
| `--password-stdin` | Read password(s) from stdin: one line for all files or one per input (preserves leading/trailing spaces) |
| `--prompt` | Interactively prompt for **each** file's password (TTY only; rejected under `--non-interactive` or non-TTY) |
| `--prompt-once` | Prompt once and reuse for every file (TTY only; rejected under `--non-interactive` or non-TTY) |

Plain files are **skipped** by default (`--skip-plain`, default true). Use `--no-skip-plain` or `--skip-plain false` to error instead.

### `otool encrypt`

Encrypt plain `.docx` / `.pptx` / `.xlsx` (OOXML zip) or `.pdf` files with a password.

```bash
otool encrypt -p PASS plain.docx
otool encrypt -p PASS budget.xlsx
otool encrypt -p PASS report.pdf
printf '%s\n' "$PASS" | otool encrypt --password-stdin plain.docx
OTOOL_PASSWORD="$PASS" otool encrypt --json --non-interactive plain.docx
otool encrypt -p one -p two a.docx b.xlsx
otool encrypt --prompt files/*.pdf
```

Same password options as `decrypt` (`-p`, `--passwords-file`, `--password-stdin`, `OTOOL_PASSWORD`, `--prompt`, `--prompt-once`). Empty passwords are rejected (`EMPTY_PASSWORD`, exit code `2`).

Already-encrypted inputs fail with `ALREADY_ENCRYPTED` (exit code `1`).

### `otool rekey`

Decrypt with the old password and re-encrypt with a new one.

```bash
otool rekey --old-passwords old --new-passwords new file.docx
printf '%s\n' "$OLD" | OTOOL_NEW_PASSWORD="$NEW" otool rekey --old-password-stdin --json file.docx
OTOOL_PASSWORD="$OLD" OTOOL_NEW_PASSWORD="$NEW" otool rekey --non-interactive --json file.docx
otool rekey --old-password-prompt --new-password-prompt a.docx b.docx
otool rekey --old-passwords-file old.txt --new-passwords-file new.txt --from-list files.txt
otool rekey --prompt file.docx   # prompt once for old and new (TTY only)
```

Old/new password lists follow the same per-file rules as `-p` / `--passwords-file`. Non-interactive sources include `--old-password-stdin`, `--new-password-stdin` (mutually exclusive with each other since both read stdin), `OTOOL_PASSWORD` (old password), and `OTOOL_NEW_PASSWORD` (new password, must be non-empty). Use `--old-password-prompt` / `--new-password-prompt` for per-file interactive entry, or `-*-prompt-once` / `--prompt` to reuse one value per role.

### `otool metadata strip`

Remove metadata using **per-category toggles** (not preset "levels"). See [metadata-reference.md](metadata-reference.md) for what each flag removes across `.docx`, `.pptx`, `.xlsx`, and `.pdf`.

Default **on**: `--strip-core`, `--strip-app`, `--strip-custom`, `--strip-people`.

#### Shorthand groups (`-W` / `--with`, `--without`)

Use groups instead of many individual flags. Individual flags and `--keep-*` / `--no-strip-*` still override groups.

| Group | Enables |
|-------|---------|
| `props` | Core, app, custom docProps + thumbnail |
| `people` | Co-author / people parts |
| `review` | Comments, revisions, PPT tags, speaker notes |
| `media` | All embedded image/audio/video metadata |
| `images` | Image metadata + alt text + crop reset |
| `bindings` | `customXml/` parts |
| `privacy` | Same as `--strip-all` (except `--reset-crop`) |

Examples:

```bash
# Default document properties only
otool metadata strip report.docx

# Reviewer data + all embedded media (shorthand)
otool metadata strip -W review,media deck.pptx

# Full privacy scrub
otool metadata strip --privacy file.docx
# equivalent to:
otool metadata strip -W privacy file.docx

# Maximum scrub (includes custom XML and speaker notes)
otool metadata strip --strip-all file.docx

# All except comments
otool metadata strip --strip-all --keep-comments file.docx
otool metadata strip -W privacy --without review file.docx
```

Encrypted inputs require a password when needed: `-p`, `--passwords-file`, `--password-stdin`, `OTOOL_PASSWORD`, `--prompt`, or `--prompt-once` (same rules as `decrypt`).

By default, **encrypted inputs stay encrypted** in the output (metadata is stripped, then the OOXML package or PDF is re-encrypted with the same password). To write decrypted output instead, add **`--decrypt-output`**:

```bash
otool metadata strip -p SECRET locked.docx          # output still encrypted
otool metadata strip -p SECRET --decrypt-output locked.pdf
```

### `otool metadata show`

Display metadata in a human-readable report (or structured `data.reports` array under `--json`) for privacy review. **Read-only** - does not modify files or write `*.otool.*` outputs.

**Default:** show **all** categories (core/app/custom props, people, comments, revisions, embedded media, tags, custom XML, speaker notes, image descriptions, crops, thumbnail).

Use the **same category flags and shorthand groups** as `metadata strip` (`-W` / `--with`, `--without`, `--privacy`, `--strip-*`, `--keep-*`) to limit what appears in the report. For example, `--privacy` limits output to the same categories as `--strip-all`; `--without review` omits comments and revisions.

```bash
# Full metadata report
otool metadata show report.docx

# Structured JSON metadata report
otool metadata show --json report.docx

# Privacy-relevant categories only
otool metadata show --privacy deck.pptx

# Document properties + embedded media
otool metadata show -W props,media file.docx

# Encrypted file (password required, same as strip/decrypt)
otool metadata show -p SECRET locked.docx
```

Encrypted files without a password print encryption status only; provide `-p`, `--passwords-file`, `--password-stdin`, `OTOOL_PASSWORD`, or `--prompt` to decrypt and inspect package contents.

### `otool media` (`probe` | `show` | `strip`)

Inspect and losslessly strip metadata from **standalone media files** (images, audio, and video) in a dedicated domain lane strictly isolated from Office/PDF documents.

- **Supported extensions (28):**
  - Images: `.jpg`, `.jpeg`, `.png`, `.webp`, `.tiff`, `.tif`, `.gif`, `.bmp`, `.svg`, `.heic`, `.heif`, `.avif`
  - Audio: `.mp3`, `.flac`, `.ogg`, `.opus`, `.wav`, `.m4a`, `.aac`, `.wma`
  - Video: `.mp4`, `.m4v`, `.mov`, `.mkv`, `.webm`, `.avi`, `.mpg`, `.mpeg`
- **Strict domain isolation:**
  - Scanning directories or globs with `otool metadata strip` / `otool probe` only selects `.docx`/`.pptx`/`.xlsx`/`.pdf` and never touches standalone media files.
  - Scanning directories or globs with `otool media strip` / `otool media probe` only selects standalone media files and never touches Office/PDF documents.
  - Passing an explicit cross-domain file path (e.g. `otool metadata strip photo.jpg` or `otool media strip report.docx`) is refused with `DOMAIN_MISMATCH` (exit code `2`) without modifying disk.

Category filter flags on `otool media show` and `otool media strip` (default: all three categories enabled):

| Option | Description |
|--------|-------------|
| `--images` / `--no-images` | Include or exclude image files |
| `--audio` / `--no-audio` | Include or exclude audio files |
| `--video` / `--no-video` | Include or exclude video files |

When any positive flag (`--images`, `--audio`, `--video`) is given, only the requested categories are active (minus any `--no-*` overrides). Filtered-out media files are reported as `skipped`.

Examples:

```bash
# Probe standalone media files (read-only)
otool media probe photo.heic clip.mp4 song.flac
otool media probe --json ./photos/

# Inspect EXIF, GPS, XMP, SVG, ID3/Vorbis, and container metadata (read-only)
otool media show photo.jpg
otool media show --json diagram.svg

# Strip metadata from all media in a folder recursively (writes *.otool.<ext>)
otool media strip -r ./media/

# Strip photos only (skip audio and video)
otool media strip --images -r ./mixed-media/

# Strip images and audio, skip video
otool media strip --no-video -r ./mixed-media/

# Preflight dry-run without touching disk
otool --dry-run --json media strip photo.jpg clip.mp4
```

## Automation & scripting (`--json`, `--dry-run`, `--non-interactive`)

### Unified `--json` envelope

Every `--json` invocation (`capabilities`, `probe`, `metadata show`, `metadata strip`, `media probe`, `media show`, `media strip`, `encrypt`, `decrypt`, `rekey`, `--dry-run`, and top-level or argument parse errors) emits a single-line compact JSON object on `stdout` with the exact same 7 top-level keys:

```json
{"schema_version":"1","ok":true,"command":"metadata strip","dry_run":false,"exit_code":0,"data":{...},"error":null}
```

- `schema_version`: currently `"1"`.
- `ok`: `true` when `exit_code == 0`, otherwise `false`.
- `command`: canonical command name (`"capabilities"`, `"probe"`, `"decrypt"`, `"encrypt"`, `"rekey"`, `"metadata strip"`, `"metadata show"`, `"media probe"`, `"media show"`, `"media strip"`, or `"cli"` on unrecognized argument errors).
- `dry_run`: `true` when `--dry-run` was requested.
- `exit_code`: deterministic process exit code (`0`, `1`, `2`, or `3`).
- `data`: command payload (`CapabilitiesReport`, `DryRunPlan`, or `{summary, files, probes, media_probes?, reports?}`), or `null` on top-level/CLI errors.
- `error`: `null` on success, or structured `{code, category, message, hint}` on failure. Per-file failures inside `data.files[]` also include a structured `error` object.

In `--json` mode, diagnostic logs on `stderr` are disabled by default (0 bytes on `stderr`) unless you explicitly pass `-v`/`--verbose`, `--log-format text|json`, or set `RUST_LOG`.

### Preflight planning with `--dry-run`

Add `--dry-run` to any file-processing subcommand to compute planned `input -> output` paths and run preflight checks (format detection, encryption state, output collisions, and overwrite protection) **without writing files or creating output directories**:

```bash
otool --dry-run --json -o out/ metadata strip dir1/dup.docx dir2/dup.docx
otool --dry-run --json encrypt plain.docx
```

`--dry-run` uses the same deterministic exit codes as normal execution (`0` when ready/skipped, `1` for runtime/state errors such as `ALREADY_ENCRYPTED`, `2` for preflight/usage errors such as `OUTPUT_COLLISION`).

### Non-interactive and non-TTY fail-fast

- Passing `--non-interactive` rejects `--prompt` / `--prompt-once` (and rekey prompt flags) immediately with `INVALID_INPUT` (exit code `2`).
- Even without `--non-interactive`, if `stdin` is not a terminal (e.g. pipes, CI, or automated runners), `otool` **never** calls an interactive prompt and fails fast with `PASSWORD_REQUIRED` (exit code `2`).
- Supply credentials non-interactively via `--password-stdin`, `--old-password-stdin` / `--new-password-stdin`, `--passwords-file`, `OTOOL_PASSWORD`, `OTOOL_NEW_PASSWORD`, or `-p`.

### Token-efficient output (`--compact`, `--fields`, `--max-lines`, `--max-bytes`, `--full-out`)

- `--compact`: Emits single-line `k=v` records on `stdout` and concise single-line `error code=... category=... message=... hint=...` diagnostics on `stderr`.
- `--fields <CSV>`: Projects only the requested keys from `--json` `data` (preserving the 7-key envelope) or from `--compact` `k=v` records (e.g. `--fields summary.total,files.input,files.status`).
- `--max-lines <N>` / `--max-bytes <BYTES>` / `--full-out <PATH>`: Caps `stdout` size via two-level folding. When output exceeds the limit, `otool` writes the full payload to `--full-out` (or a temporary file if omitted) and prints a bounded summary containing `truncated=true`, counts, and `full_output_path`.

## Output naming

`report.docx` -> `report.otool.docx`, `budget.xlsx` -> `budget.otool.xlsx`, `document.pdf` -> `document.otool.pdf` (same directory, or `-o` for output dir). Inputs are never overwritten.

## Logging and user-visible output

| Mode | stdout | stderr (tracing) |
|------|--------|------------------|
| default | `ok input -> output`, probe lines, `metadata show` reports | `info`: start/ok per file; `warn`: skipped; `error`: failed; batch summary |
| `-v` | Same + indented `details` lines per file | `debug`/`info`: strip actions, media paths |
| `-q` | Suppressed (except `--json`) | `warn`/`error` only |
| `--json` | Single-line JSON envelope only | Silent by default (`--log-format off`); add `--log-format json -v` or `RUST_LOG` for structured stderr logs |

Each successful file includes a `details` array (also in JSON) describing actions taken, e.g. `core: cleared ...`, `media: stripped ...`.

## Password safety

- `-p` may appear in shell history and process listings; prefer `--password-stdin`, `OTOOL_PASSWORD` / `OTOOL_NEW_PASSWORD`, `--passwords-file`, or interactive `--prompt`
- Interactive prompts do not echo input
- Passwords are stored in zeroizing buffers and are redacted from logs, JSON output, error messages, and hints

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success (all files succeeded or were skipped) |
| 1 | Runtime, crypto, format, I/O, or mixed batch failure (e.g. `WRONG_PASSWORD`, `CORRUPT_FILE`, `ALREADY_ENCRYPTED`) |
| 2 | CLI usage error, missing/empty password, no inputs found, or preflight/safety error (e.g. `INVALID_INPUT`, `NO_INPUTS_FOUND`, `PASSWORD_REQUIRED`, `EMPTY_PASSWORD`, `OUTPUT_COLLISION`) |
| 3 | Operation cancelled (`CANCELLED`) |
