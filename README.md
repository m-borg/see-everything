# SeeEverything

Native macOS file search inspired by [Voidtools Everything](https://www.voidtools.com/) — instant filename search across millions of files without Spotlight.

![SeeEverything Screenshot](assets/screenshot.jpg)

## Features

- Indexes ~2.7M files in ~18s on Apple Silicon without triggering iCloud downloads or duplicating system paths
- ~60 ms warm startup and live updates as files are created, renamed, or deleted
- Millisecond search and multi-column sorting across millions of results
- Global `⌥Space` hotkey (no Accessibility permission needed), Quick Look (`Space`), optional Preview Pane (`⌥⌘P`), and drag-and-drop to Finder

### Benchmarks (Apple M4, 2.73M indexed items)

| Operation | Time |
| --- | --- |
| Cold full-disk scan (`/`) | `18.1 s` |
| Warm reload from disk | `60 ms` |
| Substring query (`Everything.exe`) | `10.9 ms` |
| Extension + path (`ext:swift;cpp see-everything/`) | `4.1 ms` |
| Size + extension (`size:>10mb ext:dmg;exe;zip;iso`) | `3.4 ms` |

## Install

### Download Release

1. Download **`SeeEverything-v1.0.0-macos-arm64.zip`** from [Releases](https://github.com/m-borg/see-everything/releases).
2. Unzip and move `SeeEverything.app` to `/Applications`.
3. If macOS Gatekeeper warns on first launch, run:
   ```bash
   xattr -dr com.apple.quarantine /Applications/SeeEverything.app
   ```
4. Grant **Full Disk Access** in *System Settings → Privacy & Security → Full Disk Access* and click **Rescan**.

### Build from Source

Requires macOS 13+ and Xcode / Swift 6:

```bash
git clone https://github.com/m-borg/see-everything.git
cd see-everything
./build-app.sh
open SeeEverything.app
```

## Search Syntax

| Syntax | Meaning |
| --- | --- |
| `foo bar` | AND — matches both |
| `foo \| bar` | OR — matches either |
| `!foo` | NOT — excludes `foo` |
| `"my file"` | Exact phrase |
| `<a \| b> c` | Grouping |
| `*.pdf`, `img_??` | Wildcards (`*` and `?`) |
| `Downloads/pdf` | Match against full path |
| `ext:pdf;docx;txt` | Filter by extensions |
| `file:` / `folder:` | Files only / Folders only |
| `size:>10mb` | Size filter (`empty`, `1mb..50mb`, etc.) |
| `dm:today` / `dc:thisyear` | Date modified / created (`today`, `yesterday`, `thisweek`, `>2026-01-01`) |
| `parent:/Users/...` | Exact parent folder |
| `startwith:` / `endwith:` | Prefix / suffix match |
| `len:>40` / `depth:3` / `empty:` | Name length / folder depth / empty items |
| `case:` / `ww:` / `path:` / `regex:` | Per-term modifiers |

## Shortcuts

| Shortcut | Action |
| --- | --- |
| `⌥Space` | Toggle window from anywhere |
| `⌘F` / `⌘L` | Focus search bar |
| `↓` | Jump into results |
| `Return` / `⌘Return` | Open / Reveal in Finder |
| `Space` | Quick Look |
| `⌥⌘P` | Toggle Preview Pane |
| `⌘C` / `⇧⌘C` | Copy file(s) / Copy full path(s) |
| `⌘⌫` | Move to Trash |
| `⌥⌘C` / `⌥⌘W` / `⌥⌘U` / `⌥⌘R` | Toggle Case / Whole Word / Path / Regex |
| `⌘R` | Rebuild index |

## License

MIT — see [LICENSE](LICENSE).
