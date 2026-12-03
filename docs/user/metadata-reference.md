# Metadata toggles reference

This document lists **every metadata category** `otool` can remove from `.docx`, `.pptx`, `.xlsx`, and `.pdf`, what each CLI flag deletes, and default options. OOXML coverage is based on [ECMA-376 / ISO 29500](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/) OPC package parts and common Office practice; PDF coverage targets standard `/Info` dictionaries and XMP `/Metadata` streams.

See also: [Command reference](commands.md) | [中文元数据参考](metadata-reference.zh-CN.md)

## Summary defaults

| CLI flag | Default | docx | pptx | xlsx | pdf |
|----------|:-------:|:----:|:----:|:----:|:---:|
| `--strip-core` / `--no-strip-core` | **ON** | Yes | Yes | Yes | Yes (1) |
| `--strip-app` / `--no-strip-app` | **ON** | Yes | Yes | Yes | Yes (1) |
| `--strip-custom` / `--no-strip-custom` | **ON** | Yes | Yes | Yes | Yes (1) |
| `--strip-people` / `--no-strip-people` | **ON** | Yes | Yes | Yes | - |
| `--strip-comments` / `--keep-comments` | OFF | Yes | Yes | Yes | - |
| `--strip-revisions` / `--keep-revisions` | OFF | Yes | Yes | Yes | - |
| `--strip-media-meta` / `--keep-media-meta` | OFF | Yes | Yes | Yes | - |
| `--strip-image-meta` / `--keep-image-meta` | OFF | Yes | Yes | Yes | - |
| `--strip-audio-meta` / `--keep-audio-meta` | OFF | Yes | Yes | Yes | - |
| `--strip-video-meta` / `--keep-video-meta` | OFF | Yes | Yes | Yes | - |
| `--strip-image-desc` / `--keep-image-desc` | OFF | Yes | Yes | Yes | - |
| `--reset-crop` | OFF | Yes | Yes | Yes | - |
| `--strip-thumbnail` / `--keep-thumbnail` | OFF | Yes | Yes | Yes | - |
| `--strip-tags` / `--keep-tags` | OFF | - | Yes | - | - |
| `--strip-custom-xml` / `--keep-custom-xml` | OFF | Yes | Yes | Yes | - |
| `--strip-speaker-notes` / `--keep-speaker-notes` | OFF | - | Yes | - | - |
| `--strip-all` | enables all above | Yes | Yes | Yes | Yes |

(1) On `.pdf`, `--strip-core`, `--strip-app`, and `--strip-custom` control clearing the PDF `/Info` dictionary and XMP `/Metadata` stream; see [PDF metadata](#pdf-metadata-info-and-xmp-metadata) below.

`--strip-all` turns every category **on** except `--reset-crop` (still opt-in).

### Shorthand groups (`-W` / `--with`, `--without`, `--privacy`)

| Group | Enables |
|-------|---------|
| `props` | `--strip-core`, `--strip-app`, `--strip-custom`, `--strip-thumbnail` |
| `people` | `--strip-people` |
| `review` | Comments, revisions, tags, speaker notes |
| `media` | All embedded image/audio/video metadata |
| `images` | Image metadata + descriptions + `--reset-crop` |
| `bindings` | `--strip-custom-xml` |
| `privacy` | Same as `--strip-all` |

Individual `--strip-*` / `--keep-*` flags override groups. See [commands.md](commands.md).

---

## Package-level properties (OOXML)

### `--strip-core` -> `docProps/core.xml`

Clears **Dublin Core / OPC core properties** (ECMA-376 Section 15.2.12.1):

| Element | Typical content |
|---------|-----------------|
| `dc:creator` | Original author |
| `cp:lastModifiedBy` | Last editor |
| `dcterms:created` / `dcterms:modified` | Timestamps |
| `dcterms:lastPrinted` | Last print time |
| `cp:revision` | Revision counter |
| `dc:title`, `dc:subject`, `dc:description` | Title, subject, comments |
| `cp:keywords`, `cp:category`, `cp:contentStatus` | Keywords, category, status |
| `dc:identifier`, `dc:language`, `cp:version`, `dc:type` | ID, language, version, content type |

The part file remains; listed elements are removed.

### `--strip-app` -> `docProps/app.xml`

Clears **extended application properties** (ECMA-376 Section 22.2):

| Element | docx | pptx | Typical content |
|---------|:----:|:----:|-----------------|
| `Application`, `AppVersion` | Yes | Yes | Creating app name/version |
| `Company`, `Manager` | Yes | Yes | Organization, manager |
| `Template`, `TotalTime` | Yes | Yes | Template name, edit minutes |
| `Pages`, `Words`, `Characters`, `CharactersWithSpaces` | Yes | Yes | Document statistics |
| `Lines`, `Paragraphs` | Yes | Yes | Word stats |
| `Slides`, `HiddenSlides`, `Notes`, `PresentationFormat`, `MMClips` | - | Yes | Deck statistics |
| `HyperlinkBase`, `HLinks`, `LinksUpToDate`, `HyperlinksChanged` | Yes | Yes | Hyperlink metadata |
| `HeadingPairs`, `TitlesOfParts` | Yes | Yes | Part title vectors |
| `DocSecurity`, `DigSig`, `SharedDoc`, `ScaleCrop` | Yes | Yes | Security / signature / shared flags |

### `--strip-custom` -> `docProps/custom.xml`

Removes the entire **custom properties** part (user-defined name/value pairs, e.g. "Department", "Generator").

### `--strip-thumbnail` -> `docProps/thumbnail.emf`

Removes the optional **document preview thumbnail**.

### `--strip-custom-xml` -> `customXml/*`

Removes all **Custom XML parts** and related items under `customXml/`. These may store add-in bindings, XML mappings, or third-party payloads. **Warning:** can break documents that depend on custom XML.

---

## Collaboration & review

### `--strip-people` -> `word/people.xml`, `ppt/people.xml`, `xl/people.xml`, `xl/persons/*`

Removes **co-author / presence** and spreadsheet person parts (Office 2013+).

### `--strip-comments`

Removes comment-related parts:

| Part pattern | docx | pptx | xlsx |
|--------------|:----:|:----:|:----:|
| `word/comments*.xml`, `word/commentsExtended.xml`, `word/commentsIds.xml`, `word/commentsExtensible.xml` | Yes | - | - |
| `word/people.xml` (if only comments-related) | (use `--strip-people`) | - | - |
| `ppt/comments/*.xml`, `ppt/commentAuthors.xml` | - | Yes | - |
| `xl/comments*.xml`, `xl/threadedComments/*` | - | - | Yes |
| `*commentAuthors.xml` | Yes | Yes | - |

Removes reviewer names, comment text, timestamps, and author colour tables.

### `--strip-revisions`

Strips **track-changes author metadata** from XML under `word/*`, `ppt/*`, and `xl/*`:

- Word: `w:author`, `w:date` on insert/delete/move markup
- PowerPoint: `p:author` where present
- Excel: shared-workbook revision headers/logs (`xl/revisions/*` and author/date attributes)

Does **not** accept or reject revisions; only removes identifying attributes from markup.

---

## PowerPoint-specific

### `--strip-tags` -> `ppt/tags/*`

Removes **custom tag parts** attached to slides/shapes via relationships (name/value pairs stored outside slide XML).

### `--strip-speaker-notes` -> `ppt/notesSlides/*`, `ppt/notesMasters/*`

Removes **speaker notes** parts (text under slides, often used for presenter notes and internal commentary). This removes content parts, not just properties.

---

## PDF metadata (`/Info` and XMP `/Metadata`)

For `.pdf` files, `otool` inspects and strips standard PDF document metadata:

- **Document `/Info` dictionary**: standard keys (`Title`, `Author`, `Subject`, `Keywords`, `Creator`, `Producer`, `CreationDate`, `ModDate`, `Trapped`) and custom `/Info` entries.
- **XMP `/Metadata` stream**: the catalog `/Metadata` XML packet (Dublin Core, XMP basic, PDF/Producer fields).

When `--strip-core`, `--strip-app`, or `--strip-custom` (or `-W props` / `--strip-all` / `--privacy`) are enabled, matching `/Info` entries and the XMP `/Metadata` stream are cleared without altering page content. Encrypted PDFs remain encrypted unless `--decrypt-output` is specified.

---

## Drawings & embedded objects (OOXML)

### `--strip-image-desc`

Removes **`descr` and `title` attributes** on drawing non-visual properties (`cNvPr`, etc.) - alt text and titles on images/shapes.

### `--reset-crop`

Removes **`<a:srcRect .../>` crop rectangles** from drawing markup (resets displayed crop to full image bounds).

---

## Embedded media (`word/media/`, `ppt/media/`, `xl/media/`)

### Shorthand: `-W media` / `--with media`

Equivalent to enabling `--strip-image-meta`, `--strip-audio-meta`, and `--strip-video-meta` together. See [Command reference](commands.md#shorthand-groups--w---with---without) for all groups.

### `--strip-media-meta`

Strips **all supported** embedded binary metadata (equivalent to enabling image + audio + video together).

Stripping is **lossless**: pixel/audio/video streams are not re-encoded; only metadata containers are removed (same approach as [mat2](https://github.com/jvoisin/mat2) and [cleanfile](https://github.com/halfmoonai/cleanfile)).

### `--strip-image-meta`

| Format | Removed |
|--------|---------|
| JPEG (`.jpg`, `.jpeg`) | APP1-APP15 (EXIF, GPS, XMP, ICC, IPTC), COM comments; keeps JFIF APP0 |
| PNG (`.png`) | `tEXt`, `zTXt`, `iTXt`, `eXIf`, `tIME`, `dSIG`, `iCCP` |
| GIF (`.gif`) | Comment and application extensions |
| WebP (`.webp`) | `EXIF`, `XMP`, `iccp` RIFF chunks |
| TIFF (`.tiff`, `.tif`) | Privacy IFD tags (Artist, GPS pointers, Software, etc.) |
| BMP (`.bmp`) | Embedded ICC/XMP profile tail (when present) |
| SVG (`.svg`) | `<metadata>`, `<desc>`, XML comments, editor namespace declarations/attributes (`inkscape:*`, `sodipodi:*`, `sketch:*`, `figma:*`) |
| HEIC / HEIF / AVIF (`.heic`, `.heif`, `.avif`) | ISOBMFF `meta` EXIF/XMP items (`iinf`/`iloc`/`iref`) scrubbed and zeroed in place without shifting primary image `iloc` offsets; top-level XMP `uuid`/`udta` removed |

### `--strip-audio-meta`

| Format | Removed |
|--------|---------|
| MP3 (`.mp3`) | ID3v2 tags, ID3v1 footer |
| WAV (`.wav`) | `LIST`/`INFO`, `id3`, `bext`, `DISP`, `JUNK` chunks |
| FLAC (`.flac`) | All metadata blocks except mandatory STREAMINFO |
| M4A / AAC / OGG / Opus / WMA | Tags via [lofty](https://crates.io/crates/lofty) (Vorbis comment, iTunes atoms, etc.) |

### `--strip-video-meta`

| Format | Removed |
|--------|---------|
| MP4 / M4V / MOV | `meta`, `udta`, `uuid`, location/GPS atoms (recursive in `moov`) |
| MKV / WebM | Tags and attachments elements |
| AVI | RIFF `INFO`/`LIST` metadata chunks |
| MPEG-PS (`.mpg`, `.mpeg`) | No standard metadata container (unchanged) |

Unsupported extensions are reported in `probe` and listed in batch `details` as skipped.

---

## Standalone media files (`otool media`)

Standalone images, audio, and video are processed through the dedicated `otool media` subcommands (`media probe`, `media show`, `media strip`) and the Desktop **Media Cleaner** lane - completely isolated from Office/PDF documents so batch jobs never accidentally touch the wrong domain.

- **Structured inspection (`media show`):** parses and displays EXIF IFD0/ExifIFD/GPS tags (camera make/model, lens, timestamps, GPS coordinates), XMP packets, SVG metadata/editor attributes, ID3/Vorbis/iTunes audio tags, and ISOBMFF/RIFF/Matroska container fields.
- **Lossless stripping (`media strip`):** reuses the exact pure-Rust engines above across all 28 supported extensions, writing `*.otool.<ext>` outputs and skipping already-clean files without touching original inputs.
- **Category filtering:** use `--images`, `--audio`, `--video`, or `--no-images` / `--no-audio` / `--no-video` to scope stripping (all three enabled by default).

---

## Coverage matrix

Categories **in scope** for this project:

| Category | Handled |
|----------|:-------:|
| Core / app / custom docProps (OOXML) | Yes |
| PDF `/Info` dictionary & XMP `/Metadata` | Yes |
| Thumbnail | Yes |
| People / co-authors | Yes |
| Comments & comment authors | Yes |
| Revision author attributes | Yes |
| PPT tags & speaker notes | Yes |
| Custom XML parts | Yes |
| Image alt text / crop | Yes |
| Embedded media container metadata | Yes |

**Out of scope** (by design):

| Category | Reason |
|----------|--------|
| Legacy `.doc` / `.ppt` / `.xls` binary | Not OOXML |
| Macro-enabled `.docm` / `.pptm` / `.xlsm` | Not supported formats |
| IRM / rights management | Not supported |
| `vbaProject.bin` macros | Out of scope |
| Document body text (slide text, paragraphs, worksheet cells, PDF page streams) | Content, not metadata - except speaker notes when `--strip-speaker-notes` |
| Theme / font table (`theme/`, `fontTable.xml`) | Formatting, not personal metadata |

---

## Examples

```bash
# Privacy-focused scrub for sharing a Word report
otool metadata strip --strip-all --reset-crop report.docx

# PowerPoint: remove reviewer trail but keep slide notes
otool metadata strip --strip-all --keep-speaker-notes deck.pptx

# Excel: strip default document properties and comments
otool metadata strip -W props --strip-comments budget.xlsx

# PDF: strip /Info and XMP metadata while preserving encryption
otool metadata strip -p SECRET locked.pdf

# Only organization fields (defaults)
otool metadata strip contract.docx

# Inspect before stripping
otool probe --json deck.pptx | jq '.probes[0] | {comments, tags, speaker_notes: .has_speaker_notes}'
```
