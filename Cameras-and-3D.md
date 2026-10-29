Filmed the animal from more than one angle? Put every camera in **one project**
and keep them in sync.

1. **All the videos in one folder?** **File → Open Folder of Videos…** lists
   every video in it (picture size, frame rate, length): tick the ones to import
   and put them in **camera order** (Move up / Move down): camera 1 is the
   reference clock, and the order is the order of the cameras in calibrations,
   3D and exports — keep it the same as your calibration's. They open as one
   project, each camera named after its
   file (files that share a name, like a `GX010001.MP4` in each of eight
   camera folders, are named after their folders instead, or get a *(2)* — every
   camera name is unique, because offsets are matched by name), saved at once as
   `<folder>/<folder>.kinetrace` unless you untick that; if a project of that
   name is already there, you are asked before it is replaced.
   Or open the first camera's video as usual, then **＋ Add video** in the
   **CAMERAS** panel (top of the right dock) — pick one file or several at once,
   then put the project's cameras and the new ones in their order (the new ones
   are marked *new*). **Camera order…** under the CAMERAS list reorders an open
   project at any time: each camera keeps its points, offset, frame rate, lens and
   calibration (offsets are re-measured from a new camera 1 — nothing moves in
   time); a 3D result is dropped.
   Each camera appears as its own view in a grid above the timeline, showing its
   own tracked points and silhouette. **All cameras share one list of points**:
   a point added in one camera appears (greyed, not placed yet) in every other
   camera's LAYERS tree, under the same animal; select it there, click it on the
   video and track it. Animals are shared by name too (an animal made in one
   camera appears, with no silhouette, in the others). Rename, delete and moving
   a point to another animal act on every camera at once (one Ctrl+Z step), a skeleton
   chosen in one camera is given to the others, and a camera added later gets the
   whole list. Switching cameras keeps the selected point selected. Up to 15
   cameras. Adding a
   camera to a calibrated project keeps the calibration, and 3D goes on with
   the calibrated cameras (two are enough), leaving the new one out and saying
   so. To bring it in, track the wand in it and calibrate again, or import a
   calibration that includes it.
2. **Line them up.** The **first camera you load is the reference** — its offset
   is always 0 and is not editable. Every other camera carries a **frame
   offset**: *the frame this camera shows when the reference is at its frame
   0*. A camera switched on N frames **after** the reference has offset **−N**;
   one switched on earlier has +N. That meaning does not change when you switch
   which camera you are working in.
   The quick way is **3D → Sync → Sync Cameras (Sound / Motion)…**: from the
   cameras' **sound tracks** (claps, voices — with a noise filter; the usual
   way for hand-started cameras) or from *how much the picture changes*
   frame to frame, each camera gets an offset and a verdict (CLEAR / WEAK /
   NONE). The motion method needs a change that is large in the picture (a person or
   animal crossing, a flash, the wand close to a camera); a small object far away is too
   little of each frame to be seen, and its verdict is NONE — use sound there. It works on
   a stretch around the instant on screen — the motion method looks in
   exactly the window you ask for — so park the playhead near the clap first;
   Cancel stops a running search at once (also while sound is being read), and a
   silent track or a file that could not be read is named as such per camera;
   then press **Apply the ticked offsets**. The manual way (the reference camera's offset box and its ▲▼ are greyed out: it is
   the clock): scrub to something every camera saw — a flash, a
   clap, the first contact — then step that camera's offset with the box's
   **▲** (one frame later) / **▼** (earlier), or type it, until the same moment
   is on screen in both views. Only that camera's picture moves, also when it is
   the camera you are working in (the playhead moves with it). Or line every
   camera up in one press: untick **Sync all** (Active view only), click camera 1
   and scrub it to the moment, click each other camera and scrub it to the same
   moment, then press **Align all cameras to their current visible frame** above
   the list. Example: camera 1 shows the flash at its frame 600 and camera 5 at
   its frame 540, so camera 5's offset becomes −60. A camera counts as parked only
   once you have moved it: one you never clicked, or only looked at, keeps its offset,
   a measured sub-frame one too (the status bar names it); Ctrl+Z undoes the press. The panel
   then tells you the **overlap** — the frames for which every camera has a
   picture.
3. **Work one camera at a time.** The camera you track is the one selected in the
   panel (or just click its view). Points, silhouette, skeleton, events, undo and
   the timeline are all *that camera's*; the others stay visible but view-only,
   scrolling along with the playhead through their offsets. Switching cameras
   keeps you on the same instant, so you never lose your place. A plain click on
   another camera's picture only switches to it; with **N** (Point) armed the click
   switches **and places the point there** in one go. A switch puts the segment
   tool down and drops a half-marked event (they belong to the camera you left),
   while the toggles — Follow, Auto-pause, ROI, Mask, the point model — stay as
   you set them. Every camera has the same list of points, in the same order;
   **＋ Point** above the LAYERS tree makes one with no position yet in every
   camera, ready to be clicked in each. **Track ▾ → Every camera** (or
   **Shift+T** once) tracks the selected points — or all — in each camera that has
   them at this instant, ball markers included, all cameras at the same time, each
   live in its own view (the button reads "Track ▶ · 3 cams"; semi-automatic F
   steps a frame in every camera; X stops every camera at once; one Ctrl+Z undoes
   it in every camera; a point lost in one camera does not stop the others, and
   the playhead ends where it was lost). Each camera tracks a point with **its
   own tracker** (right-click → Tracker → *Only in this camera*: AllTracker where
   the landmark is large, Moving spot where it is a dot, *Hand only* where you
   click it yourself); LAYERS shows the tag of the camera on screen, and a camera
   added later starts its points on the project's point model. The cameras take turns on the graphics
   card a frame at a time: the memory of one run, and each camera's result is
   exactly what tracking it alone gives. The Track ▾ menu stays open while you
   tick, so the run mode, Every camera and the point model combine; if only the
   working camera has the point here, Track says which camera lacks it. While
   Every camera is ticked, every camera draws its own trails (View → Trails: Off /
   Last 10 frames / Custom…), during the run and while you scrub afterwards.
4. **Everything is saved in the project** (Ctrl+S): every camera's video path,
   tracks, silhouette and offset, and which one you were working in. Reopening a
   project reopens all the videos and asks you to locate any that moved. A
   camera whose video you cannot locate is left out of that session, and the
   project is then **not** overwritten (Save asks for a new name), so
   reopening once the drive is back gives you every camera again.
5. **Export for 3D**: choose **ALL CAMERAS — DLTdv8 xypts…** (Ctrl+E). It writes one
   file with `pt1_cam1_X, pt1_cam1_Y, pt1_cam2_X, …` columns, matching
   landmarks **by name** across cameras — the input DLTdv / Argus / a
   triangulation script expects. **Row k is frame k of the reference (first)
   camera, counting from 0**; the other cameras are read at their nearest whole
   frame through their offsets (DLTdv works in whole frames; the sidecar gives each
   camera's offset and rate), and `NaN` fills every cell a camera has no data for.
   Pixels are DLTdv8's: top-left origin, first pixel = 1. The
   `*_pointnames.csv` sidecar names the points, the convention, the rows and
   which video is cam1, cam2, …. The shared point list keeps the names equal in
   every camera, so each landmark lines up. The ordinary 2D exports stay per camera and default
   to `<project>_<camera>_tracks.csv`, so one camera's files never overwrite
   another's. To SEE the cameras together, File → Export → Overlay Video → **Views: All shown
   cameras together** writes one synced video of the cameras shown in the window.

**View → Other cameras** (or **Sync all** in the CAMERAS panel) decides how the
other cameras follow the playhead: **Sync all views** (the default — every
camera shows the playhead's instant, and a single step shows every camera's new
picture at once; each camera shown keeps up to about ±20 frames around the
playhead in memory, read in the background with the same decoder, so steps are
instant and the pictures exact — see [[Performance]]), **Active view only** (Ctrl+Shift+2 — only the working camera
reads its video; the others stay on the picture they last showed, dimmed and
captioned "not following", whatever you do, until Sync all views is back or you
click one to work in it; the guides in the working camera keep working, because
they come from the other cameras' tracks) or
**Only the working camera** (Ctrl+2, or just **M** — the others are hidden and stop
decoding, which gives scrubbing the whole disk back; **M** again puts every camera
back in the same order and sizes, hidden ones still hidden). With many cameras, choose which are on
screen: each camera is ONE line in CAMERAS (its number, name and offset; **▶**
opens its controls — the offset box, frame rate, remove) with an
**eye** that shows / hides its view (a hidden camera is not decoded; its tracks
still count for 3D and the guides; **Show all** brings them back). With
**Track ▾ → Every camera**, a hidden camera is **tracked too, without being
drawn** — the Track button says "(n hidden)" and a warning names them when the
run starts (click it to show them all). Drag a view
by its **title bar** onto another to move it there — only the screen changes,
the cameras keep their numbers; right-click a title bar to hide it or put the
views back in camera order. The choice is kept with the project. The timeline
always shows the **working** camera (outlined in blue); where only another
camera has a body part (on the frame that camera's view shows), its row shows a
thin line (hover it: which cameras),
so a point tracked in another view never looks lost. Cameras may run at
*different frame rates and resolutions*: a camera at twice the reference rate is
marked **×2** in the panel, steps two of its frames per reference frame, and
carries its offset in its own frames. Each camera's row shows the rate it
recorded at (**30 fps**): high-speed footage is often saved for slow-motion
playback, so the file says 30 while the camera filmed at 240 or 1000 — click
the button and enter the real rate (marked **\***; offsets are kept, the ×n and
every time in seconds follow). The same button fixes a single camera's speeds.

**Keep a lens profile for later.** File → Export → **Lens Profile…** saves any camera's
lens profile at any time, however it was made (checkerboard, GoPro's lens model, a
file): Kinetrace `.klens.json`, OpenCV `.yml` / `.json`, or an Argus `.txt` line for a
standard lens; with two or more cameras profiled, **Every camera with a lens — one Argus
camera_profile.txt** writes them all in one file for Argus Wand (a line per camera,
pixels y up as Argus counts them; Kinetrace reads it back). A `.klens.json` measured from
a checkerboard or a ChArUco board names its board video (name and path), the board, and
the frame numbers of the boards it used, so you can go back to them.
3D → Calibrate → **Load a Lens Profile for Cameras…** attaches a saved one to every
camera you tick, in one go (a rig of 5 + 5 or 4 + 4 + 2 identical cameras: one load per
group). Each camera's row says what it records and what the file does to it: fits, fits
turned (a camera filmed on its side), does not fit (another picture size, cannot be
ticked) or replaces its profile (never ticked for you). **Tick every camera it fits**
ticks the rest; untick cameras of another model, lens or mode - the same picture size
does not prove the same lens. Use it for the same camera in another project, or for
other cameras of the same model, lens, zoom and recording mode.

**Identical cameras share one lens calibration.** Ten cameras of the same model,
lens, zoom and recording mode need only one checkerboard: the lens wizard's last
page offers *Also use it for the other cameras with … pictures*, and the wand
wizard's Cameras page has **Use for all** on each camera's lens row (a camera
with a different profile of its own is replaced only after a yes). The lens rows
change nothing until *Use this calibration*: Cancel leaves every lens as it was,
and one Ctrl+Z after Finish takes the lenses back with the calibration. Units of one
model still differ slightly, so the wand fine-tunes the focal length of every
camera sharing a profile. On a test rig that made a shared profile as accurate
as one per camera (0.34 % camera spacing error against 2.1 % with the focal
lengths held).

**GoPro footage** (read only for videos straight from a GoPro HERO or Mission; a
copy another program exported usually loses it). When a GoPro video opens, Kinetrace
reads what the camera wrote into the file and warns once about what can spoil 3D:
stabilisation left on (HyperSmooth / EIS re-warp every frame: no lens calibration
holds), dropped frames, a camera that was knocked or moved during the recording (with
the frame), and lens modes, frame rates or shutter speeds that differ between cameras.
**3D → Cameras Overview…** lists every camera (GoPro or not): what it records, its lens
profile and whether it is used, whether the 3D calibration covers it, and for GoPro
footage its settings, its tilt from the gravity sensor, dropped frames and when it moved
(click a *Moved* cell to go there). The same at a glance: each CAMERAS row has a lens
badge (**lens ✓** / **lens ✗** not used / **no lens**); hover it for the details, click
it for the overview. Every
GoPro video also carries **GoPro's own lens model** for its recording mode, valid over
the whole picture: use it as it is (*Use GoPro's lens model…* in that window, or
*Use GoPro's lens without boards* in the lens wizard; it is the lens design, so each
unit differs by about 1 % in focal length and ~10 px in centre, which the wand partly
refines), or, better, choose **GoPro lens from the video + your boards** in the lens
wizard: GoPro's curve is kept and only the focal length and centre are measured from
the checkerboard, so the board need not reach the corners. On a real HERO12 2.7K Wide
video that matched the full checkerboard fit (0.68 px) without its run-away corners.
With timecode in every camera, Sync Cameras starts its search from the start times
(the camera clocks are set to about a second: a starting point, not the sync).

### From cameras to 3D (the **3D** menu)

6. **3D → Calibrate → Calibrate a Lens (checkerboard or ChArUco)…** — for wide-angle / action
   cameras (needed) or when unsure (the report says in pixels whether it
   matters). Best with the project of that camera open, so the profile can be
   attached to it at the end; with nothing open the wizard still runs and ends
   by saving a lens file to attach later. Its first page saves the printable
   board (*Save the checkerboard to print…*, or *Save a ChArUco board to print…*: 7 × 5
   squares of 30 mm with 22 mm markers). **A ChArUco board** (a marker in every white
   square) names each corner by its markers, so a board half out of the picture or partly
   covered still counts — choose *ChArUco board* under *Board* on the second page and type
   its squares across × down, the square and marker sizes and the marker dictionary (a
   board that cannot exist is said at once; one printed with OpenCV's older layout is
   recognised). Its corners are never dragged on the review page (none can be out of
   order): untick a board you do not trust. The ChArUco route follows Argus (Jackson et al.
   2016), adapted with its authors' permission. Print it, film it with that camera at the **same
   picture size** as its videos (another size is refused, naming both; a camera
   filmed on its side or upside down records the same size, its video only plays
   turned: film the board with the camera held normally and the profile is turned
   to fit, exactly; a Kinetrace lens file saved before the turn was recorded asks
   you to *find its checkerboard video* and reads the turn from it), and
   choose that video on the wizard's second page. The wizard finds the board,
   fits the lens (standard or fisheye model, chosen automatically: *auto* fits
   both to the same boards and says when it leaves the fisheye out because it
   runs away at the edges; a standard model that folds back inside the picture
   counts as running away too, and no 3D point is made past the fold), shows a verdict with reasons and a before/after picture, and **Attach to …** gives
   the profile to the camera; *I already have a lens file…* takes a
   `.klens.json` or an Argus / DLTdv profile instead and skips to the last page.
   The wand wizard's Cameras page opens the same wizard per camera
   (**Calibrate…** / **Load file…**). The wand calibration then straightens
   that camera's points; with every camera profiled it takes their focal
   lengths from the checkerboards, with only some it refines the focal lengths
   from the wand (and, with *lens distortion* ticked, fits the distortion of the
   cameras without a profile).
   **3D → Calibrate → Calibrate Cameras with a ChArUco Board…** — one printed ChArUco
   board filmed by **every camera at once** gives each camera's lens (focal length,
   centre, distortion) **and** where the cameras are; or choose *Lenses only*, or *Camera
   positions only* with the lens profiles the cameras have. Set the offsets first (3D →
   Sync); move the board slowly through the animal's space, tilted, into each picture's
   corners. *Find the board* looks at 50 instants (Argus's choice; more finds more) and says
   per camera how many boards it saw and how many are good enough for its lens (15+ is good),
   and how many instants place the cameras (30+ is good); a fractional offset is handled by
   interpolating the corners between a camera's two frames. *Calibrate now* fits each lens
   on that camera's own boards (centre fitted, fisheye model offered), then solves the
   cameras with the board's **long edge as the wand** (its length = the square size typed ×
   the squares along it: measure it on the print as the hand check) and every other shared
   corner as an extra point, through the same solver as the wand. **Save for Argus…** writes
   `camera_profile.txt`, `paired_pts-xypts.csv` and `unpaired_pts-xypts.csv` as Argus's
   ChArUco script does (raw pixels, y up) to carry on in Argus Wand. The last button says
   what it does (*Use these lenses and this calibration* …); **one Ctrl+Z** takes back the
   lenses and the calibration together; the offsets are never changed here (no timing check
   or refine: they need tracked wand ends). On a synthetic three-camera rig with fractional
   offsets: focal lengths within 0.25 %, camera spacing within 0.4 %. The route is Argus's
   (Jackson et al. 2016, *Biology Open*), adapted with its authors' permission — please cite
   it.
   **3D → Calibrate → Calibrate Cameras with a Wand…** — calibrate inside the app, no
   MATLAB: track the two ends of a wand of known length (**Point ▾ → Ball marker**
   on each ball; the same landmark names in every camera), optionally a dropped
   ball for the vertical and an independent scale check, and the wizard solves
   the cameras (sparse bundle adjustment, the easyWand principle) and reports a
   plain-language verdict — good / usable / not good enough — with the reasons
   and what to change. GOOD needs every camera to keep at least 30 usable
   observations (and at least half of its own) and at most 5 % of all clicks
   rejected as outliers; *Find it automatically* for the focal length works when
   only some cameras have a lens profile; **Use this calibration** makes it the project's. It
   opens with one camera too, to review the wand tracking, and says a second
   camera is needed before it can calibrate.
   **Any of the cameras:** the wand page has a tick per camera (*Cameras to
   calibrate*); the cameras that share at least 10 wand frames with another are
   ticked, a camera where the wand was never clicked is unticked and says so,
   and any camera can be left out by hand. A camera left out is **not
   calibrated**: 3D (Reconstruct, Volume, the guides, the 3D view) runs on the
   calibrated cameras — two are enough — and each step names the cameras it
   left out. Track the wand in them later and calibrate again with them ticked.
   **Timing check:** before solving, every pair of ticked cameras is tested for
   a whole-frame sync mistake (the share of wand clicks that fit one epipolar
   geometry, with one camera's offset moved up to 30 frames each way). When the
   pairs agree that a camera is a whole frame or more off, the page says by how
   much and with what evidence, and offers **Apply these offsets and calibrate**
   or **Calibrate with the offsets as they are**. A camera off by a *fraction* of a
   frame is named (*"about +0.29"*), never rounded into a whole one, and a camera
   it cannot time gets the reason (too few shared frames, or no clear peak).
   **Offsets applied in the wizard wait for Finish:** the page says what the
   calibration is made at (old → new), the button reads *Use this calibration and
   the new offsets*, and only then do the offsets and the calibration go into the
   project together (one Ctrl+Z takes both back); Cancel leaves the project as it
   was. **Camera timing:** after every calibration the report checks the timing
   with the wand — each camera's wand ends as the OTHER cameras put them (median
   px, good / ok / poor: a camera whose offset is off stands out), wand length
   against wand speed, a fixed-calibration estimate (an under-estimate), and the
   start / middle / end of the recording (a drift or a dropped frame is said,
   never corrected). **Refine offsets with the wand** (optional) calibrates,
   estimates the offsets with that calibration fixed, calibrates again, … until
   nothing moves (at most 4 rounds), so the calibration it offers is made at
   exactly the offsets it suggests; it catches a camera a frame or two off too.
   A table gives each camera's offset now → refined, the other cameras'
   prediction now → refined and a verdict (good rows ticked); **Apply the ticked
   offsets** then pends them as above. The first ticked camera is the run's clock.
   **The 3D picture opens by itself** after each calibration (**Show in 3D**
   brings it back). It draws the
   calibration: each camera's pose pyramid and, for the cameras picked in
   **Fields of view ▾** (all of them from *Show in 3D*), its **field of view**
   (the picture's border, lens included, turned into rays, cut to the box
   around the 3D points or the wand: its sides filled faintly in the camera's
   colour where they cross the box, and the box walls it sees tinted; the
   legend says how much of the box each one sees), every wand position used as
   small dots, coloured good / ok / poor / rejected (hover: frame and error;
   zoom in to tell single positions apart), and the space seen by
   **at least N cameras** (translucent, drawn over the fields of view; counted by projecting a voxel grid through
   each camera, up to its far plane) with "the wand cloud lies x % inside it"
   and a verdict (≥ 90 % good, ≥ 70 % ok). Every layer has its own control;
   **Cameras ▾** picks the cameras whose pyramids are drawn and which are
   counted, **Fields of view ▾** whose field of view is drawn. **File → Export → Calibration…** writes
   a self-describing `.kcal.json` for your animal projects, a `_dltCoefs.csv`
   (MATLAB 1-based pixels) for DLTdv users and the report as text; when a
   camera has a lens correction the csv is for lens-corrected pixels and a
   `_dltCoefs_README.txt` says so.
   **File → Import → Calibration…** — a `.kcal.json`, or the 11-parameter DLT that
   DLTdv / easyWand / Argus write (`…dltCoefs.csv`, one column per camera), an
   `…easyWandData.mat`, a DLTdv8 `…dvProject.mat` (MATLAB v7.3 or v7), which
   also carries DLTdv's lens undistortion (the whole project, videos and clicks
   too: **File → Import → DLTdv Project…**) (DLTdv's own lens model — the GoPro
   fisheye or a camera profile's — is found again from the control points of the
   local-weighted-mean map stored in the file and used exactly; a lens made another
   way uses that map, approximately, and says so), or OpenCV-style cameras
   (a K matrix per camera plus R/t, as JSON or text; also an OpenCV `.yml` /
   `.yaml` / `.xml` / `.json` camera file). An import is one Ctrl+Z (the earlier
   calibration comes back); a DLTdv column of zeros (a video it did not calibrate)
   comes in as *not calibrated*. Map file columns to
   cameras (by picture size where the file records it) and state the pixel
   convention: a `dltCoefs.csv` or an easyWand file does not say, so the choice
   starts empty and OK waits for it (DLTdv8 / easyWand count from 1, y down —
   the first choice; a wrong one moves every 3D point by about a pixel with a
   normal-looking residual, so it is asked, never guessed); a `.kcal.json`, a
   DLTdv8 project or a K + R/t file states its own and the choice is locked.
   Inside Kinetrace every calibration is then kept 0-based, y down; the
   DLTdv / easyWand / MATLAB exports add the 1 back. A `dltCoefs.csv` records no picture sizes, so match its
   columns to your calibration software's camera order. Every camera can also be
   set to **not calibrated** (a file with fewer cameras than the project leaves
   the rest so); the exports then hold the calibrated cameras under their own
   names, and a `dltCoefs.csv` of such a calibration comes with a README saying
   which camera each column is.
7. **3D → Sync → Estimate Sub-frame Offsets…** — cameras that were not genlocked differ
   by a *fraction* of a frame; the fraction is found from the tracks themselves
   by minimising the triangulation residual (grid search, then a joint Powell
   refinement) and applied after you confirm. A card counts the tests and has a
   Cancel; when the landmarks do not move enough in the window to time anything,
   the verdict reads *flat: the landmarks do not move enough to time it* and it
   advises against applying. Each camera is judged on the landmarks it shares
   with the others (fewer than 30: at most *weak*). Each camera is searched over
   ±1 of its own frames, or ±its rate ratio (a 240 fps camera in a 120 fps rig:
   ±2, as far as motion sync can leave it). The search never scores an offset on
   fewer cells than it chose (it stops where a camera's data runs out), and its
   robust pass blames one camera for a bad cell only when that camera clearly is
   the one. Whole-frame alignment by eye or sync first, this afterwards. On the wand recording itself use **Refine offsets with
   the wand** instead: it calibrates again at every step.
8. **3D → Reconstruct 3D Landmarks** (Ctrl+3) — every landmark seen by ≥ 2
   cameras at an instant is triangulated (linear DLT), with DLTdv's residual
   `sqrt(Σe² / (2n−3))` per position. Tracks are interpolated at the fractional
   local frame of each camera. **With a calibration the 3D result keeps itself
   up to date**: a click, a move, Delete, a rename, Ctrl+Z or the end of a
   tracking run recomputes only the frames that changed (the same numbers Ctrl+3
   gives, bit for bit); new offsets, a new calibration or a camera added,
   removed or reordered recompute it all. An imported 3D result is left alone
   until Ctrl+3, which still recomputes everything with its verdict. At
   fractional offsets an instant reads each camera's two neighbouring frames, so
   one lone click gives no 3D point there: click the next frame too. The **3D
   view** (**3D → Show 3D View**, Ctrl+5) opens and follows the playhead (a
   mirrored easyWand / DLTdv world is drawn as the room looks, and its top line says
   so): one
   soft colour per landmark, a yellow / red ring for an ok / poor point, a
   **Grid** box on round ticks around the whole result (floor and back walls
   that swap as you orbit, numbered in the calibration's unit), a **Trail**
   (±1 s fading, or the whole path), a **Light background** for papers
   (remembered) and **Save picture…** (PNG at twice the window's resolution).
   During a tracking run it shows the tracked points in 3D as they are tracked
   (the run's landmarks, triangulated by the same code as the saved result, up
   to 10 times a second, fewer on a big rig so it takes at most 15 % of the window's time, the trail showing the
   last second; the saved result is updated when the run ends). A
   landmark with no 3D position on screen is named in the top line (its reason in
   the line's tooltip and in the legend: only one camera has it here; or a camera has only one of the two
   frames a fractional instant needs; or the 3D result is still being updated, or imported). **Rays ▾** (a tick per landmark, All / None, Follow the main window's selection) draws a
   line from every camera that made a 3D point to it, as Qualisys and other
   motion-capture software do, coloured by that camera's own reprojection error
   against the residual bands (green / yellow / red), tagged with the camera's
   number (C7). A **legend** in the space beside the picture lists the cameras
   (colour, number, full name, ray error) and the landmarks (colour, name, how
   many cameras and the verdict, or why there is no 3D here); on the picture
   only the landmark names, camera numbers and grid numbers stay. A click on a
   dot or a legend row turns that landmark's rays on / off. **Fields of view ▾** picks
   the cameras whose field of view is drawn (none at first), each cut to the
   box around the 3D points (with a calibration it also has the wand
   calibration layers: a click on a wand end jumps to its frame; after a reopen
   the wand is rebuilt from its two landmarks - without them, the cameras and the space they cover only), and a verdict comes with the numbers (GOOD /
   USABLE, with care / NOT TRUSTWORTHY, the worst landmark named). Where one
   camera disagrees with the others, a magenta band marks the stretch on that
   camera's timeline lanes. **Epipolar guides** (switched on whenever a
   calibration is loaded or made; View → Epipolar guides from the other cameras)
   draw, in every camera on screen, the line the selected landmark must lie on
   given where the other cameras see it — place a point in camera 1 and camera 2
   shows its line at once. Each line is computed exactly and runs to the
   picture's edges (or ends at the vanishing point / the other camera when that
   is in the picture; dotted where a lens model is only guessing). Once **two
   cameras** have the landmark, each of them shows its **3D rmse** beside it (the
   reconstruction residual in px, DLTdv's definition: green good, yellow usable,
   red poor; also in the status bar) and the lines turn faint in every camera.
   With only two cameras the 3D rmse never reads better than yellow ("ok"): an
   error along the line joining the two views is invisible to two cameras.
   Once **two other** cameras have it, a **◇** shows where they put it: **A**, or a click on the ◇, places it exactly there; in a camera that
   already has it, the ◇ says how many px apart the placements are; no ◇ when
   those cameras disagree or see it along one line (the label says why).
   **Alt+click** draws where any spot can be in the other cameras, editing
   nothing (Esc clears it); a plain click with nothing selected places nothing
   and says so. A camera added after calibrating gets no guides; the calibrated
   ones keep theirs. Right-click a landmark → **Snap to
   the other cameras' rays here** puts it there (one undo step); **3D →
   Re-track Disagreeing Stretches…** does that at the start of every magenta
   stretch, re-tracks it, reconstructs again and asks Keep / Undo with a
   before / after verdict (X or Space stops the whole queue).
9. **3D → Carve Volume at This Frame** (Ctrl+4) — the **visual hull**: the space
   every camera's silhouette agrees on, carved on a voxel grid, meshed (marching
   tetrahedra on the signed distance), with its volume in the caption. It needs
   the animal segmented in at least **three** cameras at that instant (two
   silhouettes carve a long sliver, not the animal, and the app says so). A
   camera that frames the whole animal also votes against the space outside its
   picture, so a tightly framed camera no longer leaves a two-camera sliver;
   where a camera cuts the animal at its picture edge it cannot, and the app
   warns (*Volume partly checked by two cameras only*) when more than about a
   tenth of the volume was checked by fewer than three cameras.
   **File → Export → Mesh of This Frame…** writes OBJ/PLY. **3D → Set World Axes…** (needs a 3D
   result) lets you choose the world yourself: pick the landmark for the origin,
   one that +X points toward and one that +Y points toward, either at the frame
   on screen or as each landmark's median position over the whole result (for
   markers that do not move); +Y is made perpendicular to X and +Z follows the
   right-hand rule, which also gives a mirrored (left-handed) easyWand / DLTdv
   world a proper right-handed one. The calibration and the 3D result are
   re-expressed in that frame; the pictures and every camera's pixels are
   unchanged. The 3D view draws the chosen world (its **World axes** tick):
   arrows along +X, +Y, +Z from the origin and the three landmarks named
   "origin", "+X", "+Y"; the choice is saved with the project. A volume carved earlier is cleared (carve again), and the
   calibration and 3D points should be exported again. **Ctrl+E → 3D landmarks**
   writes the xyz CSV + residual sidecar, **Ctrl+E → 3D kinematics** smoothed
   velocities and accelerations. Exported 3D points are always in the same world as exported cameras
   (DLTdv xyzpts with the dltCoefs.csv: the calibration's own world). A camera's own
   error cannot always name the camera that is wrong: a camera that alone pins a
   direction (two cameras side by side, one from the side) absorbs its own slip. A
   DLTdv xyzpts file keeps frames with no 3D position as empty frames, so later
   frames stay on their own rows. Calibration, offsets and 3D live in the
   project. Most 3D entries stay clickable with one camera or no calibration
   yet, and say what is still missing.

You can start tracking from **any frame of interest** — tracking always begins
at the frame you are looking at. Points that have no position at that frame
are skipped (their existing tracks are kept untouched).

**ROI zoom** (the **ROI** toggle in the control bar, on by default): when your points sit in a small part of a
high-resolution frame — say three balls on a stick somewhere in a 4K shot —
the tracker automatically works inside a crop around them, so the model sees
the objects with several times more detail. It engages only when it clearly
helps and follows the points by transparently re-seeding when they near the
crop edge. The re-seed starts from a recent frame on which every point is in
view, so a point hidden at that moment is never re-learned from whatever covers
it; one hidden too long stops the run with a message (Auto-pause off: its track
ends there and is named at the end). With CoTracker3 the crop has the model's own picture shape (4:3)
wherever the picture leaves room for it, so a long animal is not squashed on
its way into the model.

**Appearance lock:** right-click a point — either its marker on the video or
its entry in the LAYERS panel — and choose **"Lock to seed appearance"**. For
a distinct, rigid feature this snaps the track back when the point's original
appearance is found **more than about 1 px** from the track, catching slow drift;
where the two agree the tracker's own, more precise position is kept. Off by default
because it changes the plain "track the placed location" semantics. It
applies to **plain points only**: a circled region doesn't need it (its
center is already stabilized by the member fit), so the menu shows it
grayed out there.

### Checking a lens calibration

A calibration is a number you cannot eyeball, so the lens wizard shows its
evidence (`boardreview.py`). After the scan you get **every board it found, in
a scrollable gallery**: the detected corners, the first row drawn as a line
with corner 0 ringed (so a flipped or rotated detection is obvious), the
board's own X/Y/Z axes from `solvePnP`, and that view's reprojection error
colour-coded. **Click a board** to open the full-resolution frame and drag a
corner onto where it belongs — the drop is `cornerSubPix`-refined, so a rough
drag still lands sub-pixel. **Tick or untick any image** to choose what the fit
uses, with *Best spread* / *All* / *None* / *Drop the worst* as shortcuts (*All* fits every
ticked board). A board that reads **poor: corners merged** had two neighbouring corners
found on one spot (squares only a few pixels wide, near a fisheye picture's edge, are
smaller than the corner search): its corners are several pixels wrong, so *Best spread*
and *Drop the worst* always leave it out, while *All* or your own tick still use it; the
tooltip names the two corners. The board size is locked while the scan runs, holding the board
still counts as one pose (distinct poses are what make a view count), the lens
verdicts' pixel limits use the picture's longer side (a portrait video is judged
like a landscape one), and the printable board saves into folders with accented
names.
After unticking a board or moving a corner, press **Fit the lens from the
ticked boards**: *Next* waits for that refit, so the profile you attach is the
one fitted from what you see. The last page's coverage map lights the boards
the fit actually used.

The automatic choice (`lens.auto_select`) runs twice: a diverse spread over the
picture, near and far, tilted and square-on (a fit from one pose is degenerate
however many frames it has), then a provisional fit and the removal of views
that reproject worse than 3× the median — unless that would leave too few. It
returns the reason in words, and the page shows it.

---

[← Segments, silhouettes & skeletons](Segments-Silhouettes-and-Skeletons) &nbsp;|&nbsp; [Home](Home) &nbsp;|&nbsp; [Human bodies →](Human-Bodies)
