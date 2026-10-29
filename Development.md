# Development

This page introduces the source layout and development workflow for version
1.1.0. The normal Windows user setup is described in
[Getting started](https://github.com/pixe71/Rust-File-Converter/wiki/Getting-Started).

## Technologies

- Rust.
- eframe/egui 0.29 for the desktop interface.
- image for native image conversion.
- std::thread and standard channels for background work.
- FFmpeg for audio/video, Pandoc for documents and Typst for PDF.
- ureq for HTTPS provisioning, SHA-256 checks and ZIP extraction.

## Build and run

Install Rust and the platform's required build tools, then run:

```bash
git clone https://github.com/pixe71/Rust-File-Converter.git
cd Rust-File-Converter
cargo run --release --locked
```

To build without launching:

```bash
cargo build --release --locked
```

The Windows executable is target/release/file_converter.exe. On Linux/macOS
the filename has no .exe suffix.

MSVC builds require C++ Build Tools and a Windows SDK. Linux desktop builds
need the development libraries listed in .github/workflows/rust.yml and a
working XDG Desktop Portal for RFD at runtime. macOS builds need Xcode
command-line tools. Automatic engine downloads are currently Windows x64 only.

## Make engines available

Engines may be found through managed storage, tools/ beside the executable,
an absolute RFC_TOOLS_DIR or PATH. Supplied Windows Typst has special priority
and hash validation; see
[Conversion engines](https://github.com/pixe71/Rust-File-Converter/wiki/Conversion-Engines).

The repository's tools/ folder is not searched merely because cargo run uses
the repository as its working directory. Copy tools/ beside the built EXE or
configure RFC_TOOLS_DIR with the absolute developer tools directory.

For pinned Windows development tools:

1. Follow the [static Typst build guide](https://github.com/pixe71/Rust-File-Converter/blob/main/docs/typst-build.md).
2. Run `py -3 scripts/package_windows.py prepare`.
3. Configure the resulting developer tools directory.

Python is used by development/build scripts, not required by normal users.

## Source layout

| Path | Role |
|---|---|
| src/main.rs | Application startup and window |
| src/gui.rs | Interface, selection controls and results |
| src/selection.rs | Shared input checks and indexed deduplication |
| src/job.rs | Worker jobs, JobId and result events |
| src/output.rs | Naming, staging and final publication |
| src/converters/ | Conversion commands and native image handling |
| src/tools.rs | Executable lookup and launch checks |
| src/engines.rs | Download, verification and atomic installation |

Conversion options and input/output lists are defined in src/converters/mod.rs.
Keep advertised formats aligned with those lists and the actual engines.

## Standard validation

```text
cargo fmt --all -- --check
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo build --release --locked
git diff --check
py -3 scripts/test_package_windows.py
```

Ordinary Rust/Python tests use temporary files, synthetic archives or a loopback
mock. They do not require real engines or public Internet downloads.
Real-engine integration tests are opt-in and ignored by the ordinary test run.

## Explicit integration tests

With the required engines available:

```text
cargo test --locked --test external_engines txt_docx_plain_txt -- --ignored
cargo test --locked --test external_engines document_pdf_output -- --ignored
cargo test --locked --test bundled_tools portable_engines_work_without_path -- --ignored --exact --nocapture
cargo test --locked --test provisioning automatic_provisioning_with_empty_path -- --ignored --exact --nocapture
```

The portable test relocates tools and empties PATH. The provisioning test uses
isolated storage, downloads the real FFmpeg/Pandoc archives and checks offline
reuse and repair. Use fresh test storage, not an existing user installation.

## Windows release package

After building the approved static Typst and the main application:

```text
py -3 scripts/package_windows.py package
```

The script creates the Windows ZIP and SHA256SUMS.txt under dist/. Existing
outputs are not overwritten. It includes Typst and its required notices/source
inclusions, not FFmpeg/Pandoc binaries.

The [packaging guide](https://github.com/pixe71/Rust-File-Converter/blob/main/docs/packaging.md)
describes the full checks and layout. Engine lock files, original licenses and
binary inputs remain at their code/script-defined locations.

Packaging does not create a Git commit, tag or GitHub Release.
