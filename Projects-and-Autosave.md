- **One file holds everything: `name.kinetrace`.** **File → Save Project**
  (Ctrl+S) writes every camera with its tracks, points, silhouette, events and
  notes, the offsets, the calibration, lens profiles, 3D results and body poses —
  and exactly how you left the program: frame, zoom, timeline zoom, the side
  panel, the camera you were in and every toggle. **Open Project**
  (Ctrl+Shift+O) puts you back exactly there.
- **The project file changes only when you save.** Each save keeps the one
  before it as `name.kinetrace.bak`; rename it to `.kinetrace` to go back.
- **Unsaved work is kept safe every 30 s** (also during tracking and at exit) in
  a recovery copy in the `recovery` folder inside the Kinetrace folder — never in
  your project. If the app or the machine dies, you lose at most 30 seconds:
  reopening the project (or, if it was never saved, the video) offers the
  unsaved work. At start-up a notice says when unsaved work is waiting:
  click it (or **File → Recover Unsaved Work…**) for the list.
- The recovery copy is found by the project itself, so **moving or renaming the
  project file does not lose it**. Unsaved work from another copy of the same
  project opens as a separate, unsaved copy — two versions are never mixed.
  Work you decline is moved to `recovery/declined`, work that cannot be read to
  `recovery/damaged`; nothing is deleted automatically. When the Kinetrace folder
  is read-only, recovery copies go to your user folder
  (`%LOCALAPPDATA%\Kinetrace\recovery`, `~/Library/Application Support/Kinetrace/recovery`,
  `~/.local/share/kinetrace/recovery`) and the app says so once.
- **Closing with unsaved changes** asks Save / Discard / Cancel. Moving through
  the video, zooming and toggles are not changes to save: the project reopens
  where you left it anyway.
- **Keep the project and its videos together** (same folders relative to each
  other) and the project opens anywhere, on Windows, Linux or macOS. Otherwise
  the app asks you to locate each video that moved.
- **Readable without Kinetrace:** a `.kinetrace` file is a standard zip. Inside:
  `tracks.csv` per camera (`frame,point,x,y,confidence,visible,hand_placed,hidden,radius`,
  one row per tracked frame and point, pixel centres counted from 0),
  `points.csv`, `events.csv`, `notes.csv`, JSON for the cameras, calibration and
  state, and NumPy `.npy` arrays for silhouettes and body poses.
- A Save that fails says so, writes nothing and leaves the previous save as it
  was; your work stays in the program and in its recovery copy — use **File →
  Save Project As…** to save somewhere else.

---

[← Working with other programs](Working-with-Other-Programs) &nbsp;|&nbsp; [Home](Home) &nbsp;|&nbsp; [Keyboard & mouse →](Keyboard-and-Mouse)
