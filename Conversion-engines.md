# Conversion engines

Rust File Converter runs conversions locally. Its external engines are
separate programs started by the application.

## Engines in version 1.1.0

| Engine | Pinned version | Purpose | Official Windows setup |
|---|---|---|---|
| FFmpeg | 9.0.2 essentials | Audio and video conversion | Prepared after consent |
| FFprobe | 9.0.2 essentials | Media tool availability/diagnostics | Prepared with FFmpeg |
| Pandoc | 3.13 | Document conversion | Prepared after consent |
| Typst | 0.15.1 | PDF generation | Supplied in tools/typst.exe |

FFprobe is detected, but this version does not offer an advanced media
inspection screen.

Images use the native image crate and need none of these executables.

## First preparation

If engines are missing, the application asks before making large downloads.
Choose **Download & Continue** to prepare them or **Cancel** to continue with
native images.

Downloads use fixed versions and URLs. SHA-256 is checked before extraction
or execution. The installer checks the expected binaries, notices,
architecture, versions and FFmpeg capabilities before activating an installation.

Downloaded engines live under:

```text
%LOCALAPPDATA%\RustFileConverter\tools\
```

The 1.1.0 initial FFmpeg/Pandoc downloads total approximately 158 MB and occupy
approximately 450 MB after installation, excluding conversion outputs and
temporary working space. Typst remains beside the application.

No administrator rights, PATH changes or external installation commands are
needed for normal Windows release use.

## Check which engines are used

From the main menu, expand **Conversion engines** and choose **Check engines**.

The diagnostic identifies availability, selected paths and origins:

- **Bundled**: found beside the application in tools/.
- **Managed**: installed in the user's application storage.
- **Configured**: selected through RFC_TOOLS_DIR.
- **Path**: found through the system PATH.

Checking engines does not download updates.

## Resolution order

| Engine | Search order |
|---|---|
| Typst | Adjacent tools/typst.exe, managed storage, RFC_TOOLS_DIR, PATH |
| FFmpeg / FFprobe / Pandoc | Managed storage, adjacent tools/, RFC_TOOLS_DIR, PATH |

The adjacent tools/ directory is located relative to the running executable,
not its current working directory. Windows bundled Typst must match the approved
static build hash.

An invalid higher-priority engine is reported rather than silently replaced
by a different available version.

## Offline operation

After successful setup, startup and conversion reuse existing engines without
online update checks. No automatic engine updater is included in 1.1.0.

For a first launch without Internet, the required engines must already be
available through a complete local setup. Downloading only the main release ZIP
does not provide offline first-time FFmpeg/Pandoc preparation.

## Repair engines

1. Open **Conversion engines**.
2. Choose **Repair engines**.
3. Review the download information and confirm preparation.
4. Wait until validation and activation finish.

Repair prepares new FFmpeg/Pandoc generations. Failure before activation
preserves the previous installation; it does not remove the previous generation.

Older generations are retained because another process may still use them.
A full repair can therefore add approximately 450 MB. Automatic cleanup of
old generations is not implemented in this version.

Bundled Typst is not replaced or downloaded by repair. If it is missing or
damaged, restore the complete official ZIP, including tools/ and its notices.

## Third-party licenses

The main application retains its MIT license. FFmpeg, Pandoc, Typst and their
components retain their own terms and original notices.

See [THIRD-PARTY-NOTICES.md](https://github.com/pixe71/Rust-File-Converter/blob/main/THIRD-PARTY-NOTICES.md)
for versions, origins and notice locations, and
[Development](https://github.com/pixe71/Rust-File-Converter/wiki/Development)
for source-build configuration.
