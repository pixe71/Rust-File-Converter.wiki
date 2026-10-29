# Troubleshooting

Start by expanding a failed result and reading its technical details. Use
**Copy error details** when reporting a conversion error.

Engine paths and availability can be checked through **Conversion engines**
on the main menu.

## Preparation cannot download an engine

Check the Internet connection, free disk space and access to the user storage
directory. Then use **Retry**.

A proxy, firewall or publisher outage can prevent access to the fixed download
URLs. Keep the reported error details if the problem persists.

A checksum mismatch prevents installation. Retry preparation rather than
running the rejected file or substituting an unverified executable.

## FFmpeg, FFprobe or Pandoc is missing or damaged

Open **Conversion engines**, check the selected path and use **Repair engines**
with an Internet connection.

If you supplied a custom tools/ folder or RFC_TOOLS_DIR, check that directory
as well. An invalid higher-priority file is not silently ignored.

Do not delete the whole engine storage directory as a routine repair step:
the application already provides a repair path that preserves older generations.

## Typst is missing or damaged

Re-extract the complete official Windows ZIP into a fresh folder and launch
the EXE together with its supplied tools/ directory.

Do not copy only the main EXE. The release's static Typst build and notices
are part of the package. **Repair engines** downloads FFmpeg/Pandoc, not Typst.

## PDF conversion fails

- Confirm that the input is DOCX or UTF-8 TXT.
- Check that both Pandoc and Typst are available.
- Expand the error and inspect the engine paths and detailed message.
- Restore the official package if its Typst file is invalid.

PDF-to-TXT/DOCX is not supported. A PDF renamed to .txt or .docx does not
become a supported input.

If DOCX-to-PDF fails, a simple TXT-to-PDF attempt can help distinguish general
engine failure from a document-specific problem.

## OGG conversion reports a missing encoder

OGG output requires the non-experimental `libvorbis` encoder. The pinned FFmpeg
build includes it.

Check the FFmpeg path in **Conversion engines**. If a custom FFmpeg is being
used, its build may not include this encoder. Review that configuration or
prepare/repair the pinned engine. The application does not use an experimental
Vorbis fallback.

## A selected file fails during conversion

Selection checks extension, existence, regular-file status and readability.
Decoding happens later. A corrupt file or a file with a misleading extension
can therefore be selected and still fail.

Check that the original opens in a suitable viewer/player, then inspect the
conversion details. Renaming an extension does not change a file's contents.

## A video codec or container is rejected

Try the default libx264 option with MP4 output for a normal encoding attempt.

If using `copy`, the destination container must support the source video
stream. Copy is not a universal way to change containers, and it does not copy
all audio/subtitle streams unchanged. Read FFmpeg's detailed cause.

## The output has a number in its name

This is expected collision protection:

```text
photo.jpg
photo (1).jpg
photo (2).jpg
```

The application preserves existing files and protects batch sources. Expand
the result and use **Copy output path** to identify the file that was generated.

## The Start button is unavailable

Check that:

1. At least one compatible file is selected.
2. A destination folder has been chosen.
3. Another batch is not already running.

Only one category and one conversion batch can be active at a time.

## The window does not close immediately

Normal closure waits for an active batch to finish. Version 1.1.0 does not
include conversion cancellation or a general conversion timeout.

Forced termination can leave an application-owned staging directory.
Do not delete unrelated temporary files or interrupt another application.

## Image appearance or document layout changes

Static image conversions do not preserve animation, EXIF/ICC metadata or
automatic EXIF orientation. JPEG does not preserve transparency.

Document conversion through Pandoc can change page layout and formatting.
See [Supported conversions](https://github.com/pixe71/Rust-File-Converter/wiki/Supported-Conversions)
for the current limitations.

## Report a reproducible issue

Open a [GitHub issue](https://github.com/pixe71/Rust-File-Converter/issues)
and include:

- Application version and Windows/platform version.
- Input and output formats and the selected options.
- The steps needed to reproduce the problem.
- The short error and copied technical details.
- The selected engine paths/origins when relevant.

Review copied diagnostics for private file or account names before posting.
