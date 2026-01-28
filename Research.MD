# Terminal TUI Research

Research notes for building a TUI app in Zig without external libraries.
Reference implementation: libvaxis (`/home/lblaszka/Dev/repos/libvaxis/src/`).

---

## 1. Terminal Mode Setup

Before anything else, put the terminal into **raw mode** and switch to the **alternate screen buffer**.

### Raw Mode (termios)

The terminal normally operates in "cooked" mode -- it buffers input line-by-line, echoes characters, and interprets signals. Disable all of that. On POSIX, use `termios`:

```
Get current termios (tcgetattr)
Save original for later restoration
Disable:
  Input:  IGNBRK, BRKINT, PARMRK, ISTRIP, INLCR, IGNCR, ICRNL, IXON
  Output: OPOST
  Local:  ECHO, ECHONL, ICANON, ISIG, IEXTEN
  Control: PARENB; set CS8 (8-bit clean)
Set VMIN=1, VTIME=0 (read returns after 1 byte, no timeout)
Apply with tcsetattr
```

Zig exposes these via `std.posix` / `std.c`. libvaxis does this in `src/tty.zig:137-166`.

### Alternate Screen Buffer

Gives a clean canvas and restores original terminal content on exit:

```
Enter: \x1b[?1049h  (smcup)
Exit:  \x1b[?1049l  (rmcup)
```

Always restore the original terminal state on exit (including on panic/signal).

---

## 2. Escape Sequences -- The Core Protocol

Everything sent to and received from the terminal uses escape sequences. Major categories:

| Prefix | Name | Purpose |
|--------|------|---------|
| `\x1b[` | CSI | Cursor movement, SGR colors, mode setting, device queries |
| `\x1b]` | OSC | Clipboard, colors, window title, hyperlinks |
| `\x1b_` | APC | Kitty graphics protocol |
| `\x1bP` | DCS | Sixel graphics, tmux passthrough |
| `\x1bO` | SS3 | Application-mode cursor keys |

### Key sequences:

**Cursor:**
- `\x1b[{row};{col}H` -- move cursor (1-based)
- `\x1b[?25h` / `\x1b[?25l` -- show/hide cursor

**Colors (SGR):**
- `\x1b[{n}m` -- set attribute (0=reset, 1=bold, 38;2;r;g;b=fg RGB, 48;2;r;g;b=bg RGB)

**Screen:**
- `\x1b[2J` -- clear entire screen
- `\x1b[?2026h` / `\x1b[?2026l` -- synchronized update (prevents flicker)

---

## 3. Input Parsing

Input arrives as a byte stream on stdin. Requires a **state machine** parser. 
libvaxis implements this in `src/Parser.zig` with states: `ground`, `escape`, `csi`, `osc`, `dcs`, `apc`, `ss2`, `ss3`.

### What arrives on stdin:

- **Printable ASCII:** Single bytes 0x20-0x7E
- **Ctrl+key:** Bytes 0x00-0x1A (Ctrl+A = 0x01, Ctrl+C = 0x03, etc.)
- **UTF-8:** Multi-byte sequences for Unicode characters
- **Escape sequences:** Arrow keys (`\x1b[A`-`\x1b[D`), function keys, etc.
- **Kitty keyboard protocol:** Enhanced key reporting with `CSI codepoint;modifiers u` format

### Mouse input

Enable with: `\x1b[?1002;1003;1004;1006h`
- 1002: button tracking
- 1003: any-event (motion) tracking
- 1004: focus events
- 1006: SGR format (`\x1b[<button;x;y;M` for press, `m` for release)

Disable with the same sequence but `l` instead of `h`.

### Kitty keyboard protocol

Enable with `\x1b[>{flags}u`. Gives unambiguous key reporting -- distinguishes Tab from Ctrl+I, Enter from Ctrl+M,
Escape from Alt, etc. Query support with `\x1b[?u`.

---

## 4. Capability Detection

Cannot assume what the terminal supports. Query at startup and adapt. libvaxis (`src/Vaxis.zig:261-304`) 
sends a batch of queries and parses responses:

| Query | What it detects |
|-------|----------------|
| `\x1b[?u` | Kitty keyboard support |
| `\x1b_Gi=1,a=q\x1b\\` | Kitty graphics support |
| `\x1b[?1016$p` | SGR pixel mouse |
| `\x1b[?2027$p` | Unicode core (explicit widths) |
| `\x1b[c` | Primary device attributes (terminal identity) |
| `\x1b[>0q` | Terminal name/version (xterm-compatible) |

Responses come back as escape sequences on stdin, so the parser needs to handle them. 
Use **Primary DA** (`\x1b[c`) as a synchronization point -- it's universally supported, 
so send it last and use its response to know all prior queries have been answered.

### Capabilities tracked by libvaxis (`src/Vaxis.zig:32-42`):

```zig
pub const Capabilities = struct {
    kitty_keyboard: bool = false,
    kitty_graphics: bool = false,
    rgb: bool = false,
    unicode: gwidth.Method = .wcwidth,
    sgr_pixels: bool = false,
    color_scheme_updates: bool = false,
    explicit_width: bool = false,
    scaled_text: bool = false,
    multi_cursor: bool = false,
};
```

### Environment variable fallbacks:

- `TERM`, `TERM_PROGRAM`, `COLORTERM` (for `truecolor`/`24bit`)
- `LANG` / `LC_ALL` (for UTF-8 support)
- `TERMUX_VERSION`: Forces legacy SGR
- `TERM_PROGRAM=vscode`: Forces legacy SGR
- `VAXIS_FORCE_LEGACY_SGR`, `VAXIS_FORCE_WCWIDTH`, `VAXIS_FORCE_UNICODE`: Overrides

---

## 5. Image Rendering

Two main protocols. Kitty graphics is the more capable one.

### Kitty Graphics Protocol

Uses APC sequences (`\x1b_G...\x1b\\`). The flow:

**1. Transmit image data:**
```
\x1b_Gf=32,s={width},v={height},i={id},m=1;{base64_chunk}\x1b\\
\x1b_Gm=0;{last_base64_chunk}\x1b\\
```
- `f`: format (24=RGB, 32=RGBA, 100=PNG)
- `s`,`v`: pixel dimensions
- `i`: unique image ID
- `m`: 1=more data coming, 0=last chunk
- Data is base64-encoded, chunked at 4096 bytes

**2. Display image:**
```
\x1b_Ga=p,i={id},C=1\x1b\\
```
Options include z-index, clipping region, cell-based sizing.

**3. Delete image:**
```
\x1b_Ga=d,d=I,i={id};\x1b\\
```

Query support first with `\x1b_Gi=1,a=q\x1b\\`. A successful response means Kitty graphics are available.

libvaxis implementation: `src/Vaxis.zig:894-1010`, `src/Image.zig`.

### Sixel

Older protocol, wider support (xterm, foot, mlterm). Uses DCS sequences. 
More complex encoding -- converts pixel data to a palette-indexed format and encodes as sixel characters 
(6 vertical pixels per character). For a first version, Kitty graphics is simpler to implement.

### Fallback: Half-block characters

If no graphics protocol is available, use `▀` (U+2580) and `▄` (U+2584) with foreground/background colors 
to get 2 "pixels" per cell. Works everywhere.

---

## 6. Unicode, Emoji, and Icons

### Display width

A terminal cell is one character wide. Many characters occupy 2 cells (CJK, most emoji). Need a **width calculation** function. 
libvaxis implements this in `src/gwidth.zig`:

- ASCII and most Latin: width 1
- CJK Unified Ideographs, Fullwidth forms: width 2
- Most emoji: width 2
- Combining marks, variation selectors, ZWJ (U+200D): width 0
- Control characters: width 0

### Tricky cases:

- **ZWJ sequences** (e.g., `👩‍🚀` = woman + ZWJ + rocket): The whole grapheme cluster is width 2, 
but it's multiple codepoints
- **Variation selectors:** U+FE0F (emoji presentation) forces width 2, U+FE0E (text presentation) forces width 1
- **Regional indicator pairs** (flags): Two codepoints, width 2 total
- **Skin tone modifiers** (U+1F3FB-U+1F3FF): Combined with base emoji, total width 2

### Width calculation methods (libvaxis `src/gwidth.zig`):

| Method | Description |
|--------|-------------|
| `.unicode` | Full grapheme-aware width, handles ZWJ, variation selectors, emoji |
| `.wcwidth` | Simpler codepoint-by-codepoint, faster but less accurate for complex emoji |
| `.no_zwj` | Splits on ZWJ (U+200D), recalculates each part independently |

Need a **grapheme cluster iterator** (not just codepoint iteration) to handle these correctly. 
Zig's `std.unicode` provides some basics, but for full grapheme segmentation, 
Unicode data tables (UAX #29) are needed. libvaxis uses the `uucode` library for this.

### Icons

Two options:
- **Nerd Fonts** -- icon codepoints in the Private Use Area (requires user to have a Nerd Font installed). 
Widely used in terminal apps (starship, lazygit, etc.)
- **Standard Unicode emoji** -- works in any terminal with emoji-capable font

---

## 7. Network Requests

Zig's standard library includes `std.http.Client` which supports HTTP/HTTPS. Use for loading data from the internet. 
Run network requests on a separate thread or use `std.io.poll` to avoid blocking the UI.

Key pattern: have a dedicated I/O thread (or thread pool) that makes HTTP requests and posts results back to the main 
event loop via a thread-safe queue or pipe.

---

## 8. Opening URLs

### OSC 8 Hyperlinks

Make text clickable in supporting terminals:
```
\x1b]8;;https://example.com\x1b\\Click here\x1b]8;;\x1b\\
```
The text "Click here" becomes a clickable link. Widely supported (iTerm2, GNOME Terminal, Windows Terminal, foot, kitty, etc.).

### Launching a browser

Use `xdg-open` (Linux), `open` (macOS), or `start` (Windows) via `std.process.Child`:
```zig
var child = std.process.Child.init(.{
    .argv = &.{ "xdg-open", url },
}, allocator);
_ = try child.spawnAndWait();
```

---

## 9. Rendering Architecture

Standard approach (used by libvaxis in `src/Vaxis.zig:357-810`):

1. **Double buffer:** Maintain two cell grids -- current frame and previous frame
2. **Dirty checking:** Only emit escape sequences for cells that changed
3. **Synchronized output:** Wrap the render pass in `\x1b[?2026h` ... `\x1b[?2026l` to prevent tearing
4. **Cursor optimization:** Use relative moves (`\x1b[C`, `\x1b[B`) when cheaper than absolute positioning
5. **SGR state tracking:** Don't re-emit color codes if the current cell has the same attributes as the last written cell
6. **Buffered writes:** Collect all output into a buffer, then write it in one `write()` syscall

Each cell in the grid stores: a grapheme (could be multi-codepoint), foreground color, background color, 
and style attributes (bold, italic, underline, etc.).

---

## 10. Event Loop Structure

```
1. Enter raw mode, alternate screen
2. Query terminal capabilities
3. Parse capability responses
4. Enable desired features (mouse, kitty keyboard, etc.)
5. Main loop:
   a. Poll stdin (input) + any I/O fds (network, signals)
   b. Parse input into events
   c. Dispatch events to UI logic
   d. If state changed, render frame
6. On exit: disable features, leave alt screen, restore termios
```

Use `std.posix.poll()` or `epoll` to wait on multiple file descriptors simultaneously (stdin for input, 
a pipe for cross-thread signaling, a timerfd for animations, etc.).

---

## 11. Terminal State Management

Features to track (from libvaxis `src/Vaxis.zig:86-103`):

```zig
state: struct {
    alt_screen: bool = false,
    kitty_keyboard: bool = false,
    bracketed_paste: bool = false,
    mouse: bool = false,
    pixel_mouse: bool = false,
    color_scheme_updates: bool = false,
    in_band_resize: bool = false,
    changed_default_fg: bool = false,
    changed_default_bg: bool = false,
    changed_cursor_color: bool = false,
    cursor: struct { row: u16, col: u16 },
}
```

### Feature enable/disable sequences:

| Feature | Enable | Disable |
|---------|--------|---------|
| Kitty Keyboard | `\x1b[>{flags}u` | `\x1b[<u` |
| Mouse (SGR) | `\x1b[?1002;1003;1004;1006h` | `...l` |
| Bracketed Paste | `\x1b[?2004h` | `\x1b[?2004l` |
| Unicode Core | `\x1b[?2027h` | `\x1b[?2027l` |
| Color Scheme Updates | `\x1b[?2031h` | `\x1b[?2031l` |
| In-band Resize | `\x1b[?2048h` | `\x1b[?2048l` |
| Sync Rendering | `\x1b[?2026h` | `\x1b[?2026l` |

---

## 12. Implementation Complexity Summary

| Component | Complexity | Notes |
|-----------|-----------|-------|
| Raw mode / termios | Low | ~30 lines, well-documented |
| Escape sequence parser | High | State machine, many edge cases. See `src/Parser.zig` |
| Input handling | Medium | Keys + mouse + paste |
| Capability detection | Medium | Query/response with timeout |
| Cell grid + renderer | Medium | Double buffer, dirty tracking |
| Unicode width | Medium-High | Need Unicode tables for grapheme + EAW. See `src/gwidth.zig` |
| Kitty graphics | Medium | Base64 encoding, chunked transfer |
| HTTP client | Low | Use `std.http.Client` |
| URL opening | Low | Shell out to `xdg-open` |

---

## Key libvaxis Source Files Reference

| File | Purpose |
|------|---------|
| `src/tty.zig` | Raw mode, terminal I/O (POSIX + Windows) |
| `src/Parser.zig` | Escape sequence state machine (1305 lines) |
| `src/Vaxis.zig` | Core: capabilities, rendering, state management |
| `src/gwidth.zig` | Unicode/emoji display width calculation |
| `src/Image.zig` | Kitty graphics image handling |
| `src/ctlseqs.zig` | All escape sequence constants |
| `src/Key.zig` | Key event structure, modifiers |
