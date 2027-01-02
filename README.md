> **This repository is archived.** Its code moved, with history, to [Tolmon/porthmos](https://github.com/Tolmon/porthmos) under `crates/libs/`. Versions tagged here still build.

# porthmos-term

A headless terminal emulator for Rust programs. It parses terminal output, keeps the screen and the history, and encodes keys, mouse and paste. You draw the result with any GUI toolkit.

- `Terminal` holds the grid; `Snapshot` is a plain copy of the visible cells.
- `TerminalSession` connects a terminal to any byte stream through a `Transport`: an SSH channel, a socket, or a local shell.
- Selection, search, URL detection, window titles, working-directory reports (OSC 7) and a size limit on OSC strings.

## Example

```rust
use porthmos_term::{TermSize, Terminal, TerminalConfig};

let config = TerminalConfig::default().with_scrollback(1_000);
let mut terminal = Terminal::new(TermSize::clamped(80, 24), config);

terminal.feed(b"\x1b[1;32mhello\x1b[0m world");

assert_eq!(terminal.snapshot().row_text(0), "hello world");
```

`Terminal::feed` returns the bytes the terminal wants to send back (answers to queries) and the events it saw. Send the replies to the program yourself, or use `TerminalSession`, which does it for you. A session needs a Tokio runtime.

More in [`examples/`](https://github.com/Tolmon/porthmos-term/tree/main/porthmos-term/examples): `render_text` draws a snapshot as text, `local_shell` drives a shell.

## Features

| Feature | Default | Adds |
| --- | --- | --- |
| `local` | yes | `LocalShell`, `spawn_local` and `default_shell`, through `portable-pty` |

If the bytes come from somewhere else, such as SSH, turn it off:

```toml
porthmos-term = { version = "0.2", default-features = false }
```

## The `alacritty_terminal` pin

Parsing and the grid come from `alacritty_terminal`, pinned to exactly `=0.26.0` because it may break its API between minor versions. None of its types appear in this crate's API, but Cargo cannot build two semver-compatible copies, so a project that needs another `0.26.x` release cannot use this crate yet.

## Security notes

Terminal output is untrusted. Titles are stripped of control and hidden formatting characters. Clipboard writes by the program (OSC 52) are off unless you allow them. Check links with `is_openable` before opening them.

## Minimum Rust version

1.89.

## License

MIT OR Apache-2.0, at your option: see the `LICENSE-MIT` and `LICENSE-APACHE` files. Versions released earlier under MIT alone stay MIT; the dual licence covers new versions.
