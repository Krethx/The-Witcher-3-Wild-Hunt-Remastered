# The Witcher 3: Wild Hunt — Remastered (Nintendo Switch 2 Edition)

Native macOS (Apple Silicon) port overlay, NVN/Metal fixes, and runtime configuration profiles built on top of `nxnative`.

![The Witcher 3: Wild Hunt — Remastered running natively on Apple Silicon with macOS Game Mode and Metal 4](assets/Preview.png)

> **Disclaimer:** This repository contains **zero game assets**, ROM dumps, RomFS/ExeFS files, compiled game shaders, or copyrighted materials. You must supply your own legally obtained copy of *The Witcher 3: Wild Hunt — Nintendo Switch 2 Edition* (`040012F028BC2000`) and an upstream `nxnative` source tree to build the application. Pre-built installer DMG releases are distributed separately under **GitHub Releases**.


### Latest Release Highlights (`v1.3.0`)
- **New High-Resolution App Icon:** Updated both the offline Installer app and generated macOS game bundle with a new `AppIcon.icns`.
- **Shader Translation Fix (`discard_late`):** Integrated the latest upstream `dmsh_rewrite` and `dmsh_build` fixes.
- **3× Larger PSO Prewarm Manifest:** Updated `pso_manifest.tsv.gz` (~118 KB, 3,081 prewarm rows / 1,590 unique pipelines) to reduce in-game stutter.
- **Smarter Quick Updates:** Added `.w3_build_stamp` tracking to skip redundant work when already up to date, plus automatic `pso_manifest.tsv.gz` sync.

## Repository Structure

    The-Witcher-3-Wild-Hunt-Remastered/
    ├── assets/
    │   ├── Preview.png                  # Native macOS in-game preview
    │   └── Installer.png                # Offline GUI Installer preview
    ├── nxnative-overlay/                # Witcher 3 nxnative source overlay
    │   └── dm/
    │       ├── games/040012F028BC2000/  # Title profile & patches.py
    │       ├── gfx/nvn/                 # hle_nvn.c, nvn_mtl.m, nvn_owner.h
    │       └── mac/                     # launcher.c, pack_app.py
    └── profiles/
        ├── env.txt                      # Optimized 60 FPS (M4 Pro)
        ├── env.default.txt              # Universal Apple Silicon default
        └── launcher.json                # Unlocked GUI & Metal HUD defaults

## Pre-Built Offline GUI Installer (GitHub Releases)

For users who prefer not to assemble the overlay manually from source, a standalone macOS GUI installer is distributed separately as a `.dmg` under **GitHub Releases**.

![The Witcher 3 - Nintendo Switch 2 Edition Offline GUI Installer](assets/Installer.png?v=120)

### Key Features
* **100% Self-Contained & Offline:** Bundles its own `arm64` runtime (`Python 3.14.11`, `capstone 5.0.7`, and `zstd`) with zero external dependencies — **no Homebrew, no internet connection, and no administrator password required**.
* **Automatic Prerequisite Verification:** Built-in **Check Requirements** verifies Apple Silicon (`arm64`), bundled runtimes, and the **Apple Xcode / Metal Toolchain** before starting a build.
* **Selectable Performance Profiles:** Choose directly between **Universal Mac Default + Unlocked GUI (Any Apple Silicon Mac)** and **Optimized 60 FPS + Unlocked GUI (M4 Pro tuned, Aniso 16x)**.
* **Flexible Build Actions:** Supports full unpack & repackage (**Force Full Rebuild**) as well as fast profile/mode updates, with live progress tracking, build logs, and an **Open Output Folder** shortcut.

### Prerequisites (Apple Xcode & Metal Toolchain)
The installer bundles its own Python, `capstone`, and `zstd` runtimes, so only Apple's shader compiler (`metal` / `metallib`) is required on the host Mac:
* **Full Xcode Required (Not Standalone CLT):** Install **Xcode** from the Mac App Store — the standalone *Command Line Tools* package (`xcode-select --install`) does **not** include the Metal shader compiler. Open Xcode once after installation (or run `sudo xcodebuild -runFirstLaunch`) to accept the license.
* **Download the Metal Toolchain:** In newer Xcode releases, the Metal compiler is an optional component. Install it via **Xcode → Settings → Components → Metal Toolchain**, or run:
  `xcodebuild -downloadComponent MetalToolchain`
* **Switch Active Developer Directory (If CLT Was Installed Previously):** If **Check Requirements** still reports the Metal Toolchain as missing after installing Xcode, switch `xcode-select` to the full Xcode app:
  `sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer`

### Quick Usage
1. Download the latest `.dmg` from **GitHub Releases** and launch the Installer app.
2. Click **Check Requirements** to confirm the Apple Xcode / Metal Toolchain is detected.
3. Select your legally obtained **`.nup` container file** directly or an **extracted Game Folder** (`base/` / `exefs/` & `romfs/`), choose your desired **Output Folder**, then pick your **Profile Mode** and **Action**.
4. Click **Install / Build** to generate the native macOS `.app` bundle completely offline.

## Development Challenges

Bringing REDengine 3 from Nintendo Switch 2's NVN2 graphics stack to Apple Silicon and Metal involved solving several low-level stability, rendering, and scheduling hurdles:

* **Early New Game GPU Crashes:** Initial bring-up triggered hard Metal GPU crashes right after the opening intro when transitioning into the first real-time 3D scene (the Geralt & Yennefer opening sequence — often right as the music began). Stabilizing the NVN-to-Metal translation layer in `hle_nvn.c` and `nvn_mtl.m` was necessary before gameplay could even start reliably.
* **Broken Indoor Lighting, Black Character Skin & Foliage Artifacts:** Once gameplay booted, indoor scenes suffered from 16×16 tile flicker and pitch-black character skin/faces (Geralt & Yennefer) due to a 32-byte (`0x20`) constant-buffer layout mismatch (`reg13`), while alpha-tested foliage rendered as black squares. Disabling the `align_tiled_lighting` patch in `patches.py` restored the native `0xe050` upload across all 2,231 lighting, skin, and hair shaders at once, and `discard_fragment()` shader fixes restored clean foliage.
* **16-Frame Texture Thrashing & Shader Stutters:** Even after crashes were resolved, recurring micro-stutters appeared every ~16 frames as evicted textures were continuously re-uploaded. Expanding the ghost-cache limits (`NGHOST = 4096`, `GHOST_IDLE = 120`), tuning NVN submission merging, and selectively compiling hot shaders with `-O2` eliminated these pipeline bubbles.
* **Sparse Virtual Pool GPU Stalls (Locked 60 FPS Breakthrough):** During open-world and village traversal, REDengine 3's texture streaming repeatedly overwrote sparse virtual pool pages without unmapping them. Because those pages remained flagged as live, `vpool_overwrites()` in `hle_nvn.c` forced thousands of synchronous `mtl_finish()` (`QueueFinish`) GPU drains (2.5–7.3 ms each), stalling the pipeline even though textures were already copied into dedicated `MTLTexture` objects. Adding `DM_NVN_SPARSE_NOWAIT=1` to skip these redundant GPU drains eliminated the mid-frame stalls and unlocked locked 60 FPS performance.
* **macOS Game Mode GPU Throttling:** Turning on macOS Game Mode initially caused CLPC to throttle the GPU down to 338 MHz because `gamepolicyd` tracked only the idle background launcher rather than the active renderer. Wrapping `dmhost` in a nested `Contents/Helpers/dmhost.app` bundle with proper LaunchServices registration and `DM_GPU_KEEP=sustain` unlocked full native Game Mode clocks and steady 60 FPS pacing.

## Development Footage

Work-in-progress test captures (`DevBeta` series) recorded throughout the bring-up, rendering fixes, and 60 FPS optimization process are archived in a YouTube playlist:

- **[The Witcher 3: Wild Hunt — Remastered (macOS Native Port) – Development Playlist](https://www.youtube.com/playlist?list=PLHpJW9stIjTw)**

## How to Build From Source

> **Upstream Compatibility Note:** The `nxnative-overlay/` files are based on the **December 7, 2026** `nxnative` source tree. Because the overlay replaces full source files (`hle_nvn.c`, `nvn_mtl.m`, `nvn_owner.h`, `launcher.c`, `pack_app.py`), newer upstream `nxnative` revisions may require manually merging these changes if internal headers or APIs have changed. For a guaranteed zero-dependency build unaffected by upstream changes, use the pre-built offline GUI Installer `.dmg` under **GitHub Releases**.

1. Obtain upstream `nxnative` and install its macOS/Xcode build prerequisites.
2. Copy the overlay into your `nxnative` directory: `cp -R nxnative-overlay/dm/* /path/to/nxnative/dm/`
3. Build `dmhost` and package your own legal game dump (`040012F028BC2000`) using `nxnative`'s workflow.
4. Copy `profiles/env.txt` (M4 Pro 60 FPS) or `profiles/env.default.txt` (Universal Apple Silicon default) to `~/Library/Application Support/nxnative/040012F028BC2000/env.txt`.
5. Register both `.app` and `Contents/Helpers/dmhost.app` with `lsregister -f` (both user and `sudo`) for native macOS Game Mode.
