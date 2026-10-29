# Rust File Converter

Rust File Converter is a desktop application for converting images, audio,
video and documents. It is written in Rust and uses an eframe/egui interface.

![Rust File Converter screenshot](https://raw.githubusercontent.com/pixe71/Rust-File-Converter/main/screen.png)

## Start here

| Page | What you will find |
|---|---|
| [Getting started](https://github.com/pixe71/Rust-File-Converter/wiki/Getting-Started) | Download, first launch and your first batch |
| [Supported conversions](https://github.com/pixe71/Rust-File-Converter/wiki/Supported-Conversions) | Formats, available options and limitations |
| [Conversion engines](https://github.com/pixe71/Rust-File-Converter/wiki/Conversion-Engines) | Automatic setup, offline use and repair |
| [Troubleshooting](https://github.com/pixe71/Rust-File-Converter/wiki/Troubleshooting) | Common errors and how to investigate them |
| [Development](https://github.com/pixe71/Rust-File-Converter/wiki/Development) | Source builds, architecture and checks |

## What can it do?

- Convert several files in one batch.
- Add files through a file dialog or drag and drop.
- Ignore duplicate selections, including aliases of the same file.
- Remove individual files before conversion.
- Choose the destination folder explicitly.
- Show batch progress and an individual result for each file.
- Protect source files and existing outputs by choosing unused output names.

Images are converted natively. Audio and video use FFmpeg. Documents use
Pandoc, with Typst for PDF generation.

## Windows setup

Download the official Windows x64 ZIP, extract it completely and launch
`File_Converter_V1.1.0.exe`.

Typst is included in the package. Missing FFmpeg/FFprobe and Pandoc are prepared
after your consent. No administrator rights, manual engine installation or
PATH configuration are needed. An Internet connection is needed for the first
preparation of missing engines; afterwards they remain available offline.

See [Getting started](https://github.com/pixe71/Rust-File-Converter/wiki/Getting-Started)
for the complete walkthrough.

## How your files are handled

Conversions run locally. Files being converted are not uploaded.

If an output name is already used, the application chooses a numbered name
such as `photo (1).jpg`. Multi-dot names are preserved:
`photo.v1.png` becomes `photo.v1.jpg`.

A conversion writes to application-owned staging before publishing the final
output after success and basic validation.

## Scope of version 1.1.0

The current interface works with one category and one batch at a time.
Images are static; animation and metadata are not preserved.
PDF is an output format only. There is no OCR, cloud conversion, command-line
interface or persistent conversion history.

The official automatic engine setup is for Windows x64. Linux/macOS source
builds require locally available conversion engines.

## Project and license

- [Source repository](https://github.com/pixe71/Rust-File-Converter)
- [Downloads and releases](https://github.com/pixe71/Rust-File-Converter/releases)
- [Changelog](https://github.com/pixe71/Rust-File-Converter/blob/main/CHANGELOG.md)
- [Report an issue](https://github.com/pixe71/Rust-File-Converter/issues)

Rust File Converter uses the MIT license. Separate engine and asset licenses
also apply; see the project's
[third-party notices](https://github.com/pixe71/Rust-File-Converter/blob/main/THIRD-PARTY-NOTICES.md).
