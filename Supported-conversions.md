# Supported conversions

These formats are offered by Rust File Converter 1.1.0. Input acceptance and
output availability are separate; an accepted extension does not guarantee
that every file or every codec/container combination can be converted.

## Format overview

| Category | Accepted inputs | Outputs | Engine |
|---|---|---|---|
| Images | JPG/JPEG, PNG, BMP, GIF, WebP, ICO | JPG, PNG, BMP, GIF, WebP, ICO | Native Rust image crate |
| Audio | MP3, WAV, OGG, FLAC, M4A, AAC | MP3, WAV, OGG, FLAC, AAC | FFmpeg |
| Video | MP4, MKV, AVI, MOV, WebM | MP4, MKV, AVI, MOV | FFmpeg |
| Documents | DOCX, UTF-8 TXT | TXT, DOCX, PDF | Pandoc; PDF also uses Typst |

M4A and WebM are inputs only. PDF is an output only.

## Images

### Common examples

- PNG to JPG.
- JPG to PNG.
- A large PNG or JPG to ICO.
- WebP to PNG.

### Output behavior

JPEG uses the image crate's default quality; the interface does not expose a
JPEG quality slider. WebP output uses lossless encoding.

ICO output is centered on a transparent 256 x 256 canvas. Large images are
reduced while keeping their proportions; small images are not enlarged.

### Limitations

- Animated images are converted as static images.
- EXIF/ICC metadata is not preserved.
- EXIF orientation is not automatically applied.
- Output formats without alpha, such as JPEG, discard transparency.
- General image resizing controls are not exposed by the current interface.

Use PNG or another suitable alpha-capable format when transparency matters.

## Audio

### MP3 and AAC

The bitrate selector offers:

```text
64k / 128k / 192k / 256k / 320k
```

The selected value is passed to FFmpeg for MP3/AAC output. A larger bitrate
usually increases file size; conversion cannot restore information already
lost from the source.

### WAV and FLAC

The bitrate selector does not apply to these outputs. Producing a lossless
output from a lossy source does not recover the source's original quality.

### OGG

OGG output explicitly uses the non-experimental `libvorbis` encoder, with
variable bitrate quality 5. The MP3/AAC bitrate selector does not apply.

The pinned FFmpeg build provides this encoder. A custom FFmpeg build without
it produces an explicit error rather than selecting an experimental fallback.

## Video

The video codec choices are:

| Choice | Behavior |
|---|---|
| `libx264` | Encode video as H.264 |
| `libx265` | Encode video as H.265/HEVC |
| `copy` | Copy the video stream without re-encoding it |

`copy` applies to video only. Audio handling and stream selection follow
FFmpeg defaults. It is not an option to copy every stream unchanged.

The destination container must support the chosen video stream. A supported
output extension does not mean that every codec works inside that container.
FFmpeg details explain incompatible combinations or missing encoders.

The current interface does not expose advanced audio-track selection, subtitle
handling, codec profiles or general video resizing controls.

## Documents

### TXT and DOCX

TXT input must be UTF-8 and is interpreted as Markdown. Headings or other
Markdown syntax can therefore affect DOCX/PDF formatting.

TXT output explicitly uses Pandoc's plain-text writer. It is not Markdown
renamed to .txt. DOCX-to-TXT keeps text rather than the original page layout.

### PDF

PDF generation uses Pandoc's Typst writer and the resolved Typst executable.
The official Windows package supplies Typst, so MiKTeX/LaTeX is not required.

DOCX-to-PDF can change pagination, fonts or layout. Complex Word features are
not guaranteed to survive conversion unchanged.

### Not supported

- PDF input or PDF-to-TXT/DOCX.
- OCR of scanned documents.
- Conversion through LibreOffice.
- Additional input formats merely because Pandoc supports them outside this app.

See [Conversion engines](https://github.com/pixe71/Rust-File-Converter/wiki/Conversion-Engines)
for setup, or [Troubleshooting](https://github.com/pixe71/Rust-File-Converter/wiki/Troubleshooting)
if a conversion fails.
