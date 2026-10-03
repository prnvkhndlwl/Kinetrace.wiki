**In one sentence:** get the folder, double-click the launcher, wait once. The
launcher sets up everything **inside the folder**, asks no questions, needs no
Python or other software installed beforehand, and tells you at the end what
your computer can run.

**What you need**

| | Windows 10 / 11 | Ubuntu 22.04 or newer | macOS 14 or newer |
|---|---|---|---|
| Computer | 64-bit PC (Intel / AMD) | 64-bit PC (x86-64 or ARM) | a Mac with **Apple Silicon** (M1 or later); Intel Macs are not supported by PyTorch any more |
| Software | nothing — the launcher fetches a private Python if the PC has none | nothing — the same (a few system libraries for the window are installed by `apt` if missing; that step asks for your password) | nothing — the same |
| Graphics | an NVIDIA GPU (driver 580 or newer) is used automatically; without one, the CPU | the same | the Mac's own GPU (Metal) |
| Memory | 16 GB recommended (8 GB works; 4K videos are slower) | the same | the same |
| Disk | about 5 GB for the environment, plus the models you use | the same | about 3 GB, plus models |
| Internet | for the first run and the first use of each model; afterwards only to update, when you ask | the same | the same |

**Get the code** with GitHub's *Code → Download ZIP* (unzip it anywhere you
like — Documents, the Desktop, an external drive) or `git clone <this
repository's URL>`.

**Start it**

- **Windows:** double-click `run.bat`. (If Windows shows *"Windows protected your
  PC"*, click *More info → Run anyway*; it is a plain script you can open in
  Notepad.)
- **macOS:** double-click `Kinetrace.command`. The first time, macOS may say it
  *cannot be opened because it is from an unidentified developer*: right-click
  (or Control-click) the file, choose **Open**, and confirm once. (Or, in
  Terminal, `./run.sh` in the folder.)
- **Ubuntu:** open a terminal in the folder and run `./run.sh` (or double-click
  `run.sh` in the file manager and choose *Run in Terminal*). If the window's
  system libraries are missing, the launcher installs them with `apt` — the one
  step that asks for your password (when it cannot ask, the installer prints the
  exact `sudo apt-get install …` line instead).

**What the first run does** (once; later launches start in seconds):

1. Looks for a usable Python 3.10 – 3.14 on the computer (one that can make a
   virtual environment: Ubuntu's own `python3` often lacks `venv`, and then
   counts as none). If there is none — the normal case on a fresh Windows PC or
   Mac — it downloads a private copy
   (15–30 MB) into `.venv/base` inside the folder. Nothing is installed into
   the operating system.
2. Creates the private environment `.venv` and installs the packages into it:
   up to about 4 GB, mostly PyTorch. `install.py` picks the PyTorch build for
   the machine: the CUDA 13 build when an NVIDIA GPU is present, the CPU build
   on a PC without one, the Metal build on a Mac.
3. Fetches the code of AllTracker, the default point model, at a pinned
   commit, and uses it only when its checksum is the expected one (its 66 MB
   checkpoint downloads on the first Track). The installer numbers its steps
   ("Step 2 of 4: PyTorch …") and says how big each one is.
4. Checks that everything imports and prints the **system check**: what was
   found (graphics card, memory, PyTorch build) and, feature by feature, what
   runs on this computer, what runs slower, and what is switched off.

If the download is interrupted, start the launcher again: what is already
installed is kept and it goes on from there (a package cut off half-way
downloads again). If it fails twice, send the last lines of the window with
your question.

**Without a GPU** everything works; the models are several times slower (a 4K
video takes hours rather than minutes) and **SAM 3D Body is switched off**,
because Meta's code runs only on an NVIDIA card — the Body dialog greys it out
and says so; the 2D model (ViTPose) is offered instead. For silhouettes, SAM 2.1
base+ is the practical choice on a CPU. AllTracker works on a smaller picture on
computers with little memory (the system check says which size). **The GPU is used whenever it is faster.** The first start times a small
workload shaped like the models' inner loops on the GPU and on the CPU (a few
seconds, remembered in `models/device_benchmark.json`), and the faster one does
the work — on a normal machine the GPU wins by a wide margin, and a GPU that
cannot run the workload (a broken driver) is simply not used (and tried again at
the next start — there is no file to delete). The status bar
shows a coloured badge: green **● GPU** with the card's name, or amber **● CPU**
(with "(… available)" when a GPU exists but lost the comparison). Hover over
it for the measured times and what runs slower or is off here; while tracking,
the speed readout also starts with GPU or CPU. **Help → System Check…** has the
full report (with a **Copy** button for support requests). The same report
prints from a terminal with `run.bat --check` / `./run.sh --check`, which also
installs first if needed and never opens a window.

**When something goes wrong**, Kinetrace writes it down: every error (with
where in the program it happened and what you were doing), Qt's own warnings,
and — when the program dies of a native crash — the stack of every thread, go
to `kinetrace.log` and `kinetrace-crash.log` in the `logs/` folder inside the
Kinetrace folder (the per-user data folder when the Kinetrace folder is
read-only). A red notice says so on screen (at most once every ten seconds).
**Help → Error Report…** shows the recent errors plus the System Check, with
**Copy** for a bug report and **Open the log folder** to attach the files (two
Kinetrace windows open at once share the log safely); a
session marked "did NOT end normally" is one that closed by itself. Nothing is
ever sent anywhere.

**Models** are downloaded the first time a feature needs them, into `models/`
inside the folder: the AllTracker point model (66 MB on the first Track),
CoTracker3 (~100 MB + its code, only if you switch to it), SAM 2.1 for
silhouettes (~620 MB), ViTPose + RT-DETR for human poses (~500 MB). A window
shows what is downloading, how far it has got and about how long is left, with
**Cancel** (the next try carries on); a connection cut half way resumes where it
stopped, a stalled connection gives up after 30 s with a sentence instead of
hanging, and a full disk is reported as a full disk. **Every download is pinned and checked**:
each file is the one of a fixed upstream version (a commit), its checksum is
compared before use, and a file that differs is deleted, never run; model
weights are read as plain numbers (`weights_only`), never as code. Once a model
is in `models/`, loading it asks nothing of the internet. An internet
connection is needed only for these first downloads.

### Optional models that need Meta's permission (SAM 3, SAM 3D Body)

Neither is needed to track animals: without them Kinetrace uses SAM 2.1 for
outlines and ViTPose for human joints. Meta releases them only on request, so
they cannot be fetched automatically.

**SAM 3** (best outlines, 3.4 GB):

1. With a free Hugging Face account, open `huggingface.co/facebook/sam3` and
   request access; wait until it is granted.
2. Hugging Face *Settings → Access Tokens → Create new token*, type **Read**.
3. In Kinetrace: **Ctrl+,** (Settings) → paste the token → **Save token**
   (stored in `models/hf/token`, sent only to Hugging Face).
4. **Segment ▾ → SAM 3**: the first outline downloads it, then it works offline.

Or put a full download of the repository in the folder yourself:
`hf download facebook/sam3 --local-dir models/sam3` — a copy in `models/sam3/`
is used first and makes SAM 3 the default (no token kept in the program).

**SAM 3D Body** (3D human joints, NVIDIA GPU only): request access at
`huggingface.co/facebook/sam-3d-body-dinov3`, then
`hf download facebook/sam-3d-body-dinov3 --local-dir models/sam-3d-body-dinov3`
(it must contain `model.ckpt` and `assets/mhr_model.pt`), and clone
`github.com/facebookresearch/sam-3d-body` into `models/sam-3d-body/`. Its Python
dependencies are already installed. See [Human bodies](Human-Bodies).

The Segment ▾ menu and the Body dialog say for each model whether it is ready,
needs downloading, or still needs access or a token.

**Everything stays in the folder:** nothing is installed into the operating
system, the folder can be moved or renamed (the launcher re-links its private
Python), and deleting the folder removes Kinetrace completely. Kinetrace sends
no usage data anywhere (Hugging Face telemetry is switched off); the only
network traffic is the downloads above and, when you ask for it, the update
check below.

**Updating.** *Help → Check for Updates…* asks GitHub for the newest published
version (one request; nothing about you or your computer is sent, and nothing
is checked unless you ask), shows what is new, and **Update now** installs it:

- a folder from *Download ZIP*: the release is downloaded into `update/`,
  checked, and only the files that changed are replaced. `.venv/`, `models/`,
  `recovery/`, `logs/`, `skeletons/` and any footage are never touched; files
  an older version had and the new one dropped are removed (the list of
  installed files is kept in `.kinetrace-release.json`);
- a `git clone`: moved forward to the release tag with git (refused, with the
  reason, if you changed one of Kinetrace's own files).

A download cut off by a lost connection resumes where it stopped, and a full
disk is reported as a full disk.

**Restart now** closes Kinetrace the usual way (Save / Discard / Cancel for
unsaved work) and starts the new version through the launcher. If the new
version needs another package, that start installs it first. When the app will
not start, update it with the app closed: double-click `update.bat` (Windows)
or `Update.command` (macOS), or run `bash update.sh` (`--check` only looks).

A new version is published by changing `APP_VERSION` in
`kinetrace/__init__.py` and pushing it to main: the *Release* workflow
(`.github/workflows/release.yml`) tags that commit `vX.Y.Z` and publishes a
GitHub Release with notes written from the commits. Pushes that leave the
version alone are not offered to anyone.

**Choices for experts** (environment variables, set before the first run or
before starting):

| Variable | Effect |
|---|---|
| `KINETRACE_TORCH=cuda` / `cpu` / `mps` | which PyTorch build `install.py` installs (e.g. the CPU build on a PC whose NVIDIA driver is too old for CUDA 13) |
| `KINETRACE_DEVICE=cuda` / `mps` / `cpu` | which device the models run on at start (e.g. the CPU on a GPU machine, to test or to work around a driver problem) |
| `KINETRACE_BOOTSTRAP_PYTHON=1` | the launcher ignores every Python on the computer and fetches its private copy (a broken system Python) |
| `KINETRACE_ALLTRACKER_MAX_DIM=N` | AllTracker's working picture size (default 1024 on CUDA; memory-dependent elsewhere) |
| `KINETRACE_DECODE`, `KINETRACE_CACHE_GB`, `KINETRACE_FFMPEG`, `KINETRACE_RECOVERY_DIR` | the video decoder backend, the frame-cache budget, an ffmpeg to use, where unsaved-work copies go |
| `KINETRACE_UPDATE_API` | where Help → Check for Updates asks (the tests point it at a local server) |

To install by hand (for example on a machine without the launchers): make a
virtual environment with Python 3.10 – 3.14, then run `python install.py`
inside it; `python install.py --force` really reinstalls the packages (even when
everything already imports).

---

[← Home](Home) &nbsp;|&nbsp; [Workflow: track an animal →](Workflow)
