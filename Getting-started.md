# Getting started

This guide covers the official Windows x64 release of Rust File Converter 1.1.0.

## 1. Download and extract

1. Open [GitHub Releases](https://github.com/pixe71/Rust-File-Converter/releases).
2. Download `Rust-File-Converter-v1.1.0-win64.zip`.
3. Extract the entire ZIP into a folder you can access.
4. Keep `File_Converter_V1.1.0.exe` and its supplied `tools/` folder together.

Launch the EXE from the extracted folder. Do not run it directly inside the ZIP.

The accompanying `SHA256SUMS.txt` is optional for normal use. It contains the
ZIP's SHA-256 fingerprint so that you can check that your downloaded archive
matches the published reference.

## 2. Prepare the engines

On first launch, the application checks its conversion engines in the background.

If preparation is needed:

1. Read the download information.
2. Click **Download & Continue**.
3. Wait for FFmpeg/FFprobe and Pandoc to become available.
4. Continue when setup has finished.

Typst is already supplied for PDF generation. The application does not need
administrator rights or a PATH change. Initial preparation downloads about
158 MB with the pinned 1.1.0 engine archives; allow additional disk space for
extraction and installation.

If you choose **Cancel**, native image conversion remains available.
You can return to **Conversion engines** to prepare the missing engines later.

See [Conversion engines](https://github.com/pixe71/Rust-File-Converter/wiki/Conversion-Engines)
for offline use and storage details.

## 3. Select a category and files

Choose **IMAGES**, **AUDIO**, **VIDEO** or **DOCUMENTS** from the menu.

Use **Add Files**, or drop local files into the window. You can add several
files. Duplicate selections are ignored.

- Use the **×** button beside a file to remove it.
- Use **Clear All** to empty the selection before starting.
- Check any messages about unsupported or unreadable files.

Each batch belongs to one category. If you drop mixed categories onto the
menu, the first admissible category is chosen and files from other categories
are refused individually. Use separate batches for different categories.

Adding a file checks basic eligibility and readability. Its real contents
are decoded during conversion, so a corrupt file can still fail later.

## 4. Choose options and destination

Select an output **Format** in the settings panel.

Audio offers a bitrate selector for MP3/AAC. Video offers a video codec
selector. Available choices are explained in
[Supported conversions](https://github.com/pixe71/Rust-File-Converter/wiki/Supported-Conversions).

Click **Choose folder…** and select the destination directory. Review the
displayed path before starting.

Existing files are kept. For example:

```text
photo.v1.png -> photo.v1.jpg
```

If that destination is already used:

```text
photo.v1.png -> photo.v1 (1).jpg
```

Sources are also protected when source and destination folders are the same.

## 5. Start and inspect the results

Click **START CONVERSION**.

The application processes files sequentially in a background worker. Progress
shows the completed file count and current file; it is not a precise estimate
of encoding time.

Only one batch can run. File selection and settings are disabled during that
batch. Returning to the menu does not cancel or reset it.

When finished, expand a result to see its source and output path. Use
**Copy output path** to copy a successful destination. Failed results expose
technical details and **Copy error details**.

Wait for completion before closing. Normal window closure is deferred during
an active batch; there is no conversion-cancel control in 1.1.0.

## Next launch

Once preparation has completed, you can use the installed engines without an
Internet connection. Startup does not check online for newer engine versions.

For a problem, open
[Troubleshooting](https://github.com/pixe71/Rust-File-Converter/wiki/Troubleshooting).
