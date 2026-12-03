# Office ToolBox - otool

[![SPDX: GPL-3.0-or-later](https://img.shields.io/badge/SPDX-GPL--3.0--or--later-blue.svg)](LICENSE)

Batch command-line tool and desktop application for **Word (`.docx`)**, **PowerPoint (`.pptx`)**, **Excel (`.xlsx`)**, **PDF (`.pdf`)**, and **standalone media files** (images, audio, and video): decrypt, encrypt, rekey, inspect metadata for privacy review, and strip metadata by category - with strict domain isolation between Office/PDF documents and standalone media so batch jobs never accidentally touch the wrong file type. Outputs default to **`*.otool.ext`** beside the original file (inputs are never overwritten).

English | [简体中文](README.zh-CN.md)

## Quick start

```bash
cargo build --release
./target/release/otool --help

# Office & PDF lane
otool probe report.docx
otool metadata show budget.xlsx
otool metadata strip report.pdf
otool decrypt -p 'secret' locked.docx
otool encrypt -p 'secret' draft.xlsx

# Standalone Media Cleaner lane (strictly isolated from Office/PDF)
otool media probe photo.heic clip.mp4
otool media show photo.jpg
otool media strip --images ./photos/
```

## Features

- Office & PDF subcommands: `probe`, `decrypt`, `encrypt`, `rekey`, `metadata show`, `metadata strip`
- Standalone Media subcommands: `media probe`, `media show`, `media strip` (`--images`, `--audio`, `--video`, `--no-*`)
- Strict domain isolation: Office/PDF and standalone Media operate in separate CLI subcommands and separate Desktop lanes; explicit cross-domain inputs are refused with `DOMAIN_MISMATCH` (exit code `2`)
- Office & PDF formats: OOXML (`.docx`, `.pptx`, `.xlsx`) and standard password-protected PDF (`.pdf`)
- Standalone media formats: 28 extensions across images (`jpg/jpeg`, `png`, `webp`, `tiff/tif`, `gif`, `bmp`, `svg`, `heic/heif`, `avif`), audio (`mp3`, `flac`, `ogg/opus`, `wav`, `m4a/aac`, `wma`), and video (`mp4/m4v`, `mov`, `mkv`, `webm`, `avi`, `mpg/mpeg`)
- Batch inputs: multiple paths, directories (`-r`), globs, `--from-list`
- Metadata: per-category toggles with format-specific coverage (see [metadata reference](docs/user/metadata-reference.md)); `metadata show` prints document, PDF `/Info` & XMP `/Metadata`, and embedded media fields, while `media show` inspects EXIF, GPS, XMP, SVG, ID3/Vorbis, and container atoms
- Embedded media metadata under `word/media/`, `ppt/media/`, and `xl/media/`
- Desktop UI: cross-platform Pure-Rust Native Shell (NSH) app under `apps/desktop/` with native GTK4/Win32/AppKit rendering, OKLCH adaptive Material 3 + WinUI 3 styling, and top-level `Office & PDF` | `Media Cleaner` lane switcher
- `--json` for scripting; structured `details` on each file result
- Leveled logging: `-v` / `-q`, or `RUST_LOG=otool=debug`

## Documentation

| Document                                                           | Description                                         |
| ------------------------------------------------------------------ | --------------------------------------------------- |
| [docs/user/commands.md](docs/user/commands.md)                     | Command reference                                   |
| [docs/user/metadata-reference.md](docs/user/metadata-reference.md) | Metadata toggles, defaults, and format coverage     |

## Build & test

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace -- -D warnings

# Or run repository gates & Pure-Rust NSH desktop targets via Makefile
make check
make desktop-test
make desktop-lint
make desktop-dev
```

## License

SPDX: [GPL-3.0-or-later](https://spdx.org/licenses/GPL-3.0-or-later.html)

Licensed under the [GNU General Public License v3.0 or later](LICENSE). The full license text is also in [COPYING](COPYING) and [LICENSES/GPL-3.0-or-later.txt](LICENSES/GPL-3.0-or-later.txt).