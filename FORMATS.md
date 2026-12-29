# FFS file formats

Both files FFS reads and writes are plain **JSON** text (UTF-8). This page is for people who want to write
them from their own tools: a spreadsheet, a script, a Hornresp workbook.

- [`.ffs`](#the-ffs-document): a cabinet (walls, drivers, settings)
  - [more: tapered side walls, tube ports, passive radiators, stuffing](#more-tapered-side-walls-tube-ports-passive-radiators-stuffing)
  - [braces: flat braces and ribs](#braces-flat-braces-and-ribs)
  - [crossover: amplifier resistance, passive parts, active filters](#crossover-amplifier-resistance-passive-parts-active-filters)
- [`.ffsdrv`](#the-ffsdrv-driver-file): one driver
- [`.ffspr`](#the-ffspr-passive-radiator-file): one passive radiator

General rules for both: unknown keys are ignored, optional keys left out take their defaults, and a value
you don't have is best left out (never write `null`). JSON allows no comments: the annotated listings
below are for reading; the clean files are in [examples](examples).

## The `.ffs` document

Clean file: [examples/format-example.ffs](examples/format-example.ffs). Open it in FFS to see the box.

FFS draws the cabinet as **one 2D cross-section** (a side view: x to the right, **y grows downward**, all in
metres). The third axis (the depth, into the screen) is not drawn: the section is extruded by
`defaultDepthM` and closed by two flat side walls. Everything else FFS derives from the walls by itself;
there is no "port", "chamber" or "horn" object to write:

- walls that close a region make a chamber;
- two walls running side by side make a channel (vent, line, horn fold);
- a **gap between two wall ends is an opening that radiates** (vent mouth, horn mouth).

So a folded horn or a transmission line from a section drawing is written as walls only, exactly like the
vent in this example: a bass-reflex box with its vent drawn as a channel along the bottom.

```
      D (top)
    +-----------------------+
    |                       |
  A |  O driver             | C (back)
    |                       |
    +---------------E----+  |      E = shelf; air flows around its back end
  mouth   channel           |
    +-----------------------+
      B (bottom)
```

```jsonc
{
  // ---- required ----
  "defaultDepthM"      : 0.30,   // INNER depth of the box along the undrawn axis, m (between the side walls' inner faces)
  "listeningDistanceM" : 1.0,    // microphone distance from the driver, m
  "stuffingRegions"    : [],     // damping material; empty = none (the key is required, the list may be empty)

  // ---- walls ("panels") ----
  // Each wall is a straight board from point a to point b, given ON ITS CENTRELINE (the board's middle),
  // with its thickness. A corner or T-joint: let the centrelines END IN THE SAME POINT -- FFS joins them.
  // Here: outer centreline rectangle 0.319 x 0.419 m, 19 mm boards = inner air 0.300 x 0.400 m.
  // "id" = any UUID, unique in the file; drivers refer to their wall by it.
  "panels" : [
    { "id" : "00000000-0000-0000-0000-00000000000A", "a" : [0, 0],         "b" : [0, 0.37],      "thicknessM" : 0.019 },  // A front baffle, stops above the channel
    { "id" : "00000000-0000-0000-0000-00000000000B", "a" : [0, 0.419],     "b" : [0.319, 0.419], "thicknessM" : 0.019 },  // B bottom
    { "id" : "00000000-0000-0000-0000-00000000000C", "a" : [0.319, 0.419], "b" : [0.319, 0],     "thicknessM" : 0.019 },  // C back
    { "id" : "00000000-0000-0000-0000-00000000000D", "a" : [0.319, 0],     "b" : [0, 0],         "thicknessM" : 0.019 },  // D top
    { "id" : "00000000-0000-0000-0000-00000000000E", "a" : [0, 0.37],      "b" : [0.22, 0.37],   "thicknessM" : 0.019 }   // E shelf: starts where A ends (one joint), stops 80 mm short of C
  ],
  // The front opening between A's end (0, 0.37) and B's start (0, 0.419) is the vent mouth: nothing else is needed.
  // Channel: 30 mm clear height x 0.30 m depth x ~0.23 m long -> tuning roughly 50 Hz.
  "defaultWallThicknessM" : 0.019,  // optional (default 0.019): thickness of the two UNDRAWN side walls

  // ---- drivers ----
  "drivers" : [
    {
      "id"      : "00000000-0000-0000-0000-0000000000D1",  // any UUID
      "panelID" : "00000000-0000-0000-0000-00000000000A",  // the wall it is mounted in
      "t"       : 0.35,     // position along that wall, 0 = at a, 1 = at b (here 0.35 x 0.37 m below the top)
      "facing"  : "left",   // which way the cone's FRONT points: "left" or "right" of the direction a -> b,
                            // with left = (-dy, dx) for d = b - a. Wall A runs (0,0) -> (0,0.37), i.e. +y,
                            // so left = (-1, 0) = out of the box. Pick the side that is outside.
      "name"    : "Woofer", // optional label
      // optional "rearMounted" : true = mounted from BEHIND its wall (tapped horns, drawn slots): the rim sits at
      //   the wall's inner face and the cutout bore stands as air in front of the cone -- counts in the simulation.
      //   Left out = flush with the outer face.
      "parameters" : {      // exactly the content of an .ffsdrv file (see the .ffsdrv section below); required: fs qms re le sd bl mms
        "fs" : 38.0, "qms" : 4.5, "re" : 5.6, "le" : 0.80, "sd" : 220.0, "bl" : 9.8, "mms" : 28.0,
        "xmaxMm" : 6.5,
        "cutoutDiameterM" : 0.186, "mountingDepthM" : 0.095
      }
    }
  ],

  // ---- optional: simulation settings (defaults if left out) ----
  "driveVoltageV"         : 2.83,  // drive voltage, V RMS
  "displayMinFrequencyHz" : 10,    // swept / shown frequency range, Hz
  "displayMaxFrequencyHz" : 1000,
  "baffleStepEnabled"     : true   // diffraction of the cabinet's front (default false = free-field 4pi)
  // Optional "sectionView": "top" = the drawing is a TOP view (depth then is the height); absent = side view.
  // Tube ports, passive radiators, tapered side walls, stuffing: see the next section.
  // Crossovers: see the crossover section below.
  // Everything else FFS writes (braces, corner lines, wiring, curves, snapshots, view settings,
  // the "!" banner FFS puts first for the Finder icon) is optional and best left to FFS.
}
```

## More: tapered side walls, tube ports, passive radiators, stuffing

Clean file: [examples/format-example-2.ffs](examples/format-example-2.ffs): a closed box of the same size, here a
wedge (0.30 m deep at the front, 0.20 m at the back), with a round tube port in the baffle and a 30 mm
lining of fibre fill on the back wall. Keys already explained above are not commented again.

```jsonc
{
  "defaultDepthM"      : 0.30,   // inner depth where no anchor says otherwise -- here: at the front
  "listeningDistanceM" : 1.0,

  // ---- walls; one of them carries "depthM" ----
  // "depthM" on a wall = the box's INNER depth at that wall's middle. The two side walls are flat planes:
  // with ONE such wall, the depth runs linearly from depthM there to defaultDepthM at the far side of the
  // drawing (here: 0.20 m at the back, 0.30 m at the front: a wedge seen from above).
  // With TWO parallel walls carrying depthM, it runs linearly between those two. At most two walls carry one.
  "panels" : [
    { "id" : "00000000-0000-0000-0000-00000000000A", "a" : [0, 0],         "b" : [0, 0.419],     "thicknessM" : 0.019 },  // A front baffle
    { "id" : "00000000-0000-0000-0000-00000000000B", "a" : [0, 0.419],     "b" : [0.319, 0.419], "thicknessM" : 0.019 },  // B bottom
    { "id" : "00000000-0000-0000-0000-00000000000C", "a" : [0.319, 0.419], "b" : [0.319, 0],     "thicknessM" : 0.019,
      "depthM" : 0.20 },                                                                                                  // C back: 0.20 m deep
    { "id" : "00000000-0000-0000-0000-00000000000D", "a" : [0.319, 0],     "b" : [0, 0],         "thicknessM" : 0.019 }   // D top
  ],

  "drivers" : [
    { "id" : "00000000-0000-0000-0000-0000000000D1", "panelID" : "00000000-0000-0000-0000-00000000000A",
      "t" : 0.35, "facing" : "left",
      "parameters" : { "fs" : 38.0, "qms" : 4.5, "re" : 5.6, "le" : 0.80, "sd" : 220.0, "bl" : 9.8, "mms" : 28.0 } }
  ],

  // ---- tube ports ----
  // A port is a tube through a wall, placed like a driver (panelID, t). Its "facing" is the direction the
  // TUBE runs from the wall: into the box (usual) or out of it. Length = the whole tube, wall included.
  "ports" : [
    { "id" : "00000000-0000-0000-0000-0000000000F1",
      "panelID" : "00000000-0000-0000-0000-00000000000A",
      "t" : 0.80,              // low on the baffle
      "facing" : "right",      // wall A runs +y, so right = (+1, 0) = into the box
      "shape" : "round",       // "round" (diameterM) or "slot" (heightM x slotDepthM)
      "diameterM" : 0.05,      // inner diameter
      "heightM" : 0.05,        // slot height; unused for a round port but REQUIRED (any value)
      "lengthM" : 0.15 }
      // slot instead: "shape" : "slot", "heightM" : 0.03 (in the drawing plane), "slotDepthM" : 0.20
      //   (along the undrawn axis; left out = the full inner depth), "lengthM" : 0.15
      // optional: "flared" : true (round only) = FFS's printable flared port, lengthM is then its overall length
  ],

  // ---- stuffing ----
  // A region grows from "seedPoint" through the air up to "extentM" (measured along the air, not through walls).
  // "seedPoint" is not calculated from anything: it is the spot you click when you place stuffing in FFS. Same
  // coordinates as the walls (absolute, m, y down), but it must lie in the AIR, not on a wall's centerline: a volume
  // fill seeded inside the wood does nothing. "extentM" is a radius, not a diameter. To fill a piece of a channel: seed midway
  // between its two walls, extentM = about half the piece's length; several regions in a row for a longer one.
  // Where regions overlap, the nearer seed wins; densities do not add up.
  // Fibre fill by its density in kg/m^3: polyester wadding, or with "fiberClass" : "dense" (firm polyester mat) |
  // "mineral" (glass or rock wool). Open-cell foam instead: "foamPoreM" : 0.0002 (PU) | 0.00015 (melamine).
  // With "liningThicknessM" it is a LINING: only that thick along the walls, and extentM then runs along the wall.
  "stuffingRegions" : [
    { "id" : "00000000-0000-0000-0000-0000000000A1",
      "seedPoint" : [0.29, 0.21],   // just inside the back wall
      "densityKgM3" : 10,           // fibre fill, 10 kg/m^3
      "extentM" : 0.30,             // reaches 0.30 m along the wall each way
      "liningThicknessM" : 0.03 }   // 30 mm lining; leave out for a volume fill
  ]
}
```

A **passive radiator** is placed exactly like a driver; its `parameters` are the content of an
[`.ffspr`](#the-ffspr-passive-radiator-file) file. In the box above, one in the back wall instead of the port:

```jsonc
"passiveRadiators" : [
  { "id" : "00000000-0000-0000-0000-0000000000B1",
    "panelID" : "00000000-0000-0000-0000-00000000000C",   // back wall C
    "t" : 0.5,
    "facing" : "left",      // C runs (0.319,0.419) -> (0.319,0), i.e. -y, so left = (+1, 0) = out of the box
    "parameters" : { "sd" : 220.0, "mms" : 90.0, "fs" : 20.0, "qms" : 8.0, "xmaxMm" : 15 } }
]
```

Not described here, because they are still changing: corner channels, board cutouts, stuffing mats.
To see how FFS writes something, draw it in FFS, save, and look into the file.

## Braces: flat braces and ribs

A brace takes air out of the box (the simulation debits its volume where it stands) and stiffens the walls
(wall modes, 3D Field, STEP export). Two kinds, both in the list `"braces"`:

- a **flat brace** is a board lying PARALLEL to the drawing, somewhere in the undrawn depth: a window
  brace, a shelf brace with holes. You give its outline in the section and its thickness;
- a **rib** stands SQUARE on the undrawn side walls: drawn like a wall (centreline + thickness), standing
  `reachM` from the side wall into the depth.

In the bass-reflex box of the first example, a window brace in the middle of the depth plus a rib on both
side walls:

```jsonc
"braces" : [
  { "id" : "00000000-0000-0000-0000-0000000000E1",   // flat brace
    "thicknessM" : 0.019,     // its thickness along the depth
    // outer ring in the section, m; the last point joins the first (do not repeat it). It may overlap the walls.
    "outline" : [[0.0095, 0.0095], [0.3095, 0.0095], [0.3095, 0.3605], [0.0095, 0.3605]],
    // optional: openings, each a ring inside the outline (here one window 0.20 x 0.25 m)
    "holes" : [[[0.06, 0.06], [0.26, 0.06], [0.26, 0.31], [0.06, 0.31]]]
    // optional "count" : 2 = two such boards, at the thirds of the depth (n boards: n + 1 equal parts); default 1
    // optional "depthOffsetM" : 0.05 = count 1: moved that far off the middle of the depth (toward the viewer);
    //   count 2: both boards that far off the middle, one each way. Left out = centred / at the thirds.
  },
  { "id" : "00000000-0000-0000-0000-0000000000E2",   // rib
    "thicknessM" : 0.019,     // board thickness in the section
    "rib" : { "a" : [0.16, 0.0095], "b" : [0.16, 0.3605],   // centreline, like a wall's
              "reachM" : 0.05 }  // how far it stands into the depth from EACH side wall (both sides by default)
    // no "outline" for a rib: FFS builds it from the centreline and thickness
    // optional in "rib": "layers" : ["back"] / ["front"] = one side wall only; ["back", "middle", "front"] adds a bar
    //   as wide as the reach in the middle of the depth. "full" : true = through the whole depth (a board of its own).
  }
]
```

FFS can also write rib parts through the whole depth (`parts`, a ring frame) and bevels (`bevels`); draw
those in FFS rather than writing them.

## Crossover: amplifier resistance, passive parts, active filters

Each driver can carry its own `"crossover"`, next to `"parameters"`. It sits between the amplifier and
the voice coil: first the active filter (if on), then the passive ladder (if on). Leave the key out and
the coil hangs directly on the amplifier, with the drive voltage `driveVoltageV`.

**The amplifier's output resistance** (Hornresp's `Rg`) has no key of its own. Write it as a resistor in
series. Include the cable, if you know it.

```jsonc
"drivers" : [
  { "id" : "...", "panelID" : "...", "t" : 0.35, "facing" : "left", "parameters" : { ... },
    "crossover" : {
      "passiveEnabled" : true,     // ALWAYS write both switches (see below)
      "activeEnabled"  : false,
      "rungs" : [
        { "series" : { "single" : { "_0" : { "kind" : "r", "value" : 0.1 } } },   // Rg = 0.1 ohm
          "shunt"  : { "empty" : {} } }
      ]
    } }
]
```

**Passive ladder.** `rungs` holds up to three rungs, amplifier side first. Each rung has a `series` part
(in line with the coil) and a `shunt` part (across the line, after the series part). Both keys are
required; an unused one is `{ "empty" : {} }`.

| part | JSON | |
|---|---|---|
| none | `{ "empty" : {} }` | |
| one element | `{ "single" : { "_0" : E } }` | |
| two elements | `{ "pair" : { "_0" : E, "_1" : "series", "_2" : E } }` | `"_1"`: `"series"` or `"parallel"` |

An element `E` is `{ "kind" : "r", "value" : 0.1 }`, with `kind` `"r"` (ohm), `"l"` (mH) or `"c"` (µF).
A coil's DC resistance is an `"r"` in series with it (a `pair`). Example, a 2nd-order low-pass
plus Rg:

```jsonc
"rungs" : [
  { "series" : { "pair" : { "_0" : { "kind" : "r", "value" : 0.1 }, "_1" : "series",
                            "_2" : { "kind" : "l", "value" : 2.2 } } },          // Rg + 2.2 mH
    "shunt"  : { "single" : { "_0" : { "kind" : "c", "value" : 330 } } } }       // 330 µF across
]
```

**Active filter.** A chain of blocks before the amplifier (voltage gain only; the amplifier then drives
the passive ladder and the coil):

```jsonc
"crossover" : {
  "passiveEnabled" : false,
  "activeEnabled"  : true,
  "activeFilter" : { "stages" : [
    // first five keys required in every block
    { "type" : "lowpass", "order" : 4, "frequencyHz" : 80, "q" : 0.7071, "enabled" : true,
      "alignment" : "Linkwitz-Riley" },          // or "Butterworth"; absent = one bare section (order 1 or 2, with q)
    { "type" : "gain",    "order" : 2, "frequencyHz" : 100, "q" : 0.7071, "enabled" : true, "gainDB" : -3 }
  ] }
}
```

| `type` | reads |
|---|---|
| `"lowpass"`, `"highpass"` | `order`, `frequencyHz`; with `alignment`: Butterworth order 2..8, Linkwitz-Riley 2/4/6/8; without: order 1 or 2 with `q` |
| `"peaking"` | `frequencyHz`, `q`, `gainDB` |
| `"gain"` | `gainDB` |
| `"delay"` | `delayMs` |
| `"linkwitzTransform"` | `frequencyHz` + `q` (the box now), `targetHz` + `targetQ` (the target) |

Both parts can be on at once. **Write `passiveEnabled` and `activeEnabled` both, always:** a file with
only `activeEnabled` is read as an old-style crossover with everything off.

Several drivers on one amplifier channel (series/parallel, a crossover for the whole group) are
described by `"wiring"`. Draw them in FFS and look into the saved file.

## The `.ffsdrv` driver file

Clean file: [examples/format-example.ffsdrv](examples/format-example.ffsdrv). The driver's **name is the
file name** (`Maker_Model.ffsdrv`). The same object, as `"parameters"`, holds each driver inside an `.ffs`.

Qes, Qts, Vas and Cms are **not stored**: FFS derives them from the seven required values.

The voice coil has three models; use exactly one:

| model | keys | impedance |
|---|---|---|
| plain (datasheet data: use this) | `le` only | Re + jωLe |
| power law (Wright) | `le` + `leLossN` | Re + K(jω)ⁿ, K = Le·(Le/Re)ⁿ⁻¹; n = 1 is the plain model |
| Thorborg (L2R), fitted to a measured impedance | any of `leb`, `rss`, `ke` | Re + jωLeb + (Le ‖ Rss ‖ Ke·√(jω)) |

As soon as any of `leb`, `rss`, `ke` is present the third model is used and `leLossN` is ignored.
With `leb` present, `le` means the bound inductance of the parallel branch, not the series one.

```jsonc
{
  // ---- required: Thiele-Small ----
  "fs"  : 38.0,     // free-air resonance, Hz
  "qms" : 4.5,      // mechanical Q
  "re"  : 5.6,      // DC voice-coil resistance, ohm
  "le"  : 0.80,     // inductance, mH. Simple model: THE coil inductance (series). With "leb" present: the BOUND inductance of the parallel branch (see below)
  "sd"  : 220.0,    // effective cone area, cm^2
  "bl"  : 9.8,      // force factor, T*m
  "mms" : 28.0,     // moving mass INCLUDING air load, g (as on the datasheet)
  // Qes, Qts, Vas, Cms are NOT stored: FFS derives them from the seven above.

  // ---- voice coil: pick ONE of three models ----
  // (a) plain:        only "le"                       -> Z = Re + jwLe                 (datasheet data: use this)
  // (b) power law:    "le" + "leLossN"                -> Z = Re + K(jw)^n, K = Le(Le/Re)^(n-1)  (Wright; n = 1 is (a))
  // (c) Thorborg L2R: "leb" and/or "rss" / "ke"       -> Z = Re + jwLeb + (Le || Rss || Ke*sqrt(jw))
  //     As soon as ANY of leb/rss/ke is present, (c) is used and leLossN is ignored.
  //     Only for a model FITTED to a measured impedance curve. Without leb, "le" stays the series coil and the
  //     parallel branch holds only rss/ke.
  "leb" : 0.15,     // (c) free (series) stray inductance, mH; its presence turns "le" into the parallel (bound) inductance
  "rss" : 12.0,     // (c) parallel-branch resistance, ohm (eddy-current loss)
  "ke"  : 0.08,     // (c) semi-inductance, ohm*sqrt(s) ("SH", Scan-Speak prints it); exponent fixed at 1/2
  // "leLossN" : 0.7,  // (b) semi-inductor exponent, default 1; ignored here because (c) is in use

  // ---- optional: ratings ----
  "xmaxMm"  : 6.5,  // linear excursion, one-way peak, mm (0/absent = not given; the max-output reading then skips it)
  "powerW"  : 150,  // continuous power handling, W (0/absent = not given)
  "weightKg": 2.4,  // net weight, kg; only the wall-mode calculation reads it (absent = estimate from Sd)

  // ---- optional: chassis, all in METRES, depths from the FRONT face of the baffle ----
  // Display, build plan, 3D view / STEP and the 3D field. Absent = defaults derived from Sd.
  "cutoutDiameterM"  : 0.186,  // baffle cutout diameter (front mounting)
  "mountingDepthM"   : 0.095,  // front face of baffle to the back of the motor (datasheet "mounting depth", NOT overall depth incl. flange)
  "coneDepthM"       : 0.055,  // front face of baffle to the dust cap
  "dustCapDiameterM" : 0.045,  // dust cap diameter
  "magnetDiameterM"  : 0.120,  // motor outer diameter
  "magnetHeightM"    : 0.040,  // motor height (magnet + plates), from the back of the motor forward
  "flangeThicknessM" : 0.008,  // basket flange thickness; read only when the driver is rear-mounted

  // ---- optional: other ----
  "leakageQl" : 100,       // leak between the cone's two sides: phase plug (confirmed case), porous surround or dust cap; lower = leakier; absent or 0 = 100
  "softBasket": false      // true = stamped/plastic basket (wall modes only); absent = die-cast
  // "outlineM": [[r, z], ...]  // traced basket profile in metres; FFS writes it from a DXF -- don't generate
  // "ignoreLeInResponse"       // obsolete, found in old exports; ignored -- don't write it
}
```

## The `.ffspr` passive radiator file

Like `.ffsdrv`: one flat JSON object, the name is the file name. Example:
[examples/format-example.ffspr](examples/format-example.ffspr).

```jsonc
{
  "sd"  : 220.0,   // effective area, cm^2            (required)
  "mms" : 90.0,    // moving mass, g                  (required)
  "fs"  : 20.0,    // free-air resonance, Hz          (required)
  "qms" : 8.0,     // mechanical Q                    (required)
  "addedMassG" : 0,          // extra mass bolted on to tune it down, g (default 0)
  "xmaxMm" : 15,             // linear excursion, one-way peak, mm (default 0 = not given)
  "cutoutDiameterM" : 0.186, // baffle cutout diameter, m (build plan only)
  "softBasket" : false       // true = stamped/plastic basket (wall modes only)
}
```

The values in all examples are invented; they are not the datasheet of any real driver.
