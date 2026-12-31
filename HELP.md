# FFS Help

The same text as the program's own Help page (top bar). Key: ⌘ on a Mac is Ctrl elsewhere, ⌥ is Alt. Tool shortcuts: hover a tool button.

<a id="h-start"></a>

## Getting started

FFS draws a loudspeaker enclosure as a **scale cross-section** and computes SPL, impedance and cone
excursion from the drawing while you draw. There is no list of chambers and ducts to type: the air
between the walls is the model. The third dimension, the one you do not draw, is the **Depth**.

1.  Draw the walls with the **Wall** tool, roughly.
2.  Put a **driver** on a wall, add a **port**, and the curves appear.
3.  The two measure lines outside the box are its outer height and length (**Dimensions** on): type the
    exact numbers there. The depth across is **Depth** in the document row's Box group.
4.  Drag things around and watch the curves move. Every edit can be undone.

Everything runs in this page, on your computer. Nothing is uploaded; the file works offline.

<a id="h-screen"></a>

## The workspace

- **Top bar**: files, export, undo, [3D Field](#h-field), [Walls](#h-wallmodes),
  [Plan](#h-plan), [snapshots](#h-snapshots), and on the right the readout of the current design:
  air volume, **Qtc** and its corner frequency for a closed box, **fb** for a vented one.
- **Property row** under it: the fields of whatever is selected, or of the tool in hand. With nothing selected it is
  the [document row](#h-document). Groups such as **Box** or **T/S** fold open as a card.
- **Drawing** on the left with the tool strip; warnings (red) and hints (grey) appear at its foot.
- **Graphs** on the right: SPL, impedance, excursion, and Max output (folded).
- Bottom left of the drawing: the [wiring and filter](#h-filters) buttons; bottom right the
  **Panes** button (B): the drawing alone, the graphs alone, both.

Every button and field explains itself when you hover it. Every card can be dragged by its grip or a free spot.
What is wider than its place -- the property row in a narrow window, the driver library's table -- scrolls
sideways: swipe on a trackpad; with a mouse, the wheel over the property row, Shift + wheel over the library.
Scroll or pinch to zoom the drawing, drag empty paper or hold <kbd>Space</kbd> and drag to pan.

Top right of the drawing: **Fit** brings the whole drawing into view; under it the
[Air map](#h-flow) and the [3D view](#h-3d). Beside them **Guides** (see [Walls](#h-walls)) and **Dimensions**
(<kbd>M</kbd>), which shows or hides the outer sizes, the measures at a selected or dragged wall end or element and your
dimension lines, in the drawing and in the 3D view alike. Switch it off for sketching an idea or a clear room view.

The **outer sizes** are the drawing's outer height and length as two measure lines, whatever its shape (a
slanted or triangular box is measured as the rectangle around its boards). Click a number and type: the
drawing stretches, the bottom and the baffle (the side the yellow arrow points from) stay. It needs a driver.

# Drawing

<a id="h-walls"></a>

## Walls

**Wall**: click, click, click — each click ends one board and starts the next.
<kbd>Esc</kbd> or a double click ends the run. Outer walls and inner dividers are the same thing;
FFS works out inside from outside by itself. New walls get the **Board** thickness of the document.

### Snapping

- Ends catch on other ends and on walls. Ends that meet on one point are a **joint**: they move
  together. A round end is joined, a square one is not.
- **Guides** adds parallel and square to the nearest walls, and lining up with the nearest corners.
  A dashed line shows what caught.
- Hold <kbd class="alt">Alt</kbd> while drawing or dragging for no snapping at all.
- Which snaps are on and how close is close enough is set in the [settings](#h-settings).

### Moving and editing

- **Select**: drag a wall or an end. A wall ending on another wall's face (a T-joint) keeps its
  direction when that wall moves: a divider stays and gets longer or shorter.
  Drivers, ports and radiators stay where they are when their wall gets longer or shorter; a board reaching the
  cutout pushes them along.
- <kbd>Shift</kbd> or <kbd class="mod">⌘</kbd>+click adds walls or ends to the selection; drag one
  to move them all.
- A selected wall shows its **Length** (the longer face) and **Angle**. Arrows on the wall show which end a
  typed value moves; **Reverse** swaps it. The **Pivot** button beside them shows its state and flips on a
  click: Pivot turns the walls joined at that end about their far ends, Move Whole moves them along square.
- Click a **measure** at a selected wall end or element (Dimensions on) to type it.
- **Arrow keys nudge** the selection: corners, walls, drivers/ports/radiators along their wall, a rib's end, a
  layer brace's picked corners, the picked part of a corner slot (blue: a free end = its length, the line = its width, the face = the whole free piece) — 2 mm a press, <kbd>Shift</kbd> 10 mm (see [Settings](#h-settings)). Nudging never
  snaps, joined walls follow as in a drag, a T-end stays on its wall, and a run of presses is one undo step. Handy
  for fine-tuning a fold while you watch the curves.
- **Click through**: where things lie on top of each other (a port over a driver, a mat under a driver, the
  reference arrow on an element), a second plain click on the selected one selects the one beneath, and round again.
- **Cut** on a wall splits it — drag in the same stroke to open a gap. On a corner it releases the
  end of the wall nearest the pointer. Dropped back on the corner, an end joins again.
- **Off** (<kbd>H</kbd>): a selected wall (or several), brace, corner slot, port, passive radiator or stuffing can be
  switched off with the **Off** button in its row. It stays in the drawing, pale, keeps its joints and moves along like
  any other part, but the curves, the 3D Field and every export leave it out: a quick A/B check of a modification.
  A port or radiator on an off wall is off with it. With walls selected, <kbd>Shift</kbd>/<kbd class="mod">⌘</kbd>+click
  a stuffing adds it to the group, so a stub and its filling go off and on together. Click a pale wall to pick everything switched off with it, then
  **Off** again to switch it back on. A wall carrying a driver stays on (switch a driver off in the Wiring strip).
  Saved with the document.
- **Glue**: a board pushed flat against another board's face is glued to it (an orange line along the joint)
  and moves with it from then on. **Cut** on the orange line unglues them; they stay where they are and glue
  again only after you pull them apart and push them back together.

### Turning the whole drawing

<kbd class="mod">⌘</kbd> <kbd>A</kbd> selects every wall. The row then offers **↺ 90°** / **↻ 90°** to turn
the whole drawing a quarter, and **⇆ Mirror** / **⇅ Mirror** to mirror it — drivers, stuffing, braces and
dimension lines go along. **Thickness** below them sets every wall's thickness at once (grey while the walls differ).

<a id="h-dims"></a>

## Dimension lines

- **Dimension line** tool: click two points, then where the line sits. A
  point catches a wall face, a corner, a wall end or a driver/port centre (square = corner or end,
  circle = along a face); <kbd class="alt">Alt</kbd> places it freely. The line hangs on what it caught
  and follows when the walls move. Saved with the document.
- Click its **number** to type a length: the geometry follows. The small cross of four dots in
  front of the field says which end moves (the filled dot's side); a click on another dot picks that
  end. Where that end is a corner, the icon beside the field is **Pivot** / **Move Whole** for
  the neighbouring wall.
- Selected, the row shows four symbols for what it measures: free (point to point), horizontal or
  vertical (one axis only, for a channel width) or the angle between the two walls (read only). Drag the line to
  move it nearer or farther; **Delete** removes it.

<a id="h-mirror"></a>

## Mirror axis

For cabinets symmetric in the drawing — a W, a double horn, twin drivers: **Mirror** in the document
row's **Box** group, **Hor** or **Ver**. A dash-dot line shows the axis, and from then on
every edit is carried to the other half **live**: draw, drag, type, delete — the twin follows. The file
always holds the whole cabinet.

- **Empty drawing**: the axis goes through the middle of the screen. Draw one half.
- **Already drawn**: a second choice says which half to **keep** (e.g. *Keep left*).
  The axis goes through the middle of the outer contour and the other half is replaced by the mirror
  image. A question first says how far parts move and how many vanish because they existed on one side
  only; a few centimetres means the drawing was not nearly symmetric — cancel.
- **Walls**: ends catch on the axis. A wall ending square on it merges with its twin into **one
  board** — draw half a baffle and get the whole one. **Guides** line up only with walls on your own side (the
  other side is the mirror copy).
- **Drivers, ports, radiators**: while one still touches the axis it sits **on** it and slides only
  along it. Drag it clear of its own image and it becomes **two**; back, and they merge again. Edits in
  the row go to both. Twin drivers each play at the drive voltage (parallel); for series, join them in the
  [Wiring](#h-filters) strip.
- Stuffing, braces, corner slots and edges are mirrored too; a wall's own Depth goes to its twin.
- The axis cannot be moved: **Off** and on again symmetrizes about the new middle. Off leaves a plain
  drawing. Opening a file, undo and redo are never mirrored.
- The [3D Field](#h-field) then solves only a quarter of the cabinet — same curves, about
  three times faster.

<a id="h-elements"></a>

## Drivers, ports, passive radiators

Two ways to place each of them:

- Click a **wall**: the element sits in that board, seen edge-on. A pale preview shows where and which way round
  before you click; **Flip side** turns it round afterwards.
- Click into **enclosed air**: it sits in the undrawn front or back side wall, seen face-on as a circle.
  **Front** / **Back** picks the side wall. It catches the outline's middle sideways (the height stays free;
  <kbd class="alt">Alt</kbd> places freely). Where things lie on top of each other, each further click selects the
  next one underneath: driver, then its wall, then back.

Drag an element along its wall to move it; it stays fully on the board. In the [3D view](#h-3d) the
same tools place it on any face you click.

### Driver

- **Load** / **Save** read and write the driver as an `.ffsdrv` file; dropping one
  on the page with a driver selected loads it too. **Load** also reads a Hornresp driver record
  (`.txt`, Advanced voice-coil values included) and a WinISD `.wdr`.
- **DB** opens the built-in driver library (datasheet values); **Use** on a row replaces the
  driver's parameters, its placement stays. The library covers only the drawing and stays open, so you can try driver after driver in the same box and watch the graphs; **Back** or Esc closes it. The library is part of the page and can't be added to. Many drivers bring their outline along. The library's data (Thiele-Small parameters, mounting
  dimensions, cutouts, outlines) is collected with care but may contain errors and comes without guarantee: before you
  build, check the driver against the maker's current datasheet. Outlines are always round -- a square or octagonal
  basket shows only its inscribed circle.
- **Polarity** swaps the voice-coil terminals — for isobaric pairs, instead of turning the driver
  round.
- **Depth offset** moves the driver off centre along the undrawn Depth axis — sideways across its
  baffle, not deeper into the box. A centred driver has all baffle edges at equal distances, which piles their
  diffraction into a ripple; off centre it smooths.
- **T/S** holds the Thiele-Small set and the voice coil (Re + Le, or Thorborg's Le, Leb, Rss, Ke from a fit).
  Vas, Qts and Qes are read out, not typed. **Leak Ql** there is the driver's own leak, e.g. through a phase plug
  (100 = none).
- **Limits**: Xmax and Power for the [Max output](#h-graphs) graph, and **Coil ΔT**, a what-if for a
  hot voice coil (not saved): the curves and the Re and Qts beside the field show how far the tuning shifts.
  Around 150 K is a rough guide for a woofer driven hard for long; drivers differ, and short peaks heat the coil
  far less. Try a few values: a good tuning changes gently.
- **Chassis** holds the datasheet dimensions (cutout, mounting depth, cone, magnet, flange), the
  **Weight** and the **Basket** (Cast \| Soft, for the wall modes). They feed the build sheet, the 3D view, the 3D field, the wall modes and the exports, not the 1D
  simulation. **Defaults** clears them back to sizes derived from Sd.
- **Outline** (in Chassis): load the driver's real outline as a DXF -- trace the side view from the datasheet in a CAD
  program (lines, arcs or splines, flange up, in mm). It is then drawn in place of the symbol, in the 3D view as a solid
  of revolution and in the STEP export in place of the magnet: does the real basket fit? Only for the eye, nothing is
  simulated with it. Saved with the driver file. Lit while loaded; click it again to remove the outline.
- **Rear mounted** (in Chassis): the driver is mounted from behind its panel, as in many tapped horns.
- **A slot in front of a driver** is drawn: the driver rear mounted, two boards laid flat on the front of its
  board, the gap between their free ends is the slot. Drag such an end and it slides along its board and
  catches where the slot is symmetric about the driver. Selecting the driver or a slot end shows the slot's
  width and its offset from the driver's axis; type 0 into the offset to centre it. Sliding the driver takes
  the slot along; hold ⌥ (Alt) to move the driver alone.
- **Closed back** (in Chassis) is for a driver with its own sealed back, like a dome tweeter: it
  needs no enclosure and radiates from its front only. A plain piston — a rough look at the whole
  system, not the tweeter's real behaviour. The 3D field leaves it out. While it is on, the folded
  Chassis button stays marked.
- The thin **Sd bar** along the cone's front (switched on in the settings) is the channel width whose area at
  the box Depth equals the cone's (Sd ÷ Depth). A channel as wide as the bar has the cone's area; half as wide,
  half the area.

### Port

- Round or slot, with its length. A slot on a wall runs along the depth; its **Depth** field says how
  far (at most the full depth). The tube's inner end can be dragged to change the length.
- A round port can be **Flared**: diameter and length are then the throat and overall length of the
  printed part, and **Export STL** writes it. **Flares only** prints just the two flares for a
  stock tube in between, and tells you where to cut the tube.
- **Clone**, then click where the copy goes (any wall, the side wall, or a face in the 3D view): it stays the same tube.
  Change length, diameter or flare on any copy and all follow (four ports in the corners: one clone with the mirror
  axis on). Each copy keeps its own place; delete a copy to drop it. The card title says which copy it is, e.g. "Port (2/4)".
- A port on an inner divider couples the two chambers either side: bandpasses, double-chamber designs.

### Passive radiator

Datasheet values plus **Added mass**: bolted-on mass lowers the tuning; the row shows the
resulting fs. **Load** / **Save** read and write its values (added mass included) as an
`.ffspr` file; **DB** opens the passive radiator library. Its values sit in groups that fold out (Parameters,
Chassis, Limits).

**Clone** works for drivers and passive radiators as for ports: the parameters follow on every copy (a double
sub steps through the library with both drivers at once); place, polarity and wiring stay each one's own.

### Listening reference

The **yellow arrow** is where the listening distance is counted from and which way the mic looks. It sits on the
driver placed first; drag it onto another driver, a port, a passive radiator, a mouth or the outside face of a wall (it
lands on the middle of the face), or into a cutout in a side wall: the mic then looks at the side wall, and a ring stands in
for the arrow (cut through both side walls, dropping it there again takes the other one). Over a driver, click the driver once more to get the arrow. A dot at its foot means
placed by hand; **Automatic** or Delete puts it back.

<a id="h-mouth"></a>

## Where the enclosure ends

Any gap in the outline radiates — a port does not need to be a port element, and a horn mouth is
just the place where the walls stop. FFS closes the outline the way you would read it, from one board
end to the next, and shows where it did with a **thin green line**. Check those first when a curve
looks wrong.

Where the green line is not what you mean — a chamfered corner, a board that overhangs — draw the edge yourself: the
[Trim tool](#h-trim)'s form **Edge**.

<a id="h-trim"></a>

## Trim tool

The Trim tool shapes what the walls leave: corners, the enclosure's edge, openings in a board. It has three forms,
**Corner**, **Edge** and **Cutout**; press the tool again, or pick one in the property row.

### Corner

Two clicks draw a line beside a board, parallel to it.
Think of the line as lying on the side wall: it is the edge of a triangular channel in the corner between that board
and the side walls, closed off by a 45° board: a **corner slot**. Its distance to the board is the channel's width.

The ends run on by
themselves to boards near them and are closed there; drawn past the middle of a board, an end goes through it
and makes a corner port (or a slot into the next chamber). An end left in the air opens into the box; tick **Cap A** / **Cap B** in the card to close it
there (a stub). Drag a cap to move that end; the corner stays on it. Ends catch on board faces, inner or outer.

Drag the line itself sideways to change the width: with the card's
**chain** closed the depth follows and the slant stays, with the chain open the depth stays (a wide, flat wall in a horn mouth). Drag the
face of one with both ends free (a stub) to slide it whole along its board. A selected line shows
its width and length as measures you can type (Measures on).

While drawing, a square marks an end caught on a board, and the
pointer says what each end does. The line sticks to its boards: move them and it comes along. The board beside it is chosen when you draw (the nearest one)
and stays, also in a narrow channel with another wall close by; for the other wall, delete the line and draw it nearer to that one.

With [Mirror](#h-mirror) on, a line drawn close to the mirror axis (closer than to any board) runs up to its own mirror twin instead of a board: the two
slanted boards meet on the axis. This narrows a channel toward a slot in the middle that is shorter than the cabinet is deep.
Draw it near the axis, then pull it out to its place; Width and Depth in the card set the slope.

Closed at both ends it is a **corner wall** with dead space behind it (a horn mouth, a tapered corner). The 3D view
shows the channel's inside and, at a corner port, the opening in the board.

### Edge

Two clicks set where the enclosure ends, if the [green line](#h-mouth) FFS found is not the one you mean. Your edge wins,
and it sticks to the walls it was drawn onto.

### Cutout

An opening cut through a side wall or out of a board's face, drawn corner by corner or imported as DXF: see
[Cutouts](#h-cutouts).

<a id="h-cutouts"></a>

## Cutouts

A cutout is a polygon cut out of a board's face, a layer brace or through a side wall: a window in a divider, slots in a flare, a vent
in a side wall, a notch at a board's edge. Draw it with the [Trim tool](#h-trim), form **Cutout**. A cutout between two chambers joins them; a cutout to the outside is a mouth.

### In a side wall

In the drawing, click the corners; a click on the first closes the cutout, a half begun on the mirror axis closes back on
it (the axis adds the other half). Corners catch on the boards as walls do. **Back**, **Both** or **Front** in the
tool's card says which side walls it goes through, as for a side-wall mat. In the drawing it shows as a thin dashed
outline.

A cutout drawn up to a wall stays on it: move the wall and the corners lying on it follow, the others stand. To keep a
cutout where it is, draw it clear of the wall. An imported cutout never follows.

### On a board's face

Open the 3D view (Trim › Cutout stays on). Over a face you can pick, the pointer is a hand: click a board's face (or a
side wall) and it becomes the **work plane** — you look at it square on, whatever stands in front is cut away, the face
is tinted and its outline dashed, and the card's **Board face** / **Side wall** button is lit. Now the pointer is a
crosshair: click the corners, a click on the first closes. Corners catch on the side walls' faces, the board's ends,
existing corners and the cutouts of a neighbouring board where it meets this face, so a cutout around a corner lines up.
**Mirror depth** and **Mirror length** (lit = on) show the board's middle as a dash-dot line: draw one half, starting on
the line; a click back on the line closes it and the other half is added.
**Esc** drops the corners drawn so far, the next Esc (or a click on the lit button, or beside the face) leaves the work
plane.

### In a layer brace

The same way: in the 3D view click the brace's face, then draw or import. Where a cutout runs over the rim it becomes a
notch; every board of a brace with Count 2 to 4 gets it. The cutouts stay beside the brace: move them on, or delete one
and the wood is whole again. **Mirror X** / **Mirror Y** work about the brace's middle. (The [Brace tool](#h-braces)'s
Layer and Hole forms cut in the drawing.) A rib takes no cutout.

To shape a pattern in a CAD tool, export the brace with the Parts page's DXF, draw the openings into it, and save only
the openings: the brace's own outline left in the file would be cut out too.

### Import DXF

**Import DXF** in the tool's card brings in a cutout shaped in a CAD tool: rounded corners, a staggered row of slots.
Make a DXF for just this cutout: every closed outline in it is cut out, on any layer (unit: the file's, else mm). It
lands in the middle of the work plane's face, else on the side walls chosen (Back, Both or Front; Front by default), as ONE cutout,
already picked: drag an edge, Nudge or type XY's All to place it. Its card counts the **Pieces**; **Ungroup** lets each
piece go on its own.

### Editing

Esc or the Select tool picks the cutout drawn last. With the Select tool, in the drawing (side walls) or the 3D view:
click a cutout's edge to pick it, drag the edge to move the whole cutout (the grabbed edge's corners catch, ⌥ frees),
drag a corner, double click the edge for a new corner, Shift/⌘ adds corners to move together. **Delete** removes the
picked corner, else the cutout. The card's **XY** types its corners (a ring marks the one you type) or **All**.
A picked side-wall cutout moves to **Back**, **Both** or **Front** in its card (Both adds its twin on the other side wall);
on a board, switching **Mirror depth** / **Mirror length** on adds its twin, off takes it away. A corner dragged, added
or deleted takes its twin along. The switches stay with the cutout: picked again later, it is still mirrored.
A cutout lying across the mirror line that is not exactly symmetric (an imported one only looks it, a corner without its
twin) asks which half stays, **Keep left** / **Keep right** (or top / bottom) as you see it; the other half becomes its mirror
image, and you are told how far corners move. An imported cutout starts unmirrored: switch a mirror on to edit it symmetric.
The wall's card counts a board's cutouts and **Remove cutouts** takes them all off; the side walls' card does the same
for theirs.

<a id="h-depth"></a>

## Depth and slanted side walls

**Depth** in the document row's Box group is the inner depth: the air between the two undrawn side walls,
without the boards. It turns drawn area into volume. The baffle the baffle step sees is
Depth + 2 × Board wide. A depth of 0 makes the drawing the outline of an **open baffle** for a driver placed in
the face.

**Slanted side walls**: give a **wall** its own **Depth** in its row and the two undrawn side
walls become planes that tilt about the drawing's opposite edge. A second wall with its own Depth adds its own tilt —
a metronome is its top and bottom board. Two walls are the most; with two set, the document Depth is grey and shows the
deepest point. A wall without its own Depth shows the plane's value there, grey; empty the field to make it follow again.
With a slant on, every wall row shows **Ends**: the depth at the board's two ends — two values mean the board is cut
as a trapezoid.

**View** in the Box group says what the drawing is a section of. **Side** (the default) is an upright section: the
drawing's bottom stands on the floor and Depth runs sideways. **Top** is a plan view from above, for a cabinet that is
easier to draw that way (Ripol, W-frame, H-dipole): Depth is then the height, and the floor, the walls, the mic height,
the stack and the off-axis angles follow. A positive depth offset is up. The front is always where the listening
reference points.

In the [3D view](#h-3d), drag a side wall's rim along a board to pull that board's depth; dragging the
side wall's face moves the whole depth, slant kept.

<a id="h-stuffing"></a>

## Stuffing

The Stuffing tool has three forms; press the tool again, or pick one in the property row:

- **Fill**: click into the air and set **Density** and **Reach**; a dashed outline shows where the
  stuffed air ends. **Lining** keeps the material within that thickness of the walls — foam glued to the
  boards rather than a fill.
- **Mat**: a mat of the material — Bondum, felt, foam, a mineral-wool mat — set by **Length** and
  **Thickness**. See below.
- **Side**: a mat lying on the undrawn side walls. Click its corners, click the first again to close; set its
  **Thickness** and whether it lies on both side walls or one.

Each takes **Fibre**, set by its density, or open-cell **Foam**, and a class that points it the right way:

- Fibre: **Wadding** for polyester fill (Sonofil and the like), **Dense** for dense polyester mats (Bondum and the
  like), **Mineral** for glass or rock wool.
- Foam: **PU** for egg crate and acoustic foam, **Melamine** for Basotect.

Pick the class closest to your material. The values in the tool's row are for what you place next; a
selected piece shows its own. Densities land in the right range (10 kg/m³ is a light fill), but judge the
**trend** as you add or remove material, not the absolute amount.

### Mats

A mat behaves like a real one: grab it anywhere and pull or push. What lies on a wall sticks there and lets go only
under a firm pull; push it against what lies and the free part bulges — that is how you stuff it into a corner. Let go,
the free part springs back toward straight as far as its contacts allow; pulled right out, it is straight again. Drag an
**end** to change the length: what lies stays, the free stretch to the pointer runs taut and lies on a wall it meets,
round the corner; back along the mat shortens it. Near a wall (8 mm) the mat is drawn onto it. A thicker or thinner mat
keeps everything that lies on a wall on it. It never passes into a wall, into itself or into another mat.

<a id="h-braces"></a>

## Braces

The Brace tool has three forms; press the tool again, or pick one in the property row.

### Layer

A flat board **inside** the box, parallel to the drawing. Click its corners (they snap to the walls' inner faces
and built corners, as you would build it; Guides line a corner up with the ring's own corners, so a rectangle closes
square) and close it on the first corner or with a double click. The tool stays on, so you can go on drawing over it:
a shape lying **mostly on** a brace is **cut out** of it (a hole, a notch), one lying mostly over air or a hole is
**added** — a slim strut across a large hole stiffens it again. A new board stands in the middle of the depth: run into
a brace that has no board there (**Count** 2, or an **Offset**), it stays a brace of its own.

- To refine a drawn brace, select it: drag a corner, **double click** an edge for a new corner, click a corner and
  press Delete (or **Remove corner**). <kbd>Shift</kbd>- or <kbd class="mod">⌘</kbd>-click picks several corners;
  dragging one moves them all — a notch or a hole shifts whole. A clicked corner shows its distances to the walls;
  click a number to type it.
- **Thickness** and **Count**: 1 to 4 boards staggered in the depth (1 in the middle, 2 at the thirds, …).
  **Offset** moves a single brace off the middle; in the 3D view it can be dragged there. With Count 2 it sets how far
  both boards stand from the middle, one each way (0 = at the thirds).
- A corner sitting in a wall follows that wall when it moves.

### Rib

A board standing **square on the side wall**: two clicks draw its line like a wall, its ends snapping to the wall
faces. It sits on both side walls by default (mirrored); **Back** or **Front** for one, **Middle** is a bar in
the middle of the depth. **Reach** sets how far it stands into the depth (draggable in the 3D view),
**Thickness** its width in the drawing. Drag an end of the selected rib to move it; ribs follow a wall you move.

- **Full** makes a rib stand through the whole depth, a wall part. Drawn on a rib's line (a short stub from the
  wall face) it becomes part of that rib: a stub at each end makes a ring brace cut from one board, one in the middle a
  cross strut. Drag a part's dot along the line to size it; click it and press Delete to take it out.
- **Ring** and **Cross ring** build that frame in one step; Reach then sizes all of it.
- Where ribs (and flat braces) together fill the whole depth they close the channel, like a wall.
- **Bevels**: in the 3D view click a rib's corner. An outer corner gets a **bevel** (cut off), an inner corner
  where an arm meets a full part a **gusset** (filled triangle). **Size** is the leg along the line, **Angle**
  its slope (45° = both legs alike); Size 0 removes it. Mirrored in the depth like the reach.

### Hole

Drills **round holes** as with a hole saw: each click cuts a circle of the row's **Diameter** out of the layer
brace under the pointer (at its rim a notch; in the air nothing). To take a hole out, select the brace, click inside the
hole (outlined) and press Delete, or use **Remove hole**; drag it to move it.

A brace takes its air off the volume; the 3D view and the field cut it out, and in the [wall
modes](#h-wallmodes) it is a plate glued to the walls it touches. Its stiffening is not part of the acoustic model.

<a id="h-3d"></a>

## 3D view

The **3D view** button (<kbd>K</kbd>, under Fit) shows the box as a body: boards, side walls, drivers with
their cone and magnet, ports with their tubes, braces.

- **Turn**: drag empty space or the **view cube** (top right). Click a cube face for that view, an edge or a
  corner for one between; keys <kbd>1</kbd> side, <kbd>2</kbd> front, <kbd>3</kbd> top, <kbd>4</kbd> iso.
  <kbd>Space</kbd> + drag pans, wheel or pinch zooms.
- **Section** (the slider) cuts away everything nearer to you than a plane parallel to the screen. **Front**,
  **Side** and **Top** under it (<kbd>7</kbd> <kbd>8</kbd> <kbd>9</kbd>) hold the plane square to that axis while you turn
  the view; Side cuts along the drawing plane at a depth. Pick it again to end the section.
  **X-ray** (<kbd>5</kbd>) makes every part see-through. **Stuffing** (<kbd>6</kbd>) shows the stuffed air as the
  last calculation spread it.
- **Edit**: drag a board as in the drawing (near its end: the corner); <kbd>Shift</kbd>/<kbd>⌘</kbd>+click adds
  boards to a group that moves together, as in the drawing. Drag a side wall's face for the depth, its
  rim along a board for that board's depth. Slide a driver, port or radiator on its face; pull a port's inner tube end
  for its length; drag a layer brace in the depth or a rib's reach. The Driver, Port and Passive Radiator tools place
  on any face you click.
- With **Dimensions** on, the outer sizes and the selected element's measures stand in the view; click one to
  type it.
- With boundaries or a room on, their walls show see-through; the four-arrow grip above the box moves the cabinet
  against them, and in a room the mic is a handle of its own.

# Simulation

<a id="h-document"></a>

## The document row

With nothing selected, the property row holds the document itself.

- **BS — Baffle step**: every radiator gets its baffle's step. Off, the curve shows the enclosure
  alone, easier to read while you work out the tuning; turn it on before you judge the final response.
  **An open baffle needs it on** — without it front and rear simply cancel.
- **Drive** in volts, with the watts it means at the nominal impedance (of the bass unit, when several are
  wired).
- **Mic**: the listening distance in metres, counted from the yellow arrow (the
  [listening reference](#h-elements)) along its direction. The **mic symbol** in the drawing can be
  dragged too: freely, or caught onto the arrow's axis (<kbd class="alt">Alt</kbd> frees it). Dropped into the
  cabinet's air, it hears the pressure there.
- **× H**: the mic's height over the floor (with a floor in Boundaries), else over the
  cabinet's bottom. Untyped it only shows where the on-axis mic stands — on a sloped baffle that can be
  higher than you think. Type a height and the mic stays there, Mic becomes the horizontal distance
  and the arrow points at the mic. Empty the field to go back to the axis.
- **c**: the speed of sound, with the air temperature it means. Set it to the air a measurement
  was taken in before comparing: every air resonance moves with it.
- **Box** (folded): **Depth** (see [Depth](#h-depth)), **Board** thickness for new walls,
  **Mirror** (see [Mirror axis](#h-mirror)) and the box's **Leak Ql** (100 = practically airtight,
  ~7 an ordinary box).
- **Boundaries** (folded): see [Boundaries and room](#h-room). **Stack** beside it: several of this cabinet, see
  [Stack](#h-stack).
- On the right: the **off-axis family** (**0° \| 60° \| 90° \| 180°**, see [Graphs](#h-graphs); its last entry
  **Polar** opens the [polar diagram](#h-polar)); while either is on, **Ref \| Centre** beside it says what the mic turns
  about: the listening reference (a turntable under the baffle; the rear comes closer) or the cabinet's centre (front
  and rear equally far — fair for dipoles and Ripols). Saved with the document. Then **smoothing** of the simulated SPL (Off to 1/3 octave; imported curves usually come smoothed
  already, so pick theirs) and the **frequency range**, swept and shown. Narrowing it spends the resolution where
  you look — 20–120 Hz while tuning a port.

Without Baffle Step and boundaries the level is free-field (4π): a box then reads about 6 dB
below a datasheet's half-space sensitivity. Baffle Step brings the midrange up to it.

<a id="h-room"></a>

## Boundaries and room

**Boundaries** in the document row: floor, back wall and side wall, each on or off with its distance from the
cabinet's outer face. Each adds a real reflection, corners included — a corner placement without room modes. Floor and
back wall appear as dashed lines in the drawing; the side wall runs along the undrawn axis and has no line. **Drag the
four-arrow grip** above the cabinet to move it against them while the curve follows. The button is **green** while
any of them is on, so a folded boundary is never forgotten.

**Room** after them turns the three into a closed rectangular room: the distances then place the cabinet in it,
**Room depth**, **Height**, **Width** close it off, **α** is the walls' absorption (one value for every
frequency; ~0.08 bare, 0.12–0.2 furnished).

- The mic is measured from the back wall (**Mic from back wall**), **× S** after its height is its distance
  from the side wall.
- The room is drawn dashed, with a **top view** under it (zoom out): the cabinet at its side-wall distance and
  the mic, joined by the listening line. Drag the cabinet there (side and back wall) or by its grip (back wall and
  floor): it moves in the room, the mic stays. The mic drags in both views, caught onto the axis
  (<kbd class="alt">Alt</kbd> frees it). An opening outside the room is warned about.
- **Stereo** adds a mirrored twin of the cabinet at the opposite side wall, playing the same signal.
- The SPL is smoothed by default (**Room** in the smoothing choice): 1/12 octave below the room's Schroeder
  frequency, widening to 1/3 through the handover, none above. Compare measurements at the same smoothing.
- 3D field curves and the off-axis family are hidden while the room is on.

<a id="h-stack"></a>

## Stack

**Stack** in the document row opens a grid: the cabinet seen from the front, the drawn box in the middle. Click a cell
to add an identical box there (rows up, columns along the depth), click again to remove it; **One box** clears the
stack. **Mirrored** turns every other box into a mirror image, so touching neighbours are always twins: outlets at a
corner meet in the middle of four boxes. Which corner they meet at depends on the cells you click. A cutout
between two boxes counts as closed in the curves; the 3D field computes it open. The boxes touch and are solved as one system. Every box gets the same voltage and filter, as if each had
its own amplifier; the watts in the document row are per box. The SPL is the whole stack's, the mic aims at its centre; impedance and excursion are the drawn box's. The
copies show pale in the drawing and the 3D view. The button is **green** while a stack is on. Not computed in room
mode. The 3D field computes any stack. Where the stack is symmetric it meshes one half or quarter; every further box in the
mesh takes more memory and time, the Interior (FEM) run alone always meshes one. Two arrangements it refuses, says so and
computes one box: boxes touching along an edge only, and touching faces of different size (a slanted front stacked without **Mirrored**).
The mesh view shows the boxes the run hears. Wall modes are one box's.

<a id="h-graphs"></a>

## Graphs

- **SPL**: the thick **Total** is what the mic hears; every radiating opening — cone, port,
  mouth, radiator — has its own thin curve, so you can see what cancels what. A mouth that
  runs over the edges of the box is one curve. With the **off-axis family**
  (the **0°** picker on the right of the document row) the thin curves give way to Total from further angles: the mic
  turns sideways round the cabinet, horizontally about the listening reference, at the listening distance.
  **60°** = 15°, 30°, 60°; **90°** adds 90°; **180°** = every 30° round to the back. The other side is
  dashed and appears only where the cabinet is not symmetric. Behind the cabinet (past 90°) the curves are a
  trend only above ~300 Hz: there the 1D shadows a few dB too deep (checked against the 3D field). A 3D field
  run reads the same angles, each in its angle's colour.
- **Impedance** of the whole system, and per driver when there are several.
- **Excursion** of every driver and passive radiator (one-way peak).
- **Max output** (folded at start): how loud the box gets before a limit is reached — one thin
  curve per limit, the bold **Max** is the lowest of them, and the readout adds the amplifier that
  takes you there. Enter **Xmax** and **Power** in a driver's **Limits** group (Xmax on a passive
  radiator). It is the level where FFS stops describing the box you drew, not a loudness
  promise: compression and coil heating are not modelled. Two more inputs sit bottom right in the graph itself (not saved):
  - **Crest**: how far the signal's peaks stand above its average (RMS) level. A sine is 1.41, dense music 2 to 3.
    The curves show the **average** level; the peaks come on top (3 dB at 1.41, 6 dB at 2). So a higher crest
    factor **lowers** the Xmax and port curves, because the peaks reach those limits sooner. The Power curve stays, the coil
    heats with the average, but the amplifier in the readout gets bigger there: it needs headroom for the peaks.
    To compare with a sine measurement, set 1.41.
  - **Port** and **flared**: the peak air velocity a port may reach before it gets noisy and compresses. **Port** is for sharp-edged
    ports and drawn mouths, **flared** for ports with both ends flared; FFS picks the right one from the drawing.
- **Click a graph's title** to fold or unfold it; the open graphs share the room.
- **Click** into a graph for a cursor that reads every curve at the pointer's frequency; a second click pins a
  reference (readings become differences to it), a third clears.
- **Click a legend entry** to hide or show that curve. The simulation's curves stand on the title row, overlays
  on rows of their own; a long legend scrolls.
- **Axis card**: the small button top left of each graph. **Top** pins the graph's top (empty = automatic, the grey
  number); on the dB graphs **Span** sets how many dB it shows (default 50). Saved with the document, so a design view
  comes back as you left it.

<a id="h-polar"></a>

## Polar diagram

**Polar**, the last entry of the off-axis choice in the document row, puts a polar diagram in place of the graphs: the
Total all round in 5° steps, the mic turned as in the off-axis family (about the reference or the centre, **Ref \| Centre**), seen from above
with 0° up and the cabinet in the middle.

- The frequency buttons follow the graph's range (thirds, or octaves over a wide range); each line wears its button's
  colour. One frequency of your own goes in the **Hz** field.
- **0 dB on axis** shows each line relative to its own 0° level (the shape), **SPL** the absolute level. Clicking
  the lit one again fits the scale afresh.
- A small yellow arrow from the centre toward 0° stands for the listening reference: up is the way it points.
- **Start 3D** runs the [3D field](#h-field) (FEM + BEM) at the chosen frequencies, up to the top typed beside it,
  and draws its lines thick over the 1D ones; **1D** shows or hides those. A good way to tune a cardioid sub in 1D
  and check it in 3D afterwards.
- Not saved, not in room mode.

<a id="h-snapshots"></a>

## Snapshots and overlays

- **Snapshots** (the number with + after Plan): + keeps the design as it stands, saved with the document. Tick
  one and its curves (Total SPL, impedance, excursion) are computed again and drawn beside the current ones; several
  at once make a family. **Restore** carries on from that state (Undo takes it back); the design as it stood joins the list first as "before restore", unless a snapshot already holds it. × deletes one.
- **Measurements**: drop `.frd`, `.zma`, `.ffscurve`, REW or Boundary Lab
  `.txt` files onto the page and they are drawn dashed in their graph.
- **Notes** (the sheet after the snapshots' +): free text saved with the document — author, source, licence, ideas for later. An optional title shows on the button, so whoever opens the file sees there is something to read. Lines on the sheet = the document has notes. Web addresses in the text are links: a click opens them.
- The **curves** button under a graph's title lists its overlays (measurements, 3D runs, snapshots): click a name
  to hide or show it, set a level offset (SPL), × removes it. Overlays are saved with the document.

<a id="h-filters"></a>

## Filters and wiring

Three buttons at the bottom left of the drawing open a strip under it. A button is **green** while something of its
kind is set.

- **Wiring**: which drivers share an amp output. One row per amp output; **+ in series…** or
  **+ parallel…** joins another row, **Split** undoes the last step. A wired unit is one row in the filter
  strips. The checkbox in front of a row unplugs that amp output: its coils carry no current and its cones move with
  the air like a passive radiator — tune one chamber at a time. Not saved.
- **Active filters**: a filter ahead of each amp output. Chain any number of stages: a bare
  1st/2nd-order section with its own Q, a whole Butterworth or Linkwitz-Riley alignment, a **Gain** in dB to
  match levels, a **Delay** in ms (with the driver's Polarity: a cardioid sub), a **PEQ** bell (F, Q, dB) or an
  **LT** (Linkwitz transform: the box's own F and Q to the wanted ones; picking it fills in the readout's fc and Qtc once).
  **Show** under Active draws the filter dashed on the SPL graph, 0 dB at the driver's own efficiency. It changes SPL and excursion, never the impedance. **Share** gives every output the same filter —
  several subwoofers on one amp channel.
- **Passive crossover**: an R/L/C ladder between amplifier and voice coil — for a whole unit, for a group in it,
  or at each driver. **Show** draws the voltage left on each coil of the unit, dotted on the SPL graph (0 dB as for the active
  filter), at the driver's real impedance. Pick each slot's shape from the gallery and type the values; a coil is L with its DC resistance.
  The wheel steps a part through the E24 values, Shift through E96; any other value can be typed.
  It is solved together with the enclosure, so it sees the driver's real, uneven impedance — in the stopband and in
  the passband, and so it moves the tuning too.

# Deeper looks

<a id="h-flow"></a>

## Air map

The **Air map** button (<kbd>V</kbd>, under Fit) colours the air in the drawing by how fast it moves:
dark slow, yellow fast, port tubes in the colour of their throat. It shows where the air is squeezed — a narrow
fold, a sharp edge, a leak between two boards — not whether that is too much: no limit is drawn, you judge.

- The values are peak m/s at the drive voltage, each band of the duct as one mean (the 1D model's view).
- The legend names the fastest spot (a band or a port), and how far its air moves to and fro (± mm).
- **at … Hz** above the legend: empty = each spot's highest value over the whole swept range (its frequency
  shown grey); type a frequency, e.g. the tuning, to see the map there. A small vented box often peaks at the
  port's pipe resonance, where the air moves fast but only a little. While the map shows,
  every click into a graph sets it to that frequency (a peak in the impedance, the tuning, a harmonic) —
  step through the peaks one after another. The graph's tracing cursor still follows the pointer; the two-click
  difference reading waits until the map is off.
- On the [3D Field](#h-field) page (block **Air map**: Velocity \| Pressure shows it, the lit one again hides it; the frequency, Plane) the same switch (and the same frequency) solves the air inside in 3D at that
  one frequency (FEM or Both) and shows it as a section: the local velocity, edges included. **Plane** moves the
  section through the depth; double-click it for the cones' plane. The colour scale ends where 99 % of the air
  is slower (the few faster cells sit at sharp edges); the legend gives that value and how far the air moves there.
- **v \| p** beside the frequency: **p** shows the pressure instead, with its sign, at that frequency (empty field:
  where the map peaked). At a resonance of a line or horn the loud ends turn red and blue, the knot between them white.
  A driver sitting at a knot hardly drives that resonance — set the frequency to the one to tame, and look where the
  driver sits. The 3D section follows the same switch (v \| p also beside its frequency): the pressure in 3D, per
  element its mean, grey at zero.
- **e** beside them: the extraction field the map is built on — each colour one station of the 1D model, how FFS
  reads the drawing. No scale and no frequency. The 3D Field page shows no section while e is on: pick Velocity or Pressure there.
- **A** beside them opens the **cross-section**: the channel's area along its way to the mouth, as a curve in a card of its own,
  for horns and lines. It follows every edit. Drag the card where it is out of the way; it stays open beside the 3D view,
  × closes it. Opening it switches the map's colours off, for the plain drawing to work on;
  **v**, **p** or **e** (or <kbd>V</kbd>) brings them back beside the card, the lit one again hides them. Point at the curve: the place shows across the channel in the drawing, with its area
  in cm² and as a multiple of the cone area.
  - The way starts at the channel's closed end, also with several openings; without one behind the driver, at the driver. Two mirrored arms are
    added up to one curve; where a channel splits toward two unlike mouths, each curve goes on with its own arm.
  - A small peak at a fold is the corner itself, wider across than the channel beside it. Read the run as a whole.
  - A plain chamber has no channel, the card says so.

<a id="h-field"></a>

## 3D Field

The live curves come from FFS's quasi-1D model: fast, but it treats the air as a network of ducts.
**3D Field** (top bar) solves the same drawing in 3D — the air inside by finite elements (FEM), the
radiation outside by boundary elements (BEM) — and adds its curves to the graphs, solid in a colour of their own. Use it
where the 1D model gets unsure: wide chambers and their cross modes, horns and tapped horns above a few hundred Hz,
drivers in the side walls.

- The drawing is built over its depth, braces and side-wall mats included. Every driver plays at the drive voltage
  through its filters; stuffing, wall loss, leak and port end loss are those of the 1D model. What cannot be meshed
  is named in orange under Start; a chamber that leaks through the mesh blocks Start.
- Each driver is its real body from its card's **Chassis** group: cone, dust cap, magnet, **Rear mounted**.
- **FEM \| BEM \| Both**: what the run solves. FEM (the default): the air inside only, radiated as the 1D model
  radiates, with its Baffle Step. Both: inside and outside together. BEM: the outside only, the box rigid,
  cones and openings moving as the 1D model says — no air mesh, so it reaches higher; SPL only, and the view
  shows the box from the front. BEM and Both include the floor, back and side wall from Boundaries as real
  reflecting planes. BEM is the run for how the box bends a tweeter's sound: a closed-back driver is a flat
  disc in its board, and a box with only a tweeter in it works too (use **Use graph range** to reach it).
- **From**, **To**, **Points**: the run's range. They follow the graph, To capped at 1 kHz;
  **Use graph range** takes the graph's whole range. The mesh is as fine as To asks — twice the
  frequency is about four times the nodes and far more time — and lower frequencies run on coarser meshes
  of their own.
- **Time**: the estimate stands under Start — a small box takes a minute, a big horn 10 to 30.
  The run uses several workers side by side and goes on behind **Back**; the drawing stays usable. There is no
  fixed top: a run that would need more memory than the browser (or the Mac) has is stopped before it starts — then
  lower To.
- **Results** are named **3D …** (with FEM or BEM when that ran alone), turn grey once the drawing
  changes, and the next run of the same mode replaces them. They are saved with the document like any overlay.
- **The mesh** on the right in 3D: drag to turn it, pinch or ⌘/Ctrl + mouse wheel to zoom, scroll (two fingers
  on a trackpad, the mouse wheel) or Shift-/right-drag to move it, **Fit mesh** to start over. Switch the parts on
  and off in the list (the outside skin off shows the walls inside), **Cut**: Front, Side or Top (7-9) opens the box at that plane, the lit one again closes it.
  Check there that everything you drew made it into the mesh.
- **Boundary Lab Export** writes the design for that 3D solver: a zip with the project and its meshes.

<a id="h-wallmodes"></a>

## Wall modes

**Walls** (top bar) computes the cabinet's walls as plates: their lowest natural frequencies and where each one
moves — an estimate of whether a wall wants a brace. It runs on **Start**, never by itself, and has nothing to do
with the acoustic curves.

- **Material**: MDF, MPX (birch plywood) or Chip, or your own **Modulus** and **Density**; typed numbers
  stay with their preset button, a double click brings its defaults. Saved with the document.
  This is the box's material, also set in the **Box** card. A single wall can take another one: its card's **Material** group (Box = the box's,
  or a preset; numbers typed there count for every wall with that preset). The side walls share one: click one in
  the 3D view for their card.
- **Weights**: each driver and radiator is a rigid body clamped in its cutout. Empty takes the driver's Chassis
  weight, else a typical one from Sd (grey); 0 = none. Drivers with the same name share one field.
- **Basket** (Chassis of a driver or radiator): **Cast** (the default) holds the board around the cutout firmly,
  **Soft** (stamped steel, plastic, or a basket that can't be screwed down tight) lets it turn there.
- The boards are drawn, the side walls at the wall thickness, braces glued to what they touch; free, with no air
  and no stand. **Count** sets how many modes (up to 40).
- The list and the strip under the view show the modes; click one to see it. Red moves out, blue in.
  **Animate** swings the walls, **Swing** and **Speed** scale it, **Cut**: Front, Side or Top (7-9) opens the box, the lit one again closes it.
- **Export list** saves the modes as a table (CSV): frequency; symmetric or antisymmetric front to back;
  **breathing** (1 = every wall moves out at once and pumps air, 0 = the walls cancel); the three boards that
  move most, named as top, bottom, left, right as drawn. Save one before a change to compare after it.
- The page names the cabinet's **total weight** (walls, braces, drivers, from the materials and weights set
  there) — a guide figure; the Walls image shows it too.

A depth of 0 is one plate over the outline (a knock test); boards without enclosed air are free boards.

# Files

<a id="h-files"></a>

## Files and exports

- **Open** / **Save**, or drop an `.ffs` anywhere on the page. The file holds the drawing, the
  overlays and the snapshots; view settings stay out. Unsaved changes ask before the page is closed.
  In the browser Save always asks for the name: keep it to replace the file, change it for a new one. The Mac app
  writes back into the open file; **Save As** (<kbd>⇧</kbd><kbd class="mod">⌘</kbd><kbd>S</kbd>) asks for a new one.
- **Export** is a small menu:
  - **Print drawing** (<kbd>⌘P</kbd> / <kbd>Ctrl+P</kbd>; with **Plan** open it prints the sheet) prints the drawing as it stands, with its dimension lines, on a light background and
    nothing selected; the print dialog's **Save as PDF** makes a file of it. For exact outlines use the
    build sheet's DXF or SVG.
  - **Save image** (<kbd>P</kbd>) saves what the window shows — drawing or 3D view, graphs, 3D Field or Walls
    page, as the Panes button arranges them — as a PNG without the buttons, three times as sharp as the screen and
    always in the light theme, named after the view.
  - **FFS Curve** writes every curve the graphs show (graph open, curve not switched off, as drawn) into one
    `.ffscurve` file; drop it on any FFS document and they come back as overlays, so this week's version
    sits on last week's.
  - **FRD** and **ZMA** write the shown SPL or impedance curves, one file each (several: a zip, the Mac
    app asks for a folder) for VituixCAD, REW and the rest, with phase. SPL phase counts from the reference
    arrow at the cabinet, whatever the mic distance, so curves of several cabinets share one time reference. Overlays (measurements, 3D runs,
    snapshots) are written without phase.
  - All curve exports sit on a fixed grid (default from 10 Hz, 48 points per octave, set in
    [Settings](#h-settings)), whatever the graph shows — curves combine directly in ARTA.
  - **STEP**: the cabinet as a solid for CAD, see the [build sheet](#h-plan).
  - **FFS Companion** writes a `.ffscomp` file for the FFS Companion: the [3D Field](#h-field)'s mesh up to its
    **To** and its air, stuffing and wall losses at the 3D Field's frequencies. Meshing takes a moment; FFS stays usable.
- **Plan** opens the [build sheet](#h-plan) with its DXF and SVG.
- **Boundary Lab Export** sits on the [3D Field](#h-field) page, **Export STL** in a flared port's
  row.

<a id="h-plan"></a>

## Build sheet

**Plan** in the top bar draws the section to scale the way you would mark it out on the side
panel: every board as its outline, every corner dimensioned from the nearest edge of the panel's blank.
Where two boards meet in a corner it is drawn mitred — the outer and inner corner are what a butt joint
needs as well, so the joint stays your choice. Each driver, port and radiator shows its cutout
diameter, which you can type right on the sheet (it is saved with the element). A side-wall cutout is drawn on the
side panel in red, its corners dimensioned; the braces and the slanted boards of corner channels show dashed where they sit behind it, dimensioned too. **Print** prints the
sheet alone. The wheel or a pinch zooms at the cursor, dragging moves the sheet, **Fit** at the top right or a double click shows all of it again;
**Back** or <kbd>Esc</kbd> returns.

**Side \| Front \| Both \| Parts** picks the page (**Top** instead of Side when the Box card's View is Top). The **front** is the box as the listener sees it, beside the
side view and lined up with it, so a height reads straight across. It adds what the side cannot show: where each cutout
sits across the depth, and the width. A slanted board shows its cutouts foreshortened; boards standing on the front
from behind are dashed; a mouth is an opening; a board cutout in the front shows as drawn, a corner port as its triangle; a corner channel behind an open mouth shows its slanted board. **Front** alone dimensions both
ways, for printing the baffle on its own. **Parts** (there once the box has any) shows every brace as a cut part in true shape (a rib as its profile, bevels
included), identical parts counted (2 × 19 mm), drilled holes as a circle with its diameter, and every board with cutouts as
its face, lying as in the other views (the edge at the back side wall is named below), with the cutouts and the holes of its drivers and ports in it. The slanted
board of a corner channel is a part too: its larger face, the edge at the side wall on top, the smaller face dashed, the
bevels of its long edges written below; so is each cap. The board a corner port goes through has the triangles cut out.

It is also a quick **geometry check**: an end that sits a millimetre off — two walls at an opening that should
line up — shows up as its own dimension, where the drawing looked fine.

It works best for **simple cabinets**. With slanted walls, many boards meeting at one point or a folded horn,
the dimensions pile up and angles are not dimensioned. Then use **Save DXF** (or SVG) and dimension it in a CAD
program: the drawing lands there 1:1 in millimetres, every board's outline on layer BOARDS, the mitre and T-joint lines
on layer JOINTS (hide it and extend the faces for a butt joint), each cutout two cross lines (layer CUTOUTS), the side-wall cutouts on FFS_CUTOUT (both side walls), FFS_CUTOUT_FRONT and
FFS_CUTOUT_BACK with a number each, every flat brace on a layer of its own (FFS_BRACE_1 …), ribs on RIB_POSITIONS and corner boards on CORNER_POSITIONS (plan only). The
FFS\_ layers can be edited and [read back](#h-dxfback). The DXF
always holds **everything**, whatever page the sheet shows, each view on layers of its own: the front on
FRONT_BOARDS, FRONT_JOINTS, FRONT_CUTOUTS, FRONT_OPENINGS and FRONT_HIDDEN, the brace parts on BRACES, the boards with
cutouts on BOARD_3 with their cutouts on FFS_BOARD_3_CUTOUT, the corner boards on BOARD_PARTS; over each part its name, how many of it and its thickness (PART_NAMES). Splitting parts,
joints and steps for building is the CAD program's job.

**STEP** (under **Export**) writes the cabinet as one closed solid for a CAD program (3D print, render, a
mesher such as gmsh for Akabak): the boards over the depth, both side walls included, millimetres, Z up, the bottom
centred on the origin. Drivers and radiators are bores, each membrane a separate body ("Driver 1", "PR 1" …; drop it
for printing), shaped as the cone and dust cap. Round and flared ports are
bores with their tube; every brace is a body of its own. Slot ports and an element that does not fit its board are left
out with a note. No magnet, no basket.

<a id="h-dxf"></a>

## DXF import

**Import DXF** (in the plan, or drop a .dxf file anywhere) turns a section drawn in CAD into walls, replacing the
drawing (one Undo; drivers and ports go with the old walls). Prepare a **simple plan**: only the section, only the
walls, each board as its two faces (loose lines are fine, mitre and butt-joint lines may stay), no cutout drawn as a
gap — a gap is an opening. A curved wall goes on a layer named **FFS_CENTERLINE** as one centerline; then the plan's
bar asks how long its straight pieces may be. A file that names no unit gets one by its size, and the bar lets you
change it.

### Edit in CAD and read back

With the cabinet still open, **Import DXF** reads FFS's own plan **back into it**: shape flat braces and cutouts
in CAD, with arcs and exact positions, then import the file. Drivers, crossover, stuffing and curves stay. One Undo.

- **One layer per part**: FFS_BRACE_2 is brace 2 (outline and holes), FFS_BRACE_2_CUTOUT its cutouts, FFS_CUTOUT_1 the first
  side-wall cutout (\_FRONT or \_BACK at the end: one side wall only). Change or replace the outline on that layer; it must be closed.
- **Cutouts in a drawn board** (one that stands on edge in the section) are on FFS_BOARD_3_CUTOUT for board 3: in the front
  view when the board faces you there, where the side walls' edges show as well, else on the board's part below the views. The part itself is on BOARD_3 (plan only). A part counted 2 ×
  changes both boards. The text FFS-BOARD 3 must stay with its cutouts. A board cut into several pieces has no such layer unless it faces you in the front view.
- **A new part** goes on FFS_BRACE, FFS_CUTOUT, FFS_CUTOUT_FRONT or FFS_CUTOUT_BACK, without a number.
- **Missing or hidden layers change nothing**, so hide what is in the way. Delete a part in FFS, not in CAD.
- All other layers are plan only. Walls are not read back: change them in FFS.
- Leave the small text on FFS_INFO where it is: it tells FFS where the drawing sits. Move the drawing only together with it.
- FFS asks first when the cabinet was changed since the export.

To open the file as a new drawing instead, import it into an empty window.

# Reference

<a id="h-settings"></a>

## Settings

The gear in the top bar. These belong to this browser, not to a document:

- Theme, tooltips on or off, UI size.
- **Full screen**: hides the browser's address and tab bars, handy on a tablet. Esc leaves it.
  Only where the browser allows it; not remembered.
- **Fine dB grid** (Off \| 5 \| 2 \| 1): unlabelled lines between the SPL graph's dB ticks, for slopes and ripple by eye.
- **Show Sd bar on drivers**: the channel width with the cone's area, see [Driver](#h-elements).
- **Ask to save on close**: closing or reloading with unsaved changes asks first. On by default.
- Snapping: endpoints, walls and axis (horizontal, vertical, the wall's own direction) can each be
  switched off; how near the pointer must come to catch, and how far it must go to let go.
- **Nudge**: how far the arrow keys move the selection (default 2 mm, with <kbd>Shift</kbd> 10 mm): a corner or
  wall (joined walls follow as in a drag), a driver, port or passive radiator along its wall (in the side wall
  freely), a rib's end, a layer brace's picked corners or a corner slot's picked part. Nudging never snaps; a run of presses is one undo step.
- **New drawings** (folded): board thickness, depth and material a new, empty drawing starts with; opened files keep
  their own. **Flared ports**: every newly placed port starts flared.
- **Curve export** (folded): where the export grid starts and how many points per octave (see [Files](#h-files)).
- **Shortcuts**: click a field and press the new key (the arrow keys too, so Nudge can sit elsewhere).

<a id="h-keys"></a>

## Keyboard

<table>

<tbody>

<tr>

<td>

<kbd class="mod">⌘</kbd> <kbd>Z</kbd> / <kbd>Shift</kbd> <kbd>⌘</kbd> <kbd>Z</kbd> (Ctrl Y)
</td>

<td>

Undo / Redo
</td>

</tr>

<tr>

<td>

<kbd class="mod">⌘</kbd> <kbd>O</kbd> / <kbd class="mod">⌘</kbd> <kbd>S</kbd>
</td>

<td>

Open / Save a document; Mac app: with <kbd>⇧</kbd> Save As (Safari keeps <kbd class="mod">⌘</kbd> <kbd>O</kbd> for itself: use the Open button or drop the file)
</td>

</tr>

<tr>

<td>

<kbd class="mod">⌘</kbd> <kbd>A</kbd>
</td>

<td>

Select every wall (then turn or mirror the drawing)
</td>

</tr>

<tr>

<td>

<kbd>Delete</kbd> / <kbd>Backspace</kbd>
</td>

<td>

Remove the selection
</td>

</tr>

<tr>

<td>

<kbd>Esc</kbd>
</td>

<td>

End a wall, then back to Select; closes a page or card
</td>

</tr>

<tr>

<td>

<kbd class="alt">Alt</kbd>
</td>

<td>

No snapping while held
</td>

</tr>

<tr>

<td>

<kbd>Space</kbd> + drag
</td>

<td>

Pan
</td>

</tr>

<tr>

<td>

<kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd>
</td>

<td>

3D view: side, front, top, iso
</td>

</tr>

<tr>

<td>

<kbd>5</kbd> / <kbd>6</kbd>
</td>

<td>

3D view: X-ray / Stuffing on or off
</td>

</tr>

<tr>

<td>

<kbd>7</kbd> / <kbd>8</kbd> / <kbd>9</kbd>
</td>

<td>

3D view: section square to Front / Side / Top on or off
</td>

</tr>

</tbody>

</table>

In a number field the arrow keys step the value; the curves follow each step. Once a field is
clicked, the **mouse wheel** or a **two-finger scroll** steps it too, anywhere over its row, so the
pointer need not stay on the field: on the Mac toward you = up, with a mouse on Windows, Linux and Android
away from you = up; <kbd>Shift</kbd> = a third of the step. One scroll
gesture is one undo step. <kbd>Return</kbd> commits a typed value, <kbd>Esc</kbd> drops it.

<a id="h-limits"></a>

## FFS Lite and the Mac app

FFS Lite is light on what it needs: one file that runs in any browser on any system, no install, no internet
once it is downloaded. The Mac app FFS is this same page; it only runs the 3D field and the wall modes natively,
which is faster. Documents go back and forth between the two unchanged.

<a id="h-license"></a>

## License

FFS is **free to use for non-commercial purposes**. It is licensed under the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0); the full text:

The full text: [LICENSE](LICENSE).
