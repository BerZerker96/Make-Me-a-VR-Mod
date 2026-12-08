<p align="center">

<img width="1493" height="640" alt="1796717052241" src="https://github.com/user-attachments/assets/46d4e0b9-69f9-477f-bdc4-b56c9c804f38" />

</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-docs%20only-6c5ce7" alt="docs only">
  <img src="https://img.shields.io/badge/reference%20mod-0.7.75-8e44ad" alt="reference mod 0.7.75">
  <img src="https://img.shields.io/badge/OpenXR-any%20headset-555" alt="OpenXR">
  <img src="https://img.shields.io/badge/API-D3D12%20%7C%20D3D11-2d3436" alt="D3D12 | D3D11">
</p>

<p align="center"><b>How to turn a flat PC game into a full-rate VR game - written down, measured, and ready to hand to an AI.</b></p>

---

## 📚 What is in this repo

This is the **documentation** of a VR mod framework, released on its own: the **XrBridge** OpenXR host, the **vrkit**
VR panel and the **dxgi proxy** loader, with a reference mod (0.7.75) behind every rule. It explains, with real code
and real measurements, how a flat PC game goes into a headset: stereo 3D, head tracking, the VR panel, the fixes, and
**Stereo Rebuild** - one eye drawn by the game, the other rebuilt from its picture and depth, so both eyes are new every
frame at the game's full frame rate.

Everything is built around **one main guide**. The other PDFs are the deep dives on one part each.

---

## 📕 The main guide - `VR_Mod_Framework_Guide.pdf`

> **Start here.** About 450 pages, eight documents in one, nothing removed. It opens with the **current state**: the
> requirements, the rules in force, the features and the known issues of the reference mod.

| Part | What it covers |
|---|---|
| 🏗️ **1 · The framework guide** | Building a full VR mod: reading the exe, eye-size rendering, head tracking, projection, the stereo methods, first person, HUD / UI, the VR panel, foveated rendering, frame pacing |
| 🎯 **2 · Head aim** | Aiming with the head: how it works, settings, problems and fixes |
| 📈 **3 · VR Performance Manual** | Where a VR frame's time goes, triage, measuring, the cost of each stereo method, pacing, runtimes |
| ⚡ **4 · Stereo Rebuild in a sister mod** | Inputs, the two passes, how its frame rate was fixed, infill, sharpening, log checks |
| 🩹 **5 · Fixes and culling** | Reported issues and their fixes by release, culling for wide headsets |
| ⚠️ **6 · Warnings and fixes** | Every warning and fix as a rule, by area, with the checklist for a new mod |
| 🎞️ **7 · Frame generation and motion smoothing** | They never halve the game: detection, adaptive levels, fixes, settings, logs |
| 🧪 **8 · Upscalers and TAA** | Why 3D modes break temporal AA, and the fixes: per-eye histories, motion per eye, grids |

---

## 🧩 The parts - one PDF per topic

Each PDF below goes deeper into one part of the main guide, with the newest work first.

<details open>
<summary><b>📘 <code>Stereo_Rebuild_v2.pdf</code> - Stereo Rebuild, the complete book</b> (~290 pages)</summary>

<br>How to build Stereo Rebuild into any mod: the method, the upgrades release by release, temporal stability, infill
noise, upscalers and the TAA fix, and Invisible Infill in full. **Read it for:** adding Stereo Rebuild to a mod.
</details>

<details open>
<summary><b>🫥 <code>Invisible_Infill.pdf</code> - the current Stereo Rebuild</b> (~50 pages)</summary>

<br>Opens with an **upgrade path**: 21 steps that take an older "recon" / Stereo Rebuild to the current version, each with
its code and the log line that proves it. Then the infill math, holes, seams, adaptive infill, upscalers, close and thin
objects, stress tests, and a 24-item checklist. **Read it for:** upgrading, or the newest rules and fixes.
</details>

<details>
<summary><b>🧪 <code>Upscalers_and_TAA_Fixes.pdf</code></b> (~20 pages)</summary>

<br>TAA off + FXAA, DLSS / FSR / XeSS per eye, the infill under anti-aliasing, what to apply per 3D mode, the Fixes group
in the VR panel. **Read it for:** anti-aliasing and upscaler problems.
</details>

<details>
<summary><b>🧱 <code>VR_Compatibility_and_Fixes.pdf</code></b> (~60 pages)</summary>

<br>Fixes from the sister mods: culling, UI, shadows, cutscenes, headsets, runtimes, displays and the HUD.
**Read it for:** a game that breaks in VR.
</details>

<details>
<summary><b>🚀 <code>Framework_Boost.pdf</code></b> (~115 pages)</summary>

<br>The improvements, one by one, with what each costs and saves. **Read it for:** performance work.
</details>

<details>
<summary><b>🎞️ <code>Frame_Generation_Compatibility.pdf</code></b> (10 pages)</summary>

<br>How frame-generation layers work, why they halved the frame rate, the fix, settings and log checks.
**Read it for:** frame generation or motion smoothing problems.
</details>

<details>
<summary><b>🗄️ <code>Stereo_Rebuild.pdf</code> - the original Stereo Rebuild note</b> (~85 pages)</summary>

<br>The 3D mode as it was first written up, kept for history. The two Stereo Rebuild PDFs above replace it.
</details>

| Folder in the docs zip | Files |
|---|---|
| `1 Stereo Rebuild v2` | `Stereo_Rebuild_v2.pdf` |
| `2 Framework` | `Invisible_Infill.pdf`, `Upscalers_and_TAA_Fixes.pdf`, `VR_Compatibility_and_Fixes.pdf`, `Framework_Boost.pdf`, `Frame_Generation_Compatibility.pdf` |
| `3 Combined` | **`VR_Mod_Framework_Guide.pdf` (the main guide)**, `Stereo_Rebuild.pdf` |

---

## 🚀 How to use the docs

1. **New mod:** give an AI chat **the main guide** plus your game's exe facts and logs. Add `Stereo_Rebuild_v2.pdf`
   when you want Stereo Rebuild. Ask it to follow the rules below, step by step.
2. **Upgrade an older mod:** drop `Invisible_Infill.pdf` into the chat that built your older "recon" / Stereo Rebuild.
   Chapter 0 walks it through every change in order.
3. **One problem:** add the part's own PDF (anti-aliasing → `Upscalers_and_TAA_Fixes.pdf`, a VR break →
   `VR_Compatibility_and_Fixes.pdf`, speed → `Framework_Boost.pdf`), plus the mod's log and the headset host log
   **from the same run**.
4. **Before shipping:** run the checklists - Part 6 of the main guide and the end of `Invisible_Infill.pdf`.

### 💬⚠️⚠️⚠️⚠️⚠️ A general prompt to use with the docs⚠️⚠️⚠️⚠️⚠️

```text

Make me a VR mod for [GAME NAME] using the attached VR MOD BASE.zip, framework docs, and game .exe.

Research the game and engine thoroughly—including existing camera tools, Cheat Engine tables, and engine decompilations—and reverse engineer the game executable to find camera, projection, and rendering hooks. Use pattern/signature scanners instead of hardcoded addresses so the mod stays version-agnostic.

Check for a native stereoscopic 3D mode first; if unavailable, default to stereo rebuild based on the v2 doc and support both same-tick AER and standard AER modes. Design the in-game VR panel to match the game's UI style, color palette, and typography, with full keyboard and gamepad navigation.

Make the mod adapt dynamically to any headset and display layout (canted, tall, wide, or standard), using true per-eye resolution, aspect ratio, FOV, and adjustable UI/HUD scaling. Ensure compatibility with all upscalers and external VR/XR layers, and force the game to launch in windowed mode.

Package everything into a single .zip containing:

A mod/ folder with the compiled mod (dxgi.dll plus a version.dll alternative) and a preconfigured VR config file

A source/ folder with the full source code

A clear, beginner-friendly README tailored specifically to this game

Rules:

- Follow the docs' rules exactly. If a rule and my request conflict, ask me.
- Do not change options, defaults or hotkeys on your own. I keep full control.
- Every claim comes from code you read or a log line. A pass exists only when the log says it ran.
- Measure every change alone (cost and picture) before keeping it. No regressions.
- Compile every shader with the real compiler before shipping.
- Bump the version before building. Document every issue and fix in the docs.


⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
```

---

## 📏 The rules

### Framework rules

| | Rule |
|---|---|
| 🎛️ | The user has full control: no option, default or hotkey changes the user did not ask for. |
| ⌨️ | No new hotkeys without a request. Everything else lives in the VR panel. |
| 🔢 | Version bumped before every build. Every issue and fix goes into the changelog and the docs. |
| 🧾 | Docs stay game-neutral: no game names, no other mods' names. Nothing gets deleted from the docs - old text is marked, not removed. |

| | Stereo Rebuild Rules |
|---|---|
| 🎯 | **Main rule:** game TAA off + the mod's FXAA on. FXAA turns off only while DLSS / FSR runs (they anti-alias themselves). |
| 🪶 | **FXAA costs at most 1 fps.** The simple FXAA 3.11 Console is used; the eye-blit time with FXAA on and off is read from the log. |
| 🔁 | **Mode order:** native stereo if the game has it; otherwise Stereo Rebuild; synchronized as the fallback. |
| ⚡ | **Stereo Rebuild always runs at full rate.** Both eyes new every frame. Frame generation never halves the game. No own frame generation. |
| 🏷️ | The mode is always called **"Stereo Rebuild"**. |
| ⚖️ | **Balanced is the default Stereo Rebuild preset** in every mod. Presets change only settings measured one by one, and never switch off a correctness fix. |
| 🧰 | Fixes sit at the top of the **Advanced** tab, in the group **"Fixes"**. |
| 🕒 | **Render-ahead:** in Stereo Rebuild the game's CPU stays at most "Frames queued ahead" frames ahead of the GPU (old head poses = black edges when turning). |
| 🔬 | **Proof first:** a pass exists only when the log says it ran. The lab binds exactly like the mod. Surfaces not at their depth are tested with a still **and** a moving head. |
| 🛠️ | **Every shader** is compiled with the real Windows shader compiler before a release. |


---

## 🕶️ The 3D modes

Cycle them with **F8**, or pick one in **View → Stereo method**.

| Mode | What you get | Frame rate | Best for |
|---|---|---|---|
| ⚡ **Stereo Rebuild** | One eye drawn, the other rebuilt from its picture + depth. Both eyes new every frame, same moment. | **Full** | Default for most games |
| 🔗 **Synchronized** | Both eyes from the same game tick. The game waits for the second eye. | World motion every 2nd frame | Fallback, perfect eye match |
| 🔀 **Alternate eye** | Each frame is a new tick for one eye. | Full, eyes one tick apart | Testing |
| 🎯 **Head-tracked mono** | One head-tracked image, no stereo depth. | Full | Comfort, weak GPUs |
| 🖥️ **Flat screen** | The game on a big virtual screen. | Full | Menus, videos, pause screens |

---

## 🧭 The VR panel

Open it with **Insert** or by holding **L3 + R3** on a pad. It floats in front of you in the headset. Use the
thumbstick or the mouse.

<p align="center"><img src="assets/vr-panel.svg" alt="VR panel mockup" width="90%"></p>

| Tab | What lives there |
|---|---|
| 👁️ **View** | Stereo method, Stereo Rebuild preset, VR resolution, world scale, eye distance, flat screen for menus / videos |
| 🎥 **Camera** | First person, head aim, camera offset and steadying |
| 🪧 **HUD** | HUD mode, size and depth, its opacity in Stereo Rebuild, hide HUD |
| 🎨 **Graphics** | Game anti-aliasing and upscaling, sharpening, depth of field / motion blur / grain / vignette off |
| 🖥️ **Screen** | Flat virtual screen size and distance, menus / videos on it, mirror window, HDR input |
| 🧰 **Advanced** | **Fixes** at the top (game TAA, FXAA, seamless edges, adaptive infill, own look), then everything else |
| ⌨️ **Hotkeys** | Bind any action to a key or to 1 - 3 pad buttons |

Every option has a help line: what it does, its default, and whether it applies at once or on the next start.

### ⚖️ Stereo Rebuild presets

| Setting | Default (best picture) | **Balanced (default)** | Performance |
|---|---|---|---|
| Other eye's edge drawn | 1.00 | **0.75** | 0.25 |
| Own look while moving | on | **on** | on |
| HUD opacity | 0.60 | **1.00** | 1.00 |
| Gap detail | 1.00 | **1.00** | 0.00 |

---

## ⌨️ Hotkeys

<p align="center"><img src="assets/hotkeys.svg" alt="Hotkeys mockup" width="90%"></p>

| Action | Keyboard | Gamepad |
|---|---|---|
| VR panel open / close | `Insert` | `L3+R3` |
| Recenter view | `Space` / `F9` | - |
| Cycle stereo method | `F8` | - |
| Flat screen on / off | `F6` | - |
| Game HUD on / off | `F7` | - |
| First person on / off | `End` | - |
| Screenshot | `Delete` | - |

---

## ✨ Basic features

- 🕶️ **Stereo 3D with head and position tracking** on the game's own camera.
- ⚡ **Stereo Rebuild** - full frame rate in both eyes, with Invisible Infill for the gaps the other eye could not see.
- 🎧 **Any OpenXR headset** - the game renders at the headset's own resolution and each eye's real field of view.
- 🖼️ **VR resolution independent of your monitor.**
- 🧍 **First person** and **head aim**, with the game camera back in cutscenes.
- 🪧 **HUD on its own layer** - steady in front of you, split from the 3D picture.
- 🧹 **Fixes:** TAA off + FXAA, culling for wide headsets, UI at the right depth, shiny / glass surfaces without shake.
- 🚀 **Upscalers:** DLSS / FSR work with Stereo Rebuild (no noisy infill, no smear).
- 🩺 **Self-check:** the mod checks your setup by itself and writes the problems into its log.

---

## 🔩 The exe and what the game must give the mod

The framework reads the game's exe first (static analysis: sections, vtables, the functions that build the camera)
and hooks only what it needs.

**From the game (hook requirements):**

| Needed | Why | Seen in the log as |
|---|---|---|
| 🔌 Swap chain / Present (D3D12 or D3D11) | Take each finished frame, size the render to the headset | `swapchain: ...` |
| 🎥 Camera view + projection | Move the camera per eye, set each eye's field of view | camera hook lines |
| 🌫️ Depth buffer | Stereo Rebuild needs each frame's depth | `recon: ... no depth N` (0 = good) |
| 🪧 UI / HUD passes | Split the HUD from the 3D picture | `no picture-without-UI N` |
| 🧪 TAA switch + jitter | Turn TAA off, remove the jitter | `fxaa: on ...` |
| 📐 Render size | Render at the headset's size, not the monitor's | `render: the game draws its 3D scene at ...` |

**From the user:**

- 🎧 An OpenXR headset with its VR software set as the **active OpenXR runtime**.
- 🚫 **Motion smoothing off** for the game, **no other mods or OpenXR layers** for it.
- 🎮 Start the VR software first, then the game.
- 🧾 For any report: the mod's log + `xrhost.log` (+ `headset.txt`) **from the same run**.

The main guide's first pages list these same requirements under "Requirements for a mod on this framework".

### 🩺 Reading the logs

| Look for | It tells you |
|---|---|
| `SETUP` | Setup problems the mod found by itself (framed in `=====` lines) |
| `HEALTH:` | Once a minute: fps, VRAM, VR / flat time, setup problems |
| `frames with both eyes new N, with the drawn eye only M` | Full rate per eye (M near 0 = good) |
| `perf: eye blits ...` | Copy + FXAA cost per frame (about 1 ms is right) |
| `render-ahead limit ...` | The render-ahead wait is working |
| `pose age ... max` (`xrhost.log`) | How old frames are when shown (about 2 - 3 display periods is right) |
| `host fps`, `game frames` (`xrhost.log`) | Headset rate and the game's real frame rate |

---

## 🗂️ Releases

| File | What it is |
|---|---|
| 📦 `<mod>-0.7.75-alpha.zip` | The reference mod (`mod/` to install, `source/` with the full source and tools) |
| 📚 `<mod>-0.7.75-docs.zip` | All docs in the three folders above |
| 📕 `VR_Mod_Framework_Guide.pdf` | The main guide, standalone |
| 📘 `Stereo_Rebuild_v2.pdf` | Stereo Rebuild, the complete book, standalone |
| 🫥 `Invisible_Infill.pdf` | The current Stereo Rebuild + upgrade path, standalone |

---

<p align="center"><sub>Docs-only release · every number in the docs comes from a log or a measurement · no game names inside</sub></p>
