| Key | Action |
|---|---|
| N | Add a point: arms the crosshair — next click places it (drag = a region; Add ▾ picks circle / rectangle / polygon) |
| click (not armed) | Annotate by hand: place the point selected in the list on this frame, replacing the tracker's position (◆ on the timeline); on or beside the ◇, exactly at the ◇. Nothing selected = nothing placed (a notice says so; a click on a marker selects that point). Two quick clicks are two clicks, so frame-by-frame digitizing never loses one. One Ctrl+Z step |
| click another camera | Switch to it; with N armed, switch **and** place the point there |
| ＋ New point (POINTS panel) | A point with no position yet, selected — in every camera's list |
| A | With a calibration: place the selected point at the ◇, where two or more other cameras put it |
| Alt+click | With a calibration: where this spot can be in the other cameras (nothing is edited; Esc clears it) |
| Shift+< / Shift+> | First / last frame the selected point has data on; with nothing selected, the segment's first / last silhouette |
| , / . | Previous / next hand-placed frame of the selected point |
| T / Track | Track ONLY what is selected: the points selected in POINTS and the segment while its SEGMENT row is selected (nothing selected = nothing tracked). With **Body** on, a selected landmark that is kept on the silhouette brings the segment into the run too. The selection is saved with the project |
| Ctrl+A | Select everything to track: every point and the segment (Edit → Select Everything to Track) |
| several selected + right click (POINTS) / hold right on one of their markers | One menu for all of them: track these, clear here / in the window / whole tracks, delete, hidden here, show / hide, Tracker, fill gaps (+ the segment's silhouette when its row is selected); a short right click on one of their markers clears all of them on this frame |
| AT / CT / MS (POINTS row) | That point's tracker — AllTracker, CoTracker3, Moving spot (right-click → Tracker); AllTracker and CoTracker3 points run one after the other, a point that stops ends the run for all |
| hold left + move | Pan the view — from a marker too; markers are never dragged. (A sideways touchpad swipe does not zoom) |
| right-click a marker (short) | Clear that point on this frame only, and select it (one Ctrl+Z step). On one of several selected markers: all the selected **points** on this frame, never the silhouette. Does nothing while the Pan tool (H) is on |
| hold right on a marker (½ s), or right-click its name in POINTS | The point's menu: rename, appearance lock, data source, hidden-here, *May leave the segment*, delete — plus go to its first / last / first hand-placed / last hand-placed / first doubtful frame; clear its position on this frame, in the selected window, or its whole track; fill the gaps between its hand placements with a smooth curve (or replace everything between them); and, with a calibration, snap it to the other cameras' rays or place it at the ◇ |
| J / Shift+J | Next / previous low-confidence (red) stretch |
| Shift+X | Mark the selected point hidden on this frame: kept, not exported, not used for 3D (again to unmark; timeline selection → right-click marks a window) |
| Shift+N | Note on this frame (green ▲ on the timeline; Edit → Annotator Name records who) |
| O / L | Onion skin (ghosts of the previous / next frame) / loupe (magnifier under the cursor) |
| View → Trails / Display filter | Fading trails — Off / Last 10 frames / Custom… (any length up to 1000) — with optional upcoming path, in every camera while Track ▾ → Every camera is ticked; contrast / brighten / frame-difference view (display only) |
| S | Segment tool: click the animal (Shift+click = not the animal, drag = box); S again or Esc when done. The new segment's row is selected, so Track runs it |
| SEGMENT row (right panel) | The tracked segment as its own row: checkbox shows/hides the silhouette, double-click renames, right-click jumps to its first/last silhouette, clears this frame / the selected window / all of them (clicks kept), or removes it |
| Body (toolbar toggle) | Keep tracked points on the segment: a point a few pixels outside the silhouette is nudged back onto it; a landmark that really leaves it **stops the run at that frame** (its track ends on the frame before). Right-click a point → *May leave the segment (free point)* to exempt it |
| Segment ▾ | Pick the segmentation model (SAM 3 / SAM 2.1), with each entry's weight status; last entry opens Settings |
| Ctrl+, | Settings: segmentation model (SAM 3 / SAM 2.1), Hugging Face token, mask opacity — also the last entry of the **Segment ▾** dropdown |
| T | Start tracking / pause (semi-automatic mode: one step); with Track ▾ → Every camera, in each camera that has the points |
| Shift+T | Several cameras: this run in every camera that has the points here, all at the same time (X stops them all; one Ctrl+Z undoes all) |
| Space | Play / pause preview — pauses tracking while a run is live |
| X | Pause tracking |
| F / B | Frame forward / back (in semi-automatic mode, F *tracks* one frame forward) |
| Shift+F / Shift+B | Jump forward / back by the *step* size (toolbar spinner) |
| H | Pan tool — a tool for looking: a click or right click on a marker edits nothing while it is on (middle-drag always pans). H or Esc ends it; so does picking Add (N) or Segment (S): only one of Pan / Add / Segment is on at a time |
| + / − (or =) | Zoom the video in / out around the pointer |
| Shift+ + / Shift+ − | Zoom the timeline's time axis (also Ctrl+wheel over it) |
| ← / → (Shift: ±step) | Step frames |
| Home / End | First / last frame |
| E | Mark event start / end at the current frame |
| R | Reset view (fit video to window) |
| Shift+C | Clear the frame cache and re-decode the current frame (failsafe for a stale/garbled picture) |
| Shift+drag (timeline) | Select a frame window **and the lanes under the drag** — segment lane, point lanes, or both |
| Delete | Clear the timeline selection (the lanes it covers decide: silhouettes, those points' tracks, or both) — or, with no selection, delete the selected point(s) |
| Esc | In this order: leave the segment tool, cancel point placement (or a half-drawn region), leave the pan tool, cancel a half-marked event, clear the timeline selection, clear the look-here line of an Alt+click, deselect the point |
| Ctrl+Z | Undo the last tracking run or the last edit (a click, a right-click clear, Ctrl+click, Delete, Shift+X, a timeline clear). Clicks with the segment tool are not part of it (right-click a click → Remove this click) |
| Ctrl+2 | Show only the working camera (hides the others and stops them decoding); again to show them |
| Ctrl+Shift+2 | Active view only: only the working camera reads its video, the others stay where they are; again for Sync all views (View → Other cameras; **Sync all** in the CAMERAS panel) |
| Ctrl+1 | Show / hide the Segment & Points panel |
| Ctrl+3 / Ctrl+4 / Ctrl+5 | Reconstruct 3D landmarks / carve the volume at this frame / show the 3D view |
| 3D → Set World Axes… | Choose the 3D world's origin, +X and +Y from three landmarks (+Z by the right-hand rule) |
| Ctrl+6 | Body: the side-by-side view |
| Enter / double-click | Close a polygon region |
| F1 | The user manual (**Help → Keyboard & Mouse Reference** lists every key) |
| Ctrl+O / Ctrl+Shift+O | Open video / project |
| File → Open Folder of Videos… | Several cameras in one folder: tick which videos to import, choose the base camera; saved as one project |
| Ctrl+S / Ctrl+Shift+S | Save project / save as |
| Ctrl+E | Export tracks |
| File → Export Overlay Video… | An MP4 with markers, names, skeleton, silhouette, trails, frame counter, events and notes drawn on it |

---

[← Projects & autosave](Projects-and-Autosave) &nbsp;|&nbsp; [Home](Home) &nbsp;|&nbsp; [Accuracy →](Accuracy)
