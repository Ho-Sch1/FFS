# FFS — Free-Form Speaker Simulator

Draw a loudspeaker enclosure as a scale cross-section — walls, driver, port — and SPL, impedance
and cone excursion follow every move, instantly. There is no list of chambers and ducts to type:
the air between the walls is the model. Drag a fold, nudge a board, and watch the curves change.

![A cabinet drawn in FFS, with its curves beside it](images/01-draw.png)

https://github.com/user-attachments/assets/fc37197e-d6a9-442b-84b9-b6998098486a

The box from the video to open and play with: [vented.ffs](examples/vented.ffs)

**[→ Download](#download)** · **[Run it in the browser](https://ho-sch1.github.io/FFS/)** · free for non-commercial use ·
any browser (Windows, Linux, Mac) or as a Mac app · [Help](HELP.md) · [Tips](TIPS.md) · [Examples](EXAMPLES.md) · [File formats](FORMATS.md)

## Key features

### Not only simple boxes

Folded horns, tapped horns, transmission lines, bandpasses of any order, open baffles — if you can draw it,
FFS simulates it. Braces, stuffing, slot ports, corner channels and slanted side walls are part of
the drawing too.

![A folded tapped horn](images/03-complex.png)

This tapped horn to open: [TRL.ffs](examples/TRL.ffs)

### See it in 3D

Press K and the drawing becomes a 3D cabinet: turn it, cut it open, look inside. A good way to
get a feel for the build — and the boards can be dragged right there.

![3D view of a folded horn](images/05-3d.png)

![Cut open](images/05-3d-cut.png)

![X-ray view](images/05-3d-xray.png)

*Whole · cut open · X-ray. This horn to open: [FLHV.ffs](examples/FLHV.ffs)*

### Maximum output

How loud can it go? **Max output** (folded under the graphs) draws the level each limit allows —
cone excursion (Xmax), the driver's power, the air speed in the ports — and names the amplifier
that takes you there. You see which limit stops the design first, and at which frequency.

![Max output graph](images/04-max-output.png)

### Crossovers and wiring

Passive and active crossovers are part of the simulation, and so is the wiring. A passive R/L/C
ladder is solved together with the enclosure, so it sees the driver's real, uneven impedance and
moves the tuning too. Active filters chain Butterworth or Linkwitz-Riley alignments, single sections,
gain, delay, PEQ and a Linkwitz transform. The wiring editor puts drivers in series or parallel on
one amp output, and an output can be switched off to tune one chamber at a time.

![Crossover and wiring](images/08-crossover.png)

### 3D field: FEM and BEM built in

When it matters, a full 3D field solver (FEM inside the cabinet, BEM outside) checks the quick
model — standing waves across the box, how the cabinet bends the sound, off-axis curves. Runs in
the browser; the Mac app runs it natively and faster.

![3D field result](images/06-field.png)

### Air map

See where the air moves fast — at a fold, an edge, a port — or the pressure at a resonance,
coloured over the drawing or as a section through the 3D field. Hover over the map to read the
value at any spot.

![Air map in the drawing](images/07-airmap.png)

![Air map as a 3D field section](images/07-airmap-3d.png)

*In the drawing (quick model) · as a section through the 3D field*

### And more

Wall modes of the panels · listening room and
boundary placement · off-axis curves and polar diagram · a driver library · measurements as
overlays · plans, DXF and STEP export · the cross-section curve of a horn or line.

## Download

**[→ Latest release](../../releases/latest)**

- **FFS-Lite-x.y.z.zip** — runs everywhere: one HTML file, open it in any current browser (Windows,
  Linux, Mac). Nothing is installed, nothing is uploaded; it works offline.
- **FFS-x.y.z.zip** — the Mac app (macOS 14 or later, Apple silicon and Intel). Same program; it runs
  the 3D field natively and faster.
- **[In the browser](https://ho-sch1.github.io/FFS/)** — the latest FFS Lite without a download. Your
  documents stay on your computer here too. [Older versions](https://ho-sch1.github.io/FFS/versions/)
  are there for comparison.

On a tablet (Android, iPadOS) use the browser version with a mouse attached; the interface is not
made for touch.

**First start of the Mac app:** the app is not signed by Apple, so macOS blocks it the first time.
Double-click it once, then open System Settings › Privacy & Security, scroll down and click
**Open Anyway**. From then on it opens normally.

What changed from version to version: the [Changelog](CHANGELOG.md). How to use it: the [Help](HELP.md),
the same text as the program's own Help page.

## Examples

Cabinets to open and play with, with pictures: **[Examples](EXAMPLES.md)** (just started, more to come).

## Tips

Short clips of things that are not obvious at first sight: **[Tips](TIPS.md)** (just started, more to come).

## Questions and feedback

Please ask in the [FFS thread on diyAudio](https://www.diyaudio.com/community/threads/ffs-ffs-lite-interactive-enclosure-simulation-for-the-mac-and-cross-platform.442072/). Measurements of cabinets you built
are especially welcome.

## License

FFS is free for non-commercial use under the
[PolyForm Noncommercial License 1.0.0](LICENSE). The source code is not public.

For commercial use, for example designing cabinets you sell, please get in touch first:
send me a private message on diyAudio ([knorke](https://www.diyaudio.com/community/members/knorke.23750/)).
