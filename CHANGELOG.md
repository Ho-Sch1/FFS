# Changelog

What changed in each release, newest first: read down to the version you have. Downloads: [releases page](https://github.com/Ho-Sch1/FFS/releases).

## 0.9.5 (2026-12-31)

### New
- **Cross-section curve:** the channel's cross-section along its way to the mouth, in a movable card (**Air map**, then **A**). It follows every edit; point at the curve and the place shows in the drawing. For horns and lines.
- **Corner walls that meet in the middle:** with Mirror on, a corner line close to the mirror axis runs up to its own mirror twin, without a board there. For horn channels that narrow toward a slot shorter than the cabinet is deep.
- **Board cutouts through CAD:** the plan DXF carries the cutouts of drawn boards on their own layers. Edit them in CAD, import the file again, and the open cabinet takes them over.
- **Plan:** the DXF names every part, with quantity and thickness; the parts page shows boards the same way round as the other views and no longer dimensions curves point by point.
- **Notes:** an optional title, shown on the button; the card grows with its text.

### Simulation
- **Slot ports:** the air inside ran about 15 % too slow. A long slot port's own pipe resonance now sits about 15 % higher; the tuning in the bass hardly moves. Round ports and drawn slots are not affected.
- **3D Field:** half the mesh for slot ports shorter than the cabinet is deep.

### Fixed
- **Mirror:** switching it on could close a corner channel, move a cutout to the other side or make dimension lines jump. Dragging a slot board glued beside its mirror image made it jump. Importing a DXF with Mirror on doubled the walls.
- **Corner channels:** boards in the way are now cut for the channel, and stuffing lies on its slanted board. Before, the 3D view could show the channel closed and the 3D Field refuse to start.
- **Wall Modes** showed no box when the driver fires straight up or down.
- **3D view:** some cabinets drawn as a top view opened flat, as seen from above.
- **Settings:** tooltips are no longer cut off at the card's edge.

## 0.9.3 (2026-12-28)

A quick fix on top of 0.9.2.

### Simulation
- **3D Field:** with some stacks that have an opening at the joint, a run stopped with "Unreachable code" (FFS Lite, and the Mac app before macOS 26). Fixed.

## 0.9.2 (2026-12-28)

A small release on top of 0.9.1.

### New
- **Settings > New drawings**: board thickness, depth and material a new drawing starts with, and whether new ports start flared.

### Simulation
- A flared port switched to **Slot** kept the flared port's lower end losses and higher air speed limit. A slot now always counts as sharp-edged.

### Drawing and handling
- **Plan**: with the Box card's View on Top, the sheet calls the drawn section **Top** instead of Side. The **Parts** button shows only when there are parts.
- **Stack**: mouths that meet at the joint between two boxes no longer raise a message; that is how such a cabinet is meant.
- **SPL graph**: a mouth that runs over the edges of the box (front, board cutout, side-wall cutout touching each other) is one curve, the sum of its parts.
- **Messages**: plain hints show in grey; red is left for what FFS leaves out, computes otherwise than drawn, or cannot be built.

## 0.9.1 (2026-12-27)

An interim release: mostly fixes, plus a few new functions. Those marked *beta* are little tested so far; feedback is welcome.

### New
- **Mirrored stacks (beta):** a **Mirrored** switch on the Stack card. Touching boxes become mirror images, so outlets at a corner meet in the middle of four cabinets.
- **Stacks in the 3D Field (beta):** any stack, mirrored or not, also on the floor, in the Both and BEM runs. Every further box in the mesh takes more memory and time.
- **Cutouts in flat braces (beta):** **Trim** › **Cutout** and **Import DXF** now work there too.
- **DXF back into the open cabinet (beta):** reshape flat braces and side-wall cutouts of the exported build sheet in CAD, then **Import DXF** updates them. Drivers, crossover, stuffing and curves stay; walls are not read back.
- **Phase in the FRD and ZMA export**, for crossover programs such as VituixCAD. SPL phase counts from the reference arrow, not from the mic.

### Simulation
These change results; existing cabinets may read differently.
- **Several outlets:** with Baffle Step on, the openings of a cabinet or stack load each other the way its body lets them. Tunings shift slightly, by several Hz in stacks with outlets close together.
- **Closed openings:** an opening flat against a Boundary Loading wall or the next box of a stack now counts as closed, with a note. From 1 mm on it is a real gap.
- **Outlets** running over a corner, cut at a slant or cut off-centre into a board now count with their real shape and place. Side-wall openings feel a wall close in front of them.
- **3D Field:** a driver beside a side-wall cutout, or the chamber behind two cutouts meeting at a corner, could be missing without a message. Fixed, and Start is now blocked if a chamber's air is ever missing. Hair-thin gaps at a wall no longer give false peaks.
- **Watts and Max output:** 8 ohm drivers with a low Re (e.g. 18DS100-8) counted as 4 ohm.
- **Wall modes:** thin leftover strips beside cutouts and ribs no longer give false low modes.

### Drawing and handling
- **FFS Lite on iPhone and iPad** starts again in Safari with ad blockers such as Wipr Extra. If the Lite cannot start, it now says why.
- **FFS Lite on Android** saves files under their own name instead of `name.ffs.json`, and Open no longer greys out `.ffs` files (iPad too).
- **Mouse wheel** in number fields on Windows, Linux and Android: up now raises the value.
- **Dimensions (M)** shows the outer sizes in the drawing too; the Outer size button and its key O are gone.
- **Build sheet:** zoom and drag, clearer dimensions, corner channels, and driver and port holes on the Parts page. ⌘P / Ctrl+P prints it, or the drawing, instead of a blank page.
- **Side-wall cutouts** follow the walls they were drawn up to; imported ones stay put. Mirrored cutouts keep their twin when a corner is dragged.
- **Reference arrow** can be dropped into a side-wall cutout: that side is then the cabinet's front.
- **Driver library:** seven Faital Pro outlines had the wrong scale, most of all 21XL3000 and 8PR150. Load the driver again to update a placed one.
- Smaller fixes: faster 3D view on large cabinets, boards catch flush with free board ends, flat braces at different depths no longer merge, points no longer jump along a wall, the Stack card is no longer mirrored for cabinets facing right, and web addresses in Notes can be clicked.

## 0.9 (2026-12-20)

### New
- **Cutouts (beta):** **Trim** › **Cutout** draws an opening into a board or side wall in the 3D view: a window in a divider, slots in a flare, a vent in a side wall. They count in the simulation, 3D Field, STEP export and build sheet (new **Parts** page with each cut board in true shape).
- **Cutouts and DXF:** **Import DXF** brings in a shape from your CAD tool, e.g. a rounded opening or a row of slots. Side-wall cutouts also travel with the cabinet's own DXF export and import.
- **Driver library:** SB Audience (39 models), Beyma (87) and Oberton (78) added. Nearly all B&C and most Eighteen Sound drivers now have their drawn outline.
- **Notes:** a free text field saved with the document (the sheet after the snapshots' +).
- **Check for updates** in the settings: asks GitHub only when you click it.

### Simulation
These change results; existing cabinets may read differently.
- **Stuffing classes:** fibre is now **Wadding**, **Dense** (polyester mats such as Bondum) or **Mineral** (glass and rock wool), foam **PU** or **Melamine**; no more pore sizes to type. Dense mats and mineral wool damp much more than wadding of the same density. Fibre in older files reads as Wadding: pick Dense or Mineral where it applies.
- **Melamine** damps a little more above about 500 Hz, closer to measurements.
- **Driver volume:** a front-mounted driver's chassis now fills its mounting hole, which shifts the box volume a little. On an inner board, switching **Rear mounted** no longer changes the total.
- A port from a channel into a closed side chamber (resonator, corner absorber) no longer short-cuts the channel: the bass of such cabinets was far too low.
- **Max output** was far too low when one driver had an active filter and another had none.
- **3D Field:** fixed jagged curves after switching Baffle Step, and up to 4 dB too little from a mouth across the mirror axis in FEM runs. More slot-loaded cabinets mesh, and a changed setting restarts the meshing at once.
- Drivers, radiators and ports in the back one of two slanted side walls were missing from the 3D view, 3D Field and exports.
- Smaller fixes: wall modes with braces running past an inner board, loose fill around the driver's basket, stuffed corner channels at high frequencies, and no SPL curve from a fully enclosed driver.

### Drawing and handling
- **Off** works for a whole absorber: Shift/⌘+click adds a stuffing to the selected walls.
- **XY** on a straight stuffing mat shows its two ends, to lay a plug exactly from wall to wall.
- **Temporary measures** step smoothly, through 0 into negative values, and no longer jitter or run away.
- **Xmax** shows as a thin dashed line in the excursion graph.
- **DXF import:** rounded corners and arcs inside polylines no longer come in bent the wrong way.
- **Mirror axis:** elements stacked at different depths on one board keep their own twins.
- Smaller fixes: smoother 3D turning with a section on, one undo step for nudging mirrored or cloned parts, a switched-off passive crossover survives joining units, and Chrome and Edge save into the folder FFS used last.

## 0.8 (2026-12-08)

### New
- **Air map** (button and key V): the air in the drawing coloured by how fast it moves — where a fold, an edge or a port squeezes it — or, with **v | p**, the pressure with its sign (at a line's resonance the loud ends turn red and blue, the knot white). Peak over the sweep or at one frequency; a click into a graph sets it. Hover to read the value at any spot. On the 3D Field page the same map as a section through the 3D solution (Front | Side | Top, movable with Plane). No limit is drawn: you judge. Inspired by Boundary Lab's flow arrows.
- **Corner slots and corner walls** (**Trim** tool, formerly Enclosure Edge): draw a line beside a board and FFS fills the corner between that board and the side walls with a triangular channel behind a slanted board. Ends close on the boards they meet or go through an outer board as a **corner port**; closed at both ends it is a corner wall with dead space behind it — e.g. to taper a horn locally. Width, depth (chained, slant kept), length, caps and a fill of fibre or foam in the card; drag, nudge and temporary measures in the drawing; mirror twins with a mirror axis. In the simulation, 3D view, 3D Field, wall modes and STEP export.
- **Glued boards and drawn slots:** a new wall started beside a board lands flush on its face; boards lying face on face are glued (thin orange line) and move as one piece, also in the wall modes. Slot loading is drawn: a rear-mounted driver with two boards on its front; the slot's width and offset show as measures, the slot follows the driver. Rear mounting now counts in the simulation too, and slot ports tune closer to the 3D field.
- **Off** (button and key H) in the row of a wall, brace, corner slot, port, radiator or stuffing: the part stays in the drawing, pale, but the curves, the 3D Field and every export leave it out — an A/B check without deleting. Saved with the document.
- **Driver outlines:** Chassis button **Outline** loads the driver's real side view as a DXF; drawn in place of the symbol, in the 3D view and in the STEP export. The catalogue brings outlines for all Lavoce drivers, 71 Faital PRO drivers and the first Eighteen Sound one. Display only.
- **XY** button in the row of a wall, brace, rib or corner: type a point's coordinates in mm from the drawing's lower left corner, for exact placement where snapping does not help.
- **Active filters:** **PEQ** (parametric bell) and **LT** (Linkwitz transform, filled in from the box's own Qtc); **Show** draws the filter on the SPL graph. Passive crossover: **Show** draws the voltage on each coil; the scroll wheel steps parts through E24 (Shift: E96). Suggested by Heinrich.
- **3D Field: a new mesher** built from the cabinet's real 3D body, the same one the STEP export writes and the 3D view now shows. Slanted boards, rib bevels, flared ports and slanted side walls are meshed in their true shape; difficult cabinets mesh far more reliably, and symmetric ones run as half or quarter models in nearly every case.
- 3D Field: a microphone **inside** the cabinet is heard there by the 3D run too, with the box's standing waves (checked against Heinrich's test box); closed-back tweeters are part of the run, so a two-way gives the whole curve.
- 3D Field in FFS Lite: Full and BEM runs at a high To are several times faster (a small two-way at 4 kHz: 45 s per frequency instead of over three minutes).
- Driver catalogue: an **impedance filter** (≤2, 4, 8, 16 ohm); several Eighteen Sound drivers with real motors, cone depths and fitted voice-coil models.

### Simulation
- Channels lying one above the other in the depth (folds built from braces and ribs) are told apart: air passes only where the open parts face each other. Before, such a box could tune far too high (a double 18" bandpass: 59 Hz, now 42, measured 38). Ribs filling the whole depth now close a channel like a wall.
- Linings and partial stuffing leave the open part of a channel free for the air. Before, a lined vented box came out far too damped.
- Drivers take their real volume out of the box (the cone's dish was counted twice: about 4 L with an 18"). Tuning drops a little, closer to measurements in horns.
- Wide mouths near the floor or a wall: the reflection is averaged over the whole opening; a false peak in fast FEM runs is gone.
- Header readout (fb / Qtc) is more reliable: a box with no way out always reads as closed, a vented box as vented, also when tuned below the shown range.
- **Coil ΔT** shows how far the hot voice coil raises Qts.

### Drawing and handling
- A wall's length change leaves the drivers, ports and radiators on it where they stand; a board moved against a driver pushes it along.
- A wall end lines up flush with the faces of nearby level or upright walls, not only with their centrelines.
- Clicking again steps through everything under the pointer: element, reference arrow, stuffing, corner slot, wall, brace.
- Cards dragged away stay open (with a ×); a double click puts them back.
- 3D view: turning no longer drops the selection, and more of what you pick is marked (corners, rib ends, stuffing).
- Mirror axis: walls across the axis or meeting on it no longer jitter or collapse; Cut on the axis gives a mirrored pair.
- 3D Field and Wall Modes pages: settings in one floating panel, the view gets the whole area; the buttons stay lit while their page is open.
- Help page: larger text, wider column, contents and text as one page. Files note the FFS version they were saved with (nothing about you).
- Many smaller fixes: cards no longer stretch on Intel Macs, long file names no longer push the readout away, smoother panning with many mats, and hair-thin gaps between boards no longer stop the 3D Field or the STEP export.
