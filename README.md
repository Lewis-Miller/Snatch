# Snatch

PE Image & Cursor Resource Grabber for Windows.

Snatch (`Snatch.exe`) is a fast, dark-themed native Windows utility for inspecting and extracting icons, cursors, and image resources from PE binaries, `.res` files, and VB6 binary resource files (`.frx`, `.ctx`, `.pgx`, `.dsx`).

![Snatch Screenshot](screenshots/snatch-main.png)

## Download

Get the latest portable binary release (`Snatch.zip`):
- **[Download Latest Release](https://github.com/Lewis-Miller/Snatch/releases/latest)**

## Features

- **Wide PE & resource file support:** Open `.exe`, `.dll`, `.ocx`, `.cpl`, `.scr`, `.mui`, `.res`, or VB6 binary files (`.frx`, `.ctx`, `.pgx`, `.dsx`) via Browse or drag-and-drop.
- **Embedded VB6 / OLE picture scan:** Scans non-`.rsrc` PE sections (such as `.text`) for embedded VB6/OLE pictures (`.Picture`, `.Icon`, and related streams) and groups them by PE section name.
- **Browse All thumbnail gallery:** Toggle **Browse All Mode** to display thumbnails of all embedded image and cursor resources in a scrollable grid, or inspect individual entries and frames in a TreeView.
- **GDI+ preview:** Preview bitmaps, PNGs, multi-resolution icons, and cursors at native size or 4x zoom.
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

## Checksums (v1.1.0)

Verify downloads with PowerShell (`Get-FileHash <file> -Algorithm SHA256`):

| File | SHA-256 |
| --- | --- |
| `Snatch.zip` | `830CC90F4765D751CFA2A2FEC1184696B6637627D10D73ED6E958F0AD7BCCBA7` |
| `Snatch.exe` | `5BF3AC3E2E4A06EA6C96EEA34D72082C503B0407A4A875F0EEFD3BCA7178300F` |

## Support & License

- Questions, feedback, or bug reports: [dethbomb@hotmail.com](mailto:dethbomb@hotmail.com) or [GitHub Issues](https://github.com/Lewis-Miller/Snatch/issues)
- Licensed as freeware under [LICENSE.txt](LICENSE.txt) (free to use; may not be sold, rebranded, or repackaged).
