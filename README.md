<p align="center"><img src="assets/img3.png" alt="Nina port image"></p>
<p align="center"><img src="assets/img2.png" alt="Nina port image"></p>
<p align="center"><img src="assets/img1.png" alt="Nina port image"></p>

<div align="center">
  <h1>NINA / PS4 PORT</h1>
  <p><b>LithTech Talon, static-recompiled for PS4.</b></p>
</div>

---

### What this is

Source snapshot for the PS4-targeted recompilation of **Nina Agent Chronicles**: engine shim, static-lift tooling, replacement renderer, and game-DLL patches.

### Layout

| Path | Purpose |
|---|---|
| `lt_re/` | Disassembly/debugging tools, Win32 shim, decompiled reference code |
| `port/` | Renderer and Win32 compatibility layer |
| `game-dlls/` | Linux-side rebuild patches for the game DLLs |
| `docs/` | Work log and project notes |

<p align="center"><img src="assets/sample.png" alt="Nina Linux port screenshot"></p>

### Scope

Public source snapshot. Binary inputs, generated lift output, `.REZ` game archives, and third-party dependencies stay local and are not part of this snapshot. Notes live in `docs/HANDOFF.md`.

<div align="center"><sub>SOURCE ONLY · PS4 TARGET · IN PROGRESS</sub></div>
