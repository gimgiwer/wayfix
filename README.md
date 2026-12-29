# Wayfix

[🇺🇸 English](README.md) | [🇷🇺 Русский](README-ru.md) · [Releases](https://github.com/gimgiwer/wayfix/releases/latest)

Typed `ghbdtn` instead of `привет`? Select the word in an editable field and press your shortcut. The daemon reads the Wayland primary selection and types `привет` over it. On niri, Sway and Hyprland, the daemon also switches to the target layout so you can keep typing.

## Install

Wayfix was previously called `layout-switcher`. Archives through v2.0.0 use the old names. Stop the old service before starting `wayfix`. Wayfix reads `~/.config/layout-switcher` if `~/.config/wayfix` does not exist.

Run `wayfix --doctor` in your Wayland session to check the configuration, keyboard layouts, tools and protocols. It leaves your selection and clipboard alone. Check the installed version with `wayfix --version`.

The daemon reads the primary selection through ext-data-control or wlr-data-control and types through virtual-keyboard. On compositors that expose both protocols it runs without external clipboard or typing tools. The fallback tools are `wl-clipboard` and `wtype`. If the compositor lacks virtual-keyboard, the daemon skips typing and pasting because `wtype` also needs that protocol.

Download the [Linux archive](https://github.com/gimgiwer/wayfix/releases/latest) that matches `uname -m` (`x86_64` or `aarch64`). Extract it and run these commands in the extracted directory.

```sh
install -Dm755 wayfix ~/.local/bin/wayfix
install -Dm644 wayfix.service ~/.config/systemd/user/wayfix.service
systemctl --user daemon-reload
systemctl --user enable --now wayfix
```

For an existing installation, restart the service after replacing the binary.

On Arch Linux, [wayfix](https://aur.archlinux.org/packages/wayfix) builds from source. [wayfix-bin](https://aur.archlinux.org/packages/wayfix-bin) installs the prebuilt release. [wayfix-git](https://aur.archlinux.org/packages/wayfix-git) builds the latest commit on `master`. Choose one package.

```sh
paru -S wayfix
systemctl --user enable --now wayfix
```

Source builds need the development files for `libxkbcommon` and the XKB tables (`libxkbcommon`, `xkeyboard-config` and `libx11` on Arch, `libxkbcommon-dev`, `xkb-data` and `libx11-data` on Debian and Ubuntu). Run `cargo build --release --locked` in the repository. Use `target/release/wayfix` as the source in the first `install` command.

## Command line

Run `wayfix --once` from a shortcut to correct the current selection without keeping a daemon running. It exits with a nonzero status if it cannot replace the text. Direct input uses Wayland. In one-shot mode clipboard paste needs `wl-clipboard` and `wtype` so the saved clipboard can outlive the process.

These commands also work outside a Wayland session.

```sh
printf 'ghbdtn' | wayfix --convert en ru
wayfix --list-layouts
wayfix --check-config
```

The first command prints `привет`. Conversion preserves line breaks and reads up to `max_selection_bytes` bytes of UTF-8. Set the limit between 1 byte and 64 MiB. The default is 1 MiB. Use layout names from the second command. The third checks the configuration and custom tables without writing files. It reports unknown options, invalid tables and duplicate or unknown layout names. If config.toml is missing, it checks the defaults.

## Shortcuts in niri

Add these lines inside the `binds` block in `~/.config/niri/config.kdl`.

```kdl
Mod+Shift+X repeat=false { spawn "wayfix" "--selection"; }
Mod+Ctrl+Shift+X repeat=false { spawn "wayfix" "--collapse"; }
Mod+Shift+W repeat=false { spawn "wayfix" "--word"; }
Mod+Shift+L repeat=false { spawn "wayfix" "--line"; }
Mod+Shift+V repeat=false { spawn "wayfix" "--clipboard"; }
Mod+Shift+Z repeat=false { spawn "wayfix" "--undo"; }
```

- **Mod+Shift+X** corrects the selected text.
- **Mod+Ctrl+Shift+X** also replaces consecutive line breaks with a single newline. This helps with text copied from PDFs.
- **Mod+Shift+W** fixes the word before the cursor. Type `ghbdtn`, leave the cursor at the end and press the shortcut to get `привет`.
- **Mod+Shift+L** corrects the current line. The editor decides where Home and Shift+End land. Lines with tabs or line breaks are skipped.
- **Mod+Shift+V** converts plain text in the clipboard. It leaves the editor and keyboard layout alone. This command replaces the copied text and has no undo.
- **Mod+Shift+Z** undoes the last correction and restores the previous keyboard layout if the daemon switched it. Keep the cursor just after the corrected text.

Run `wayfix --status` to see the daemon PID, version, compositor, layouts and undo availability. The commands above talk to the daemon on the current display. Existing USR1 and USR2 shortcuts still work.

Word, line and undo commands need a window the daemon can identify on niri, Sway or Hyprland. They skip known terminals. The editor must support Ctrl+Shift+Left and publish its selection to Wayland. Word boundaries depend on the editor.

The daemon keeps one correction in memory for 30 seconds. Undo works once for a single line of up to 256 characters without tabs. It checks the current window and the text before the cursor. Switching windows, reloading settings or trying to undo clears the record. The daemon subscribes to compositor events while it holds a correction. If the event stream drops, it discards the record.

To show desktop notifications for failed corrections, install `notify-send` and set `notify_errors = true` under `[system]`. Errors always go to the journal.

If the shortcut does nothing, check `journalctl --user -u wayfix -n 30`. By default, the daemon skips words shorter than three letters unless it finds a marker.

## Choose layouts

On first launch the daemon creates `~/.config/wayfix/config.toml`. Changes take effect on the next shortcut. If the file fails validation, the daemon keeps the last working settings. Run `systemctl --user reload wayfix` to reload the file and custom tables immediately.

```toml
primary = "en"
layouts = ["en", "ru"]

[system]
backend = "auto"
sync_layouts = true
switch_after_replace = true
notify_errors = false
exclude_apps = []
terminal_apps = []
terminal_paste = "ctrl-shift-v"

[tuning]
min_letter_hits = 3
max_selection_bytes = 1048576
paste = false
clipboard_delay_ms = 150
```

On niri, Sway and Hyprland, set `exclude_apps = ["org.keepassxc.KeePassXC"]` to skip an application. Use its Wayland app ID or Hyprland class. Matching ignores case. If exclusions are configured and the daemon cannot identify the application, it skips the replacement. Add terminal IDs to `terminal_apps` and choose `"ctrl-v"` or `"ctrl-shift-v"` for `terminal_paste`.

Only one daemon can run per Wayland display. A second exits with code 73. If the compositor restarts with new socket paths, update the service environment and restart the service.

Each shortcut reads the current keyboard settings. On niri the daemon talks directly to `NIRI_SOCKET`. Sway uses `swaymsg` and the first keyboard with multiple layouts. Hyprland uses `hyprctl` and the main keyboard. If the query fails or fewer than two layouts are recognised, the daemon uses `layouts` from the file.

Plasma 6 (`"kde"`) uses `busctl` to read and switch layouts over D-Bus. GNOME (`"gnome"`) reads the configured XKB sources with `gsettings`, skips IBus and leaves the active source alone. Both backends detect the desktop through `XDG_CURRENT_DESKTOP`. Reading the layout list does not grant access to the selection or virtual keyboard. In our nested tests, KWin 6.8.4 exposed selection access but no virtual keyboard. GNOME Shell 51.2 exposed neither data-control nor virtual-keyboard. Text replacement failed in both sessions.

- Set `backend` to `"niri"`, `"sway"`, `"hyprland"`, `"kde"` or `"gnome"` to select a compositor. Use `"manual"` to disable all compositor queries and switching.
- Set `sync_layouts = false` to keep your own list and order. Older files with a custom list and no `[system]` section keep that order.
- Set `switch_after_replace = false` to leave the keyboard layout unchanged.

If `primary` is missing from the system list, the first recognised layout takes its place. The daemon converts text from `primary` to the first other layout in the list. All other layouts convert back to `primary`. With sync off, try German by setting `layouts = ["en", "ru", "de"]`. Select the result or the original and press the shortcut again within two seconds. Each press converts the original text to the next layout.

## Where the key mappings come from

Native builds read the system tables through `libxkbcommon` when a layout is first used. Static Linux archives include tables generated at build time. Neither build needs `xkbcli`. You can use XKB names such as `fr` and `ru(phonetic)`. If XKB has no usable table, the daemon has fallback tables for `en`, `ru`, `uk`, `de`, `by`, `kz`, `dvorak` and `colemak`.

The daemon reads the first four levels of each key, usually plain, Shift, AltGr and Shift+AltGr. For example, French `æ` and `Æ` map to German `@` and `Ω`. A missing target symbol leaves the original character unchanged. For example, US `=e` becomes German `é` through the acute dead key. The daemon uses two-key sequences from the en_US.UTF-8 Compose table. It prefers a direct key when several sequences produce the same character.

Custom tables take priority. Copy a [layout file](layouts/) to `~/.config/wayfix/layouts/` and edit its `keys` string. Keep the 94 positions in the same order. Custom tables cover plain and Shift only. To add a new name, set `name`, add it to `layouts` and set `sync_layouts = false`.

The daemon skips unknown names and duplicates. It needs an active `primary` and at least one other layout.

## How detection works

A single marker identifies an active layout regardless of `min_letter_hits`.

| Layout | Markers |
| --- | --- |
| Ukrainian | `є ї ґ` |
| Belarusian | `ў` |
| Kazakh | `ә ғ қ ң ө ұ ү һ` |
| German | `ß ä ö ü` |

If no other marker matches, `і` selects Ukrainian when active. Otherwise the daemon counts matching letters for each layout. The highest count wins if it reaches `min_letter_hits`. On a tie, the active layout wins if it is among the tied layouts. Otherwise the first match in the list wins. This matters for English, Dvorak and Colemak because they share an alphabet.

## Clipboard fallback

XWayland apps can read virtual keys as digits. On niri with xwayland-satellite, Sway and Hyprland, the daemon automatically pastes into these windows instead. Native Wayland apps still use direct input by default.

Set `paste = true` to paste via Ctrl+V. In recognised terminals the daemon uses Ctrl+Shift+V and always pastes text containing tabs or line breaks. On niri, Sway and Hyprland it checks the focused window before sending input. The native daemon can use an empty clipboard or restore plain UTF-8 text. If the clipboard offers a single image in several formats, the daemon keeps the PNG in memory (up to 64 MiB) and restores it as PNG. During a paste the daemon restores HTML, RTF and their plain text versions byte for byte if their combined size fits `max_selection_bytes`. It skips unsupported combinations and images without a PNG version. It checks the clipboard before pasting and again before restoring the saved text. Another app can still change the clipboard between a check and a write.

`clipboard_delay_ms` sets the delay before pasting (0–2000 ms). `max_selection_bytes` limits both the selection and the saved clipboard text. On XWayland the daemon restores the clipboard 45 ms after sending UTF8_STRING to the bridge. It waits up to three seconds for the transfer. Reads time out after two seconds. Sending text to `wtype` or `wl-copy` times out after ten.

## Integration tests

Build with `cargo build --release --locked`. Run `python tests/wayland.py target/release/wayfix sway` or replace `sway` with `niri`. The test starts Cage in headless mode, checks text and layout changes in GTK, then restarts the nested compositor with a stable IPC symlink. Add `--count 2000` for a longer run. It needs Cage, the selected compositor, Python 3.10 or newer, PyGObject, GTK 4, dbus-run-session, wl-clipboard and wtype. Only the test harness uses wtype.

Run `python tests/wayland.py target/release/wayfix xwayland` to check text replacement in Electron under niri. This test also needs xwayland-satellite, Xwayland, Electron and wl-clipboard. It checks an empty clipboard, saved text and a PNG image.

## License

Licensed under the GNU General Public License v3.0 or later ([LICENSE](LICENSE)). Alternative or commercial licensing terms are available upon request for portions owned by the project author. Please contact [gimgiwer](https://github.com/gimgiwer).
