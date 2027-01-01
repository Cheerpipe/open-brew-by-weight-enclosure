# Open Brew by Weight enclosure

> **Work in progress.** These designs are still being tested and may change at any time.

3D-printable enclosures for the [Open Brew by Weight](https://github.com/Cheerpipe/Open-Brew-by-Weight)
controller: an ESP32-S3 Relay X1 board with the buzzer module. Every version shares the same board
mounts and openings; they differ in how much plastic they use and whether the 2×10 connector is held down.

The case is built from three kinds of parts:

- **Case:** the tray the board and the buzzer module screw into.
- **Bridge:** a cover that snaps into the case over the 2×10 dupont connector so it can't work loose.
- **Clip:** a small bar that holds the two halves of the bridge together at its open end.

## Versions

Each version is a complete kit in its own folder in [`print/`](print). Pick one and print everything in it.
Both bridge kits use the same bridge and clip.

| | Version | Total height | Parts |
|---|---|---|---|
| 1 | [Full case with bridge](#1-full-case-with-bridge) | 24.55 mm | Case, bridge, clip |
| 2 | [Minimal case with bridge](#2-minimal-case-with-bridge) | 24.55 mm | Minimal case, bridge, clip |
| 3 | [Open minimal case](#3-open-minimal-case) | 8.7 mm | Minimal case |

The board in the pictures is a rough model, only there to show the fit.

### 1. Full case with bridge

Folder: [`print/1-full-case`](print/1-full-case)

![Full case with the bridge](images/1-full-case.png)

The full-height case (18.1 mm walls) with a cable labyrinth on the side, plus the bridge: a thin 1.6 mm plate flush
with the lips that hold the connector housing, so the whole thing is only 24.55 mm tall. Wires leave through the slit
in the plate and start to bend just above the housing, so fold them gently.

### 2. Minimal case with bridge

Folder: [`print/2-minimal-case-and-bridge`](print/2-minimal-case-and-bridge)

![Minimal case with the bridge](images/2-minimal-case-and-bridge.png)

A low tray with a rounded rim 2 mm above the board, keeping full-height walls only where the bridge snaps in.
It comes with the same bridge and clip as the full case, with the least plastic of the two. The wires leave over the rim.

### 3. Open minimal case

Folder: [`print/3-minimal-case-only`](print/3-minimal-case-only)

![Open minimal case](images/3-minimal-case-only.png)

Only the low tray: the full 3.2 mm floor, the board and module rests, and the rounded rim. It protects and
insulates the bottom of the board and uses about 25 % less plastic than the full case. There is no bridge, so
nothing holds the 2×10 connector down.

## Printing

Print in **PETG at minimum** (or ABS / a heat-resistant composite like glass-fiber PETG). Never use PLA — the controller sits inside a hot espresso machine where PLA will soften and warp.

Settings for PETG. The files are already oriented for the bed, so don't rotate them.

- **Supports:** off for all parts.
- **Layer height:** 0.2 mm.
- **Walls:** 3–4.
- **Infill:** 30–40 % for the case and the bridge, 100 % for the clip.
- **Adhesion:** a 3–5 mm brim on the bridge.

Each kit folder has the parts in STL, 3MF and OBJ.

## What you'll need

- 4× M2.5, M3, or M3.5 / #6-32 × 5 mm pan head screws (or similar, up to ~7.5 mm head diameter), not countersunk. The length doesn't include the head. They thread straight into the printed bosses using multi-size trilobular self-tapping bores that go all the way through the floor, and 8.0 mm wall relief pockets above the PCB give wider screw heads room to seat straight without hitting the inner walls. No inserts needed.
- One 2×10 dupont housing, with pin 1 marked on both the housing and the board.
- Cable ties about 2.5 mm wide (versions 1 and 2).

## Assembly

1. Screw down the board and the buzzer module.
2. Plug in the buzzer connector, which sits against the stop, and the 2×10 connector.
3. Slide the bridge over the wires and press it down until it clicks into the case.
4. Slide the clip onto the two horns from the open end until it stops against the bridge. It is a short bar with a
   through hole for each horn, so it holds the halves apart and together, and a ridge in each hole rides in the horn's
   notch. It is symmetric, so it goes on any way round.
5. Tie the wires leaving the case to the bridge slots with a cable tie.

To remove the clip, pull it straight back off the horns. If it still works loose, put a drop of cyanoacrylate glue on the horns before sliding it on.

## Changing the design

The models are written in Python, so every dimension is a named value you can change and rebuild.

| Folder | Contents |
|---|---|
| [`src/`](src) | `case.py` holds the case, the bridge and the clip; `board.py` is a rough model of the board, used only to check fit. |
| [`viewer/`](viewer) | `make_viewer.py` builds a single-file 3D viewer of everything assembled; `render_images.py` renders the pictures in `images/`. |
| [`print/`](print) | The ready-to-print files, one folder per kit. |

You need Python 3 (tested with 3.14). Run these from the repository folder:

```bash
python3 -m venv venv
```

```bash
venv/bin/pip install -r requirements.txt
```

```bash
venv/bin/python src/case.py
```

```bash
venv/bin/python viewer/make_viewer.py && open viewer/viewer.html
```

`src/case.py` writes the files in `print/` and lists each part with its size. The viewer is a single HTML file
that loads its 3D library from the internet; on Linux use `xdg-open` instead of `open`. Drag to rotate, scroll to
zoom, and use the checkboxes to show or hide parts. `venv/bin/python viewer/render_images.py` redraws the pictures.

### If something doesn't fit

Printers differ. Change one value near the top of `src/case.py` and rebuild:

| Value | Adjusts |
|---|---|
| `SELFTAP_TRILOBE` | Multi-size trilobular self-tapping bore `(inscribed, circumscribed)` diameter in mm, `(2.4, 3.5)` by default (fits M2.5, M3, and M3.5 / #6-32). See [Screw hole size](#screw-hole-size). |
| `SCREW_HEAD_CLEAR_D` | Diameter of the vertical wall relief pockets above the PCB at the three corner screw holes (`8.0` mm by default). |
| `HOUSING_H` | Height of your 2×10 dupont housing. |
| `PLATE_T` | Thickness of the bridge plate (1.6 mm). It sits flush with the lip tops, so a thicker plate grows downwards into the lips. |
| `P4_WIRES`, `P4_PLUG`, `P4_GAP` | Plug on the 1×6 P4 header. `P4_WIRES` lists the pins that have wires (default 1 and 5, counting from 1 at the pin nearest the case's right wall); the bridge covers the rest of the plug and opens a slot only over those. If your pin numbering runs the other way, use `(2, 6)`. `P4_GAP` is the gap above the plug (0.2 mm): raise it if the bridge will not snap in. `P4_PLUG` is the plug footprint. |
| `SNAP_BUMP`, `SNAP_CLEAR` | Bridge-to-case snap: first number of each point is the hook depth (1.2 mm). Raise it to hold harder, lower it if the bridge is too hard to press in. `SNAP_CLEAR` is the groove clearance: lower it if the bridge rattles. |
| `CLIP_CLEAR` | Clip fit, 0.19 mm by default (picked from a printed test): raise it if the clip will not slide on, lower it if it is loose. `CLIP_WALL` and `CLIP_T` set the wall beside and above/below the holes. |
| `SPK_STOP_FACE_X` | Position of the buzzer connector stop. |

#### Screw hole size

The four bosses use multi-size trilobular self-tapping bores that run all the way through the boss and the floor, paired with vertical wall relief pockets (`SCREW_HEAD_CLEAR_D = 8.0` mm) above the PCB so wider M3 and M3.5 / #6-32 screw heads seat vertically without catching the inner walls. The three-lobe crush profile grips M2.5 on the lobe crests while giving M3 and M3.5 threads relief valleys for displaced PETG so the boss doesn't bind or split.

To tune the bore or head clearance, edit these lines near the top of `src/case.py`:

```python
INSERT_HOLE = 3.4
SELFTAP_TRILOBE = (2.4, 3.5)
SCREW_HEAD_CLEAR_D = 8.0
```

Adjust `SELFTAP_TRILOBE` (inscribed and circumscribed diameters in mm) or `SCREW_HEAD_CLEAR_D`, then run `venv/bin/python src/case.py` to rebuild every case in `print/`. Make `SELFTAP_TRILOBE` smaller if your screws feel loose, or larger if they are too tight to drive. If you prefer heat-set inserts, set `SCREW_MODE = "insert"` on the line above it: the holes then use a round `INSERT_HOLE` and stop 3.2 mm down instead of going through.

## License

[AGPL-3.0-or-later](LICENSE), the same as [Open Brew by Weight](https://github.com/Cheerpipe/Open-Brew-by-Weight).
This covers the Python sources, the printable files and the pictures. The Open Brew by Weight logo engraved on the
bridge is licensed under [CC BY 4.0](LICENSES/CC-BY-4.0.txt).
