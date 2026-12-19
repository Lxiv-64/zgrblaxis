# ZGrblAxis — GRBL-controlled extension table for EzCad2 / SplitMark2

A small plugin for **EzCad2** that lets the **SplitMark2** plugin drive an extension table with a **GRBL** controller
instead of the laser board (LMC) axis outputs.

**Download:** see the **Releases** page of this repository (zip package with the plugin, configuration template and
documentation).

## What's new in 0.2

- **Homing / limit switches (optional, `UseHoming=1`)** — `$H` on connect or on the vendor "Axis must be homed"
  prompt; new **Home now ($H)** button in the ZGrblAxis dialog; the homed point becomes the work zero.
- **Diagonal moves (`CombineMoves=1`)** — the Y-then-X table step can be merged into one `G1 X.. Y..` move.
- **Vendor position buttons work** — `Special pos`, `Origin`, `Goto special position when finish`, `Special motion`.
- **Abort dialog (`AbortPrompt=1`)** — after Esc you are asked whether to return the table to the origin
  (Yes / No / Cancel = home + return).
- **Fixes** — after an interrupted job the next Mark no longer shifts; the first **Zero here** no longer moves the
  table to the centre; jog buttons respect **Invert**; manual steps with `CombineMoves=1` respond immediately; the
  ini file keeps readable comments after saving from the dialog.

Full list: the release notes of **v0.2** on the Releases page.

---

## Why

Stock SplitMark2 can move the table only through the LMC (BJJCZ) board — and only the axes that board provides and
that are enabled in its configuration. ZGrblAxis intercepts the axis moves requested by SplitMark2 and forwards them
to an external GRBL controller over a serial (USB) port:

- any table axis (X, Y, Z) — independent of what the laser board supports;
- SplitMark2's own splitting logic stays untouched (split size, cell splitting of large objects, Force split,
  Force all split, cross split, Bi-direct, etc.);
- **repeat each segment N times** — optional field right in the SplitMark2 dialog;
- settings window: port selection / GRBL auto-detect, jog & move tests, travel limits, start point shift,
  GRBL parameters (`$$`) reader/writer with profile save/load;
- English and Russian UI (`Lang=en|ru`, English by default).

## Requirements

- Windows, **EzCad2 2.14.10 or 2.14.11** (32-bit). Other builds are not supported.
- The **SplitMark2** plugin installed in EzCad2 (`<EzCad2>\plug\Splitmark2.plg`).
  > **Note:** SplitMark2 is a separate third-party plugin for EzCad2 and is **not included** in this package.
  > If your EzCad2 installation does not have it (some sellers do not bundle it), you can find it on the internet
  > (search for "SplitMark2 EzCad2 plugin") and copy `Splitmark2.plg` into the EzCad2 `plug` folder.
- An extension table driven by **GRBL 1.1** over USB serial (e.g. GRBL board on X/Y/Z steppers), connected to the PC.
- No limit switches are required (optional homing is supported: `UseHoming=1`, see below).

## Installation

1. Close EzCad2.
2. Copy **`ZGrblAxis.plg`** and **`ZGrblAxis.ini`** from the package into `<EzCad2>\plug\`.
3. Start EzCad2 — a new menu item **`Laser → GrblAxis`** appears.

To disable or uninstall: remove `ZGrblAxis.plg` from `plug` (or set `Enable=0` in `ZGrblAxis.ini` — the menu item
remains but the plugin does nothing). SplitMark2 itself is never modified on disk.

## First run

Open **`Laser → GrblAxis`**. The window has these blocks:

- **Connection** — `Port` (`AUTO` finds the controller automatically, or choose a COM port manually), **Find GRBL**
  button, `DeviceId`/`Vid`/`Pid` (optional identification, filled automatically when a port is chosen),
  `Speed, mm/min` (table traverse speed, e.g. 1000–1500 for testing), `Baud` (115200),
  "Center on connect (G53+G92)" — on connect drive to the table "center" (GRBL machine zero by default; the
  "Zero here" point for the current session once you pressed it) and set the work frame;
  "Homing ($H…)" — leave off (for hardware with limit switches).
- **Axes** — `LMC axis 0 → logical` / `LMC axis 1 → logical` (what logical axis 0=X, 1=Y, 2=Z each physical axis
  drives), **GRBL letters** (which axis of your GRBL controller moves for logical X/Y/Z, e.g. `X` and `Z` if your
  table uses X and Z), **Invert** (direction inversion). The line below the fields shows the resulting mapping,
  for example `LMC axis0 → X → GRBL X ; axis1 → Y → GRBL Z (inv.)`.
- **Travel limits** — software limits per axis in mm from zero. A move beyond a limit is not sent and the job is
  aborted with a message.
- **Start shift** — numeric shift of the start point (mm, machine coordinates).
- **Jog / tests** — step size, `X− X+ Y− Y+` manual moves, **Zero here (G92)** (make the current position the work
  zero and the session "center"), **Go center (G53)** (go to the "center" and restore the frame), `Test X/Y +5→0`,
  "Verbose log".
- Buttons: **GRBL settings ($$)…**, **Open SplitMark2**, **Save** (writes `ZGrblAxis.ini`, window stays open),
  **Close**.

Typical first check: **Find GRBL** → `Test X` / `Test Y` (the table should move a few mm in the right direction;
if not, use **Invert**) → set limits → **Zero here (G92)** if needed → **Open SplitMark2**.

### GRBL settings ($$)

The window lists the controller parameters (`$N = value`). **Read ($$)** reads them from GRBL, **Apply** writes the
selected parameter, **Write all** writes the whole list, **Save/Load profile** stores/loads the list in
`GrblSettings.txt` next to the plugin. Be careful with motion/limit parameters (`$100..$132`) — wrong values make
the table move incorrectly.

## Start point: where the grid lands on the workpiece

SplitMark2 works in layout (document) coordinates: for each split cell the table moves to the cell centre, and the
grid starts at the **lower-left corner of the layout bounding box**. In other words, **table zero (set by
"Zero here" / G92) corresponds to layout point (0, 0)**.

Example — layout 250×250, working field 100×100 (3×3 cells):
1. In SplitMark2 set `Split Size X/Y = 100`.
2. In ZGrblAxis set **Travel limits** with margin for the whole route (e.g. ±130 mm) and make sure the table
   physically can travel that range from the chosen zero.
3. Set the start point in one of two ways:
   - jog the table so that the centre of the laser field is over the workpiece point matching layout (0, 0)
     (usually the layout centre if the drawing is centred) and press **Zero here (G92)**;
   - or keep the zero at the machine centre (`Go center (G53)`, also done automatically on connect) and enter
     **Start shift** in mm — the job is shifted in machine coordinates.

   **Zero here** is session-scoped: it makes the current point both the work zero (G92) and the table "center" —
   after it **Go center (G53)** and auto-center on connect lead to that point (the point is kept in plugin memory
   only: without homing, after an EzCad restart the "center" is the GRBL reset position again — press the
   button once more). On the very first **Zero here** the GRBL port is opened **without** the center move.
   With limit switches (`UseHoming=1`) the **Home now ($H)** button in the ZGrblAxis dialog runs the GRBL homing
   cycle: the homed point becomes the work zero (G92 X0 Y0 Z0) and the new "center" (machine zero).
4. Press **Save**.

At the end of a pass SplitMark2 returns the axes to the start position automatically.

## Choosing the Split Size (table travel and laser field)

The table position for every part equals the **document coordinate of the cell centre**; the work zero (G92,
**Zero here**) is the document point (0, 0). SplitMark2 builds the grid over the layout bounding box (bbox):

- cells per axis `n = ceil(Size / Split Size)` (minimum 1); the cell **centres** span `(n − 1) · Split Size`
  and are centred on the bbox centre;
- so the table travel needed for a layout of size `W` is `(n − 1) · S` (≈ `W − S`) — a **smaller** Split Size
  does not save travel, it increases it (the extreme cell centres come closer to the layout edges);
- every cell must fit into the laser field: `Split Size ≤ field size` (110 × 110 on the reference stand).

How to avoid running out of travel:

1. **Put the work zero in the middle of the layout** — place the drawing in the document so that the document
   origin (0, 0) is the layout centre, and press **Zero here** with the laser field centre over that point.
   Then the table travels `±(n − 1) · S / 2` — at most ±W/2 for any Split Size: for a 130 × 130 layout only
   ±65 mm. This is the recommended way.
2. Or, if the document origin is the layout corner (bbox 0 … W) and **Zero here** is at that corner, all cell
   coordinates are positive: `W/2 ± (n − 1) · S / 2`. Then check **Travel limits** (and the real table travel
   from that point): for 130 × 130 and limits ±125 — Split 5 → 2.5 … 127.5 (out of limits), Split 20 → 5 … 125
   (exactly at the limit), Split 50 → 15 … 115.
3. Keep `LimitMin`/`LimitMax` equal to the real physical travel of the table measured from the point where the
   zero is set — the plugin can only guard what you configured.

Example: layout 130 × 130, field 110, limits ±125, zero at the bbox corner (bbox 0 … 130):

| Split Size | cells per axis | parts | cell centres | max coordinate | fits |
|---|---|---|---|---|---|
| 5 | 26 | 676 | 2.5 … 127.5 | 127.5 | **no** (out of limits) |
| 10 | 13 | 169 | 5 … 125 | 125 | at the limit |
| 20 | 7 | 49 | 5 … 125 | 125 | at the limit |
| 25 | 6 | 36 | 2.5 … 127.5 | 127.5 | **no** |
| 50 | 3 | 9 | 15 … 115 | 115 | yes |
| 110 | 2 | 4 | 10 … 120 | 120 | yes |

`n = ceil(W / S)` makes the travel non-monotonic in `S` (Split 20 → 7 cells, Split 25 → 6 cells, different
spans). With the zero in the layout centre every row fits (±62.5 max).

## Using SplitMark2

- All native SplitMark2 settings work as usual (`Split Size X/Y`, `Force split`, `Force all split`,
  `Enable cross split`, `Bi-directior`, `Mark Selected`, `Continuous` …). Hover the controls to see short hints.
- **Repeat each segment N times:** the SplitMark2 dialog has an extra field **"Repeat per segment, N"**.
  With N > 1 every cell is marked N times before moving to the next cell. This is different from "Continuous",
  which repeats the entire job endlessly. The value applies to the current session; the ini key `RepeatN` is the
  default value shown when the dialog opens.
- Start marking with **Mark (F2)**. Pressing **Esc** stops the whole job immediately.
- If a job is interrupted (Esc), a dialog asks **"Marking was interrupted"**:
  **Yes** — move the table back to the origin (work zero, 0/0);
  **No** — leave the table where it stopped;
  **Cancel** — home the machine (`$H`) and then return to the origin (the Cancel button is shown when `UseHoming=1`).
  Set `AbortPrompt=0` to skip this dialog. If you answer **No**, the next job still starts from the right place —
  the plugin compensates the shift automatically.
- Vendor position buttons also work with a GRBL table:
  **`Special pos`** and **`Origin`** open the vendor dialogs (X / Y / Z fields, plus *Set current position*) —
  the values are stored and used as the special position and the mark origin;
  **`Goto special position when finish`** — after the job the table goes to *Special pos* instead of the start point;
  **`Special motion`** — the vendor menu (*Goto mark origin*, *Correct axis origin*, *Goto special position*, …).
  **`Param (F3)`** opens ZGrblAxis settings instead of the vendor parameters.
- `Light (F1)` is SplitMark2's own light aid, not marking; use **`Mark (F2)`** for real work.

## Configuration file (`ZGrblAxis.ini`)

The plugin creates and maintains the file in the `plug` folder next to itself (it is rewritten on every start;
comments are not preserved). `Key=Value`, inline comments after `;` or `#` are allowed.

| Key | Meaning | Default |
|---|---|---|
| `Enable` | 1 = plugin active; 0 = plugin does nothing (stock SplitMark2) | 1 |
| `Lang` | interface language `en` / `ru` | en |
| `Port` | `AUTO`, `COMx` or `FILE` (no hardware, commands to a log file) | AUTO |
| `Baud` | serial speed | 115200 |
| `DeviceId`, `Vid`, `Pid` | GRBL adapter identity for `Port=AUTO` | |
| `Feed` | table traverse speed, mm/min (0 = G0) | 1500 |
| `AxisId0`, `AxisId1` | logical axis (0=X, 1=Y, 2=Z) driven by physical axis 0/1 | 0, 1 |
| `GrblAxisX/Y/Z` | GRBL axis letter for logical X/Y/Z | X, Y, Z |
| `InvertX/Y/Z` | invert direction of logical axes | 0,0,0 |
| `ScaleX/Y/Z`, `OffsetX/Y/Z` | scale and offset, normally 1 and 0 | 1, 0 |
| `ShiftX/Y/Z` | start point shift, mm | 0 |
| `LimitMinX/MaxX/...` | software travel limits, mm from zero | ±80 |
| `ZeroOnConnect` | on connect drive to the "center" (G53) and set the work frame; "center" = GRBL machine zero until **Zero here** (then that point, for the session) | 1 |
| `UseHoming` | limit switches installed: home (`$H`) on connect and before homing requests; the homed point becomes work zero. Switch direction/inversion are configured in GRBL (`$22`, `$23`, `$5`) | 0 |
| `CombineMoves` | 1 = merge the two per-axis moves of a table step into one diagonal `G1 X.. Y..`; 0 = one `G1` per axis | 0 |
| `AbortPrompt` | 1 = after an interrupted job ask "return to the origin?" (Yes / No / Cancel = home + return) | 1 |
| `SettleMs` | pause after the table stops before marking, ms | 50 |
| `RepeatN` | default "repeat per segment" value | 1 |
| `VerboseLog` | 1 = detailed `GrblAxis.log` for diagnostics | 0 |

## Troubleshooting

- `GrblAxis.log` is written next to the plugin. For a detailed log enable **Verbose log** (or `VerboseLog=1`).
- `OUT OF LIMITS` message — the requested table position is outside **Travel limits**; enlarge limits or adjust the
  shift/zero.
- Table moves in the wrong direction — toggle **Invert** for that axis.
- Table does not move, no answer from GRBL — check **Port** / **Baud**, press **Find GRBL**, check USB cable and
  controller power; the controller must be GRBL 1.1.

## Notes and limitations

- SplitMark2 (third-party plugin) must be installed — see Requirements above.
- Tested with EzCad2 2.14.10 and 2.14.11. Other versions may not work.
- Limit switches / homing: optional (`UseHoming=1`). The plugin only issues the GRBL homing cycle `$H` and takes the
  homed position as work zero; switch wiring, direction and inversion are configured in GRBL (`$22`, `$23`, `$5`,
  `$24`, `$25`). Which axes take part in the homing cycle is fixed in the GRBL firmware build (`HOMING_CYCLE_*` in
  `config.h`): a stock 3-axis GRBL homes all three axes, so an axis without a switch must either be excluded by
  rebuilding the firmware or its limit input must be wired/jumpered. Not tested on this bench (no switches) — check
  it with your hardware before production use.
- The plugin moves a physical table. Check directions and travel limits with small moves before real marking;
  machine and laser safety are the operator's responsibility.
- The software is provided "as is", without any warranty.

## Feedback

Please describe your setup (EzCad2 build, GRBL table, axes mapping), what you did, what happened, and attach
`GrblAxis.log` (with **Verbose log** enabled) — this makes problems easy to reproduce and fix.
