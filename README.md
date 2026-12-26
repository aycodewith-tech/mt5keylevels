# Liquidity Radar — MT5 Key Levels Scanner

A local, single-file desktop app that scans the symbols on **your own running MetaTrader 5
terminal**, finds key liquidity / structure levels on the timeframe(s) you choose, renders an
annotated chart screenshot for every pair, and alerts you — everything on your machine, with no
cloud service, no account credentials and no data leaving the PC.

- **Entry point:** `main.py` (4,565 lines — Python + embedded HTML/CSS/JS in one file)
- **Window:** native desktop window via `pywebview` (no browser tab, no external server)
- **Data:** the `MetaTrader5` Python package attached to the terminal you are already logged into
- **State:** everything it writes lives in `./Liquidity_Radar/`

> This is a chart-analysis / alerting tool, not a trading bot. It never places, modifies or closes
> orders. Nothing here is financial advice.

---

## Features

### Dashboard
- Hero verdict per timeframe (bias, setups found, confluence) + a table of every scanned symbol.
- Filters: All · Setups · Single signal · No signal · Stale · ★ Watchlist.
- Per-pair detail with the detected key levels, their bias, price range and the note explaining
  how the level was formed.
- `Scan now` starts a scan, and while a scan is running a **`Stop scan`** button appears that
  aborts it mid-collection (the collector process is terminated and nothing is saved).

### Key levels
Nine built-in levels, each individually selectable in **Settings → Key levels · scan & alert**:

| Level | Rule |
|---|---|
| Fair Value Gap | 3-candle imbalance |
| Liquidity Sweep | wick through an unswept swing that closes back inside |
| CRT | candle range theory: purge of the previous candle, close back inside |
| Order Block | last opposing candle before the displacement candle that broke structure |
| Breaker Block | an order block that failed (price closed through it) and now reads as the opposite side |
| Change of Character + Inducement | first break of structure against the prior trend, plus the first BOS after it |
| MSS + Inducement | market structure shift after a liquidity sweep, plus the first BOS after it |
| Support Zone | swing-low zone price reacted from at least twice and has not closed below |
| Resistant Zone | swing-high zone price reacted from at least twice and has not closed above |

**Inducement** is defined as *the first Break of Structure that follows a Change of Character
(CHoCH) or a Market Structure Shift (MSS)*.

You can also **add your own key levels** in the same panel — give it a name, pick which of the
nine rules it follows and a direction (`both` / `bullish only` / `bearish only`). Custom levels
appear as chips next to the built-ins straight away, can be toggled on/off and removed like the
rest, and are stored in `settings.json` under `keylevels.custom`.

### Chart screenshots
- An annotated PNG per symbol × timeframe (`matplotlib`, Agg backend, rendered in parallel worker
  processes — 1–8 workers).
- Three chart themes: `dark`, `amoled`, `light`.
- Screenshot policy: `all` pairs · `setups` only (2+ confluences) · `none` (fastest).
- The Charts view is a gallery; **Charts → `Clear all screenshots`** is a two-step button
  (arm, then confirm) that deletes every PNG, empties the gallery and strips the stale chart links
  out of `last_scan.json`.

### Watchlist
- Add / remove any symbol the terminal carries (search across the whole symbol list), persisted
  to `settings.json`, starred ★ in the scan table, and usable as a scan universe on its own.

### Alerts & sound
- Three alert levels: `soft`, `setup`, `critical`; you pick the minimum level that may alert.
- Alarms are WAV files generated locally (`Liquidity_Radar/sounds/alarm_{soft,setup,critical}.wav`)
  and played with `afplay` on macOS / `winsound` on Windows, plus an optional voice announcement
  (`say` on macOS, SAPI on Windows), a banner and a system notification.
- Options: repeat critical, boost volume, banner, voice, alert only when the verdict changes.
- `python3 main.py --test-sound setup` plays an alarm and exits.

### MetaTrader 5 connection panel
**Settings → MetaTrader 5 connection** (the first card in Settings) makes a dropped terminal easy
to restore:

- Live status line: green/red dot + e.g. `terminal running · MT5 <login> @ <server>`, or
  `terminal not running — press Reconnect`.
- Instant checks, no Wine call: on macOS five chips (Wine bottle, Wine loader, Bridge python,
  Terminal app, Terminal running); on Windows the panel shows the two that apply there
  (Terminal app, Terminal running).
- **Test** — asks the terminal for the account (a real `mt5.initialize()` call, no candles pulled)
  and reports `connected · MT5 <login> @ <server> · <secs>` or the exact error.
- **Reconnect** — starts the configured terminal app if its process is not running, then keeps
  retrying until the terminal answers (wait time selectable 1–10 min, default 180 s), logging the
  outcome to `Liquidity_Radar/app.log`.
- Editable, auto-saved paths: Terminal application, Wine prefix, Wine loader, Wine DLL path,
  Bridge Python, plus the read-only Bridge folder and a **Reset paths** button.
- Because the app attaches to a terminal that is **already logged in**, there are deliberately no
  login / password / server fields: only *where the terminal lives* is stored.

### Appearance
Four themes (Midnight, Obsidian, Daylight, Ocean), accent colour, corner radius, font scale,
comfortable/compact density, glow and animations — all live-applied and saved.

---

## Requirements

| | macOS | Windows |
|---|---|---|
| Python | 3.11 (tested with 3.11.1) | 3.10+ (see note below) |
| Terminal | MetaTrader 5 for macOS (`/Applications/MetaTrader 5.app`), logged in | MetaTrader 5 desktop, logged in |
| Python packages | `matplotlib`, `pywebview` on the host; `MetaTrader5` + Python 3.11 inside the terminal's Wine bottle | `matplotlib`, `pywebview`, `MetaTrader5` |
| Audio | `afplay`, `say` (built in) | `winsound` / SAPI (built in) |

**Tested platform:** macOS (15.x, Intel) with MetaTrader 5 for macOS. The Windows code paths
(in-process `MetaTrader5`, `winsound`/SAPI alerts, `terminal64.exe` launch) are implemented in the
same file but were not exercised on a Windows machine, so treat Windows as untested.

On macOS the `MetaTrader5` package cannot run natively, so the app re-executes *itself* inside the
terminal's Wine bottle (`wine C:\aria-mcp\Python311\python.exe C:\aria-mcp\scan_tmp\lr_collector.py …`)
to pull candles, and the paths to that python / bottle / loader are the ones exposed in the
connection panel. On Windows the same `collect_rates()` code runs in-process.

---

## Install

```bash
# 1. get the code
git clone <your-repo-url> MT5KL && cd MT5KL

# 2. host dependencies
python3 -m pip install matplotlib pywebview

# 3. Windows only: also the terminal bridge
python -m pip install MetaTrader5

# 4. macOS only: make sure the Wine bottle that ships with the MT5 app
#    has a Windows python with MetaTrader5 installed, then point
#    Settings -> MetaTrader 5 connection -> Bridge Python at it
#    (default: C:\aria-mcp\Python311\python.exe)
```

## Run

```bash
python3 main.py                 # open the dashboard
python3 main.py --no-scan       # open without scanning on startup
python3 main.py --universe watchlist --timeframes H4,H1
python3 main.py --headless      # no window: scan, save, print a summary
python3 main.py --selftest      # open the window, run UI checks, write selftest.json, quit
```

### Command line flags

| Flag | Meaning |
|---|---|
| `--headless` | scan + save without opening a window |
| `--selftest` | open the window, run the built-in UI checks, write `selftest.json` and quit |
| `--no-scan` | do not scan on startup |
| `--timeframes M5,M15,M30,H1,H4,D1,W1` | comma-separated override for this run |
| `--candles N` | candles per symbol (clamped 50–3000) |
| `--symbols A,B,C` | symbol list override (switches universe to `custom`) |
| `--universe core\|all\|market\|volatility\|watchlist\|custom` | what to pull from the terminal |
| `--workers N` | parallel screenshot workers (1–8) |
| `--no-sound` | never play the alarm |
| `--test-sound soft\|setup\|critical` | play one alarm and exit |
| `--width`, `--height` | window size (default 1480×940, min 1120×700) |
| `--probe` | internal: check the MT5 connection and print one JSON line |
| `--collect`, `--progress` | internal: used when the app re-executes itself inside the Wine bottle |

CLI overrides apply to that run only — they are not written back to `settings.json`.

---

## How a scan works

1. **Collect** — for every symbol in the chosen universe × every chosen timeframe, pull the last
   `candles` bars from the terminal and write one CSV per symbol/timeframe into
   `Liquidity_Radar/data/` (on macOS this happens inside the terminal's Wine bottle; progress is
   streamed back to the window).
2. **Detect** — `analyse()` finds swings, sweeps, FVGs and CRT patterns using the detection
   thresholds in Settings; `keylevel_scan()` derives the order-block / breaker / CHoCH+MSS /
   inducement / support / resistance items from the same closed candles.
3. **Mark** — `keylevel_mark()` keeps only the key levels you have ticked (built-in + custom).
4. **Chart** — `render_chart()` writes an annotated PNG per symbol × timeframe into
   `Liquidity_Radar/charts/` (parallel worker pool).
5. **Verdict & alert** — `verdict_obj()` scores the confluences, `decide_alert()` decides whether
   an alarm fires, and the payload is saved to `Liquidity_Radar/last_scan.json`.

Nothing is sent anywhere; the only network socket opened is a local HTTP server on `127.0.0.1`
(random port) that serves `Liquidity_Radar/index.html` to the app's own window.

---

## Settings reference (`Liquidity_Radar/settings.json`)

Settings are saved automatically whenever you change something in the UI. Hand edits are validated
on load (`normalize_settings()` clamps every value).

| Key | Values |
|---|---|
| `appearance.theme` | `midnight` · `obsidian` · `daylight` · `ocean` |
| `appearance.accent` | any hex colour |
| `appearance.radius` | 0–32 px |
| `appearance.font_scale` | 0.8–1.35 |
| `appearance.density` | `comfortable` · `compact` |
| `scan.timeframes` | any combination of `M5 M15 M30 H1 H4 D1 W1` (default `["H4"]`) |
| `scan.candles` | 50–3000 (default 400) |
| `scan.auto` / `scan.interval_min` | auto-scan timer, 1–720 minutes |
| `scan.universe` | `core` · `all` · `market` · `volatility` · `watchlist` · `custom` |
| `scan.charts` | `all` · `setups` · `none` |
| `scan.workers` | 1–8 |
| `watchlist` | list of symbol names (max 300) |
| `detect.swing_k` | bars each side of a fractal swing (default 3) |
| `detect.sweep_recent` | sweep lookback in bars (default 12) |
| `detect.fvg_recent` | FVG lookback in bars (default 40) |
| `detect.min_pen_atr` | minimum sweep penetration in ATR (default 0.05) |
| `detect.min_gap_atr` | minimum FVG size in ATR (default 0.08) |
| `detect.crt_lookback` | CRT lookback in bars (default 6) |
| `alerts.enabled`, `alerts.min_level` | alert on/off, minimum level `soft` \| `setup` \| `critical` |
| `alerts.boost_volume`, `alerts.repeat_critical`, `alerts.voice`, `alerts.banner`, `alerts.only_on_change` | alarm behaviour |
| `alerts.chart_theme` | `dark` · `amoled` · `light` |
| `keylevels.selected` | ids of the built-in levels that are ticked |
| `keylevels.custom` | `[{id, name, base, bias, note}]` — your own levels (max 24) |
| `mt5.terminal_app` | path to `MetaTrader 5.app` (macOS) / `terminal64.exe` (Windows) |
| `mt5.wine_prefix`, `mt5.wine_loader`, `mt5.wine_dllpath`, `mt5.bridge_python` | macOS Wine bridge paths |
| `mt5.wait_sec` | how long **Reconnect** keeps retrying (default 180 s) |

Universe modes: `core` = forex + crypto + commodities + indices + synthetics (no stocks/ETFs);
`all` = every symbol on the terminal including stocks and ETFs; `market` = the terminal's Market
Watch; `volatility` = volatility indices only; `watchlist`; `custom` = the typed symbol list.

---

## Files

```
MT5KL/
├── main.py                       # the app: Python + embedded HTML/CSS/JS
├── Liquidity_Radar_Scanner.py    # previous single-file build, kept for reference (no key-level
│                                 #   catalog, no Stop scan / Clear screenshots, no MT5 panel)
├── README.md
└── Liquidity_Radar/              # created at runtime — all state lives here
    ├── settings.json             # your settings (written on every change)
    ├── last_scan.json            # latest scan payload, re-loaded when you reopen the app
    ├── selftest.json             # written only by --selftest
    ├── app.log                   # log: startup, scans, MT5 probe/reconnect results
    ├── index.html                # UI, written out from main.py on every launch
    ├── charts/                   # annotated PNGs, one per SYMBOL__TIMEFRAME
    ├── data/                     # CSV candles pulled from the terminal
    └── sounds/                   # generated alarm WAVs
```

---

## Troubleshooting

**The status dot is red / "terminal not running".**
Open Settings → MetaTrader 5 connection → **Reconnect**. It launches the configured terminal app if
needed and waits (default 3 minutes) for it to answer. If the terminal itself needs a login, log in
first — the app attaches to an already logged-in terminal.

**"not connected — mt5.initialize() failed".**
The terminal process exists but is not accepting API calls yet (still starting, or a modal dialog is
open in it). Close the dialog / wait for the login to finish, then press Test again.

**"the MetaTrader5 python package is not importable here".**
On Windows: `pip install MetaTrader5` in the same Python that runs `main.py`. On macOS: the package
must be installed in the **Wine bottle's** Python — check `mt5.bridge_python` points at it.

**"Bridge python" check is red.**
`mt5.bridge_python` (default `C:\aria-mcp\Python311\python.exe`) is not a file inside the bottle.
Fix the path in the panel; the Bridge folder line shows the host folder that maps to `C:\aria-mcp`.

**A scan hangs or takes too long.**
Press **Stop scan** — it aborts the collector immediately and saves nothing. Then narrow the scan:
`Universe → Market Watch` or `Watchlist only`, one timeframe, fewer candles, or
`Screenshots → None`.

**Charts are missing from a result.**
Charts are only rendered for symbols that produced a result and match the screenshot policy
(`setups` skips pairs with fewer than 2 confluences). `matplotlib` must be importable by the host
Python that runs `main.py`.

**A key level I added doesn't appear on cards.**
Custom levels follow one of the nine built-in rules (`base`) and a direction. If nothing in the scan
matches that rule/direction, nothing is shown — untick/retick the chip in Settings to confirm it is
selected, and check that the base rule itself finds setups on that timeframe.

**No sound.**
`python3 main.py --test-sound critical` plays an alarm directly. On macOS audio goes through
`afplay` and the voice through `say`; on Windows through `winsound`/SAPI.

---

## Publishing notes

- The folder is not a git repository yet: `git init`, then commit.
- Runtime state is written into `Liquidity_Radar/`. If you don't want your own scan results, charts,
  candles, logs and saved settings on GitHub, add a `.gitignore` **before the first commit**:

  ```gitignore
  __pycache__/
  .DS_Store
  Liquidity_Radar/
  ```

  (Excluding `Liquidity_Radar/` is safe — the app recreates it, and `settings.json` with defaults,
  on first launch.)
- No API keys, account numbers or passwords are stored anywhere in the code or in `settings.json`.
