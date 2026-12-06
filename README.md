# Snatch

PE Image & Cursor Resource Grabber for Windows.

Snatch (`Snatch.exe`) is a fast, dark-themed native Windows utility for inspecting and extracting icons, cursors, and image resources from PE binaries and `.res` files.

![Snatch Screenshot](screenshots/snatch-main.png)

## Download

Get the latest portable binary release (`Snatch.zip`):
- **[Download Latest Release](https://github.com/Lewis-Miller/Snatch/releases/latest)**

## Features

- **Wide PE & resource file support:** Open `.exe`, `.dll`, `.ocx`, `.cpl`, or `.res` files via Browse or drag-and-drop.
- **Browse All thumbnail gallery:** Toggle **Browse All Mode** to display thumbnails of all embedded image and cursor resources in a scrollable grid, or inspect individual entries and frames in a TreeView.
- **GDI+ preview:** Preview bitmaps, PNGs, multi-resolution icons, and cursors cleanly.
- **Flexible batch export:** **Export Selected**, **Export Group**, or **Export ALL** with options for:
  - Output format: **Native Format** (`.bmp`, `.ico`, `.cur`, `.png`, `.jpg`, `.gif`), **Convert All Images to PNG** (via GDI+), or **Export Both**.
  - Keeping multi-resolution icons and cursors packed as single `.ico` / `.cur` files.
  - Grouping exported files into subfolders by resource type inside a `<Filename>_Resources` root folder.
- **Dark-themed Windows UI:** Styled with `DarkMode_Explorer` visual theming and dark TreeView colors.

## Quick Install & Notes

1. Download `Snatch.zip` from **[Releases](https://github.com/Lewis-Miller/Snatch/releases/latest)**.
2. Extract `Snatch.exe` and `Snatch.exe.manifest` together into a permanent folder (for example `C:\Tools\Snatch\`).
   - Keep `Snatch.exe.manifest` next to `Snatch.exe` for ComCtl32 v6 visual styles.
   - Because `Snatch.exe` is unsigned, Windows SmartScreen may show **More info -> Run anyway** on first launch.
   - Note: Snatch uses standard Windows `mscomctl.ocx` (included on most Windows systems / VB6 runtimes).

## Checksums (v1.0.0)

Verify downloads with PowerShell (`Get-FileHash <file> -Algorithm SHA256`):

| File | SHA-256 |
| --- | --- |
| `Snatch.zip` | `FFFA354E05272F44BAD4E9B83FD8F1742A949CD2308C759D04672B144E8878EB` |
| `Snatch.exe` | `30134DD0E539DA0EFA0CF4F9DBC9D0A6CC0C875C265361CBCDC4AB42C0BB33DE` |

## Support & License

- Questions, feedback, or bug reports: [dethbomb@hotmail.com](mailto:dethbomb@hotmail.com) or [GitHub Issues](https://github.com/Lewis-Miller/Snatch/issues)
- Licensed as freeware under [LICENSE.txt](LICENSE.txt) (free to use; may not be sold, rebranded, or repackaged).
