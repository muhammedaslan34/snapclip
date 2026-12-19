# SnapClip

A lightweight screenshot tool and clipboard manager for Windows (Linux supported, Windows first).
It is written in Rust with egui. It runs in the system tray, starts with Windows, and opens windows only when you need them.

## Features

**Screenshots** (default shortcut `Alt+Shift+S`, or left-click the tray icon)
- Select a rectangle, ellipse or freehand area, or click once for the full screen.
- Resize and move the selection with handles or the arrow keys. A magnifier shows pixel coordinates and color.
- Annotate with pen, highlighter, line, arrow, rectangle, ellipse (outline or filled), text, numbered steps, pixelate and blur (to hide private info).
- Text: click to type, or drag to set a box width so the text wraps inside it.
- Move tool (✋ `H`): drag anything you added to move it; drag the side handles of a text box to change its width.
- Eraser (`X`): click an annotation, or drag across several, to delete them. 🗑 (`Ctrl+Delete`) clears everything; both can be undone.
- Pick a color (10 presets or any custom color) and a thickness or font size. Undo/redo with `Ctrl+Z` / `Ctrl+Y`.
- Copy (`Enter` / `Ctrl+C`), save to a folder (`Ctrl+S`), save as (`Ctrl+Shift+S`), or pin on screen (`Ctrl+P`). Copied, pinned and scrolling screenshots are saved to the folder too; turn this off in Settings.
- **Scrolling capture** (📜 button): captures a long page while you scroll it by hand. Frames are stitched together; fixed or sticky side menus and headers don't get in the way, and sticky footers appear only once. If you scroll too fast, the panel asks you to scroll back up a little and the capture continues without a gap. On Windows you can tick **Auto-scroll** to scroll for you; moving the mouse turns it off again.
- After copying or saving, a notification with a preview appears. Click it to open the **editor**. In Settings you can switch this to open the editor right away, or do nothing.

**Clipboard history** (default shortcut `Alt+Shift+V`)
- Keeps text and images. Search, pin, edit, delete.
- `Enter` or a click pastes into the window you were using. `Ctrl+1…9` pastes the first nine items. `Shift+Del` deletes, `Ctrl+P` pins, `Ctrl+E` edits.

## Download

Get the latest Windows build from the [Releases page](https://github.com/muhammedaslan34/snapclip/releases).
Pick `SnapClip-<version>-windows-x64.exe`. It's a single file with nothing to install.
Put it in a permanent folder before the first run, because it registers itself to start with Windows from that location.
The file isn't code-signed yet, so SmartScreen will warn: click **More info → Run anyway**.

## Shortcuts

Every shortcut can be changed in **Settings → Keyboard shortcuts**. That includes the two global ones, the screenshot tools and actions, and the clipboard panel keys.
Type a combination (`Ctrl+Shift+S`, `F9`, `P`) or click **Record** and press it. Separate several shortcuts with commas, or leave a field empty to disable it.
Conflicts are flagged before you apply.

## Build

```sh
cargo run                 # debug build; the app stays in the tray
cargo build --release     # small optimized binary: target/release/snapclip(.exe)
cargo test
```

On Windows, install Rust from https://rustup.rs and run `cargo build --release`.

Cross-compiling the Windows `.exe` from Linux (needs clang/lld; downloads the MSVC CRT and Windows SDK libraries on first use):

```sh
cargo install --locked cargo-xwin
cargo xwin build --release --target x86_64-pc-windows-msvc
# → target/x86_64-pc-windows-msvc/release/snapclip.exe  (standalone, static C runtime)
```
The GitHub Actions workflow in `.github/workflows/build.yml` also builds `snapclip.exe` and uploads it as an artifact.

Startup flags: `--capture`, `--clipboard`, `--settings`. Each opens that window when the app starts.

## Troubleshooting

- Started by hand, SnapClip opens its Settings window. Started at sign-in, it stays in the tray. Windows 11 may hide new tray icons under the `^` arrow.
- Launching it again while it runs brings up Settings in the running copy. `--capture` and `--clipboard` work the same way.
- Errors and crashes are written to `%LOCALAPPDATA%\SnapClip\snapclip.log`.

## Where data lives

- Settings: `%APPDATA%\SnapClip\settings.json` (Linux: `~/.config/SnapClip/`)
- Clipboard history: `%LOCALAPPDATA%\SnapClip\` (Linux: `~/.local/share/SnapClip/`)
- Screenshots: `Pictures\SnapClip` by default

## Design notes

- Every window is created when it opens and destroyed when it closes, together with its graphics device. While idle, the app is only the tray icon, the hotkeys and a clipboard listener.
- Rendering uses wgpu: DirectX 12 on Windows, falling back to Windows' built-in software renderer when there is no GPU driver (VMs, Remote Desktop).
- The clipboard listener uses `AddClipboardFormatListener` on Windows, so it reacts to events instead of polling.
- Annotations are stored in screenshot pixel coordinates and rendered twice: live with egui, and into the final image with tiny-skia. Text uses the same font in both, so the saved file matches the screen.

## Linux limitations

- Global shortcuts work on X11 only: Wayland does not let an app grab keys. On Wayland, bind a system shortcut to a command instead: `snapclip --capture` (screenshot), `snapclip --clipboard` (clipboard history) or `snapclip --settings`. A launch while SnapClip is running is passed to it over a socket in `$XDG_RUNTIME_DIR`; if it is not running, it starts and does the request. On GNOME: Settings → Keyboard → Custom Shortcuts.
- Auto-paste and auto-scroll are Windows-only. On Linux the item is copied and you paste it yourself.

## Releasing

1. Bump `version` in `Cargo.toml` (e.g. `0.2.0`) and commit.
2. Tag and push:
   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```
3. `.github/workflows/release.yml` runs the tests, builds `snapclip.exe` on Windows, and publishes a GitHub Release with the `.exe`, a `.zip` and `SHA256SUMS.txt`. Release notes are generated from the commits.

The tag must match the `Cargo.toml` version, or the release job fails. A tag with a suffix, like `v0.2.0-beta.1`, is published as a pre-release.
