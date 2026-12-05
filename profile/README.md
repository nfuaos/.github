<p align="center">
  <a href="https://nfuaos.org">
    <img src="https://raw.githubusercontent.com/nfuaos/nfua-os/main/docs/assets/hero-banner.png?v=36" alt="NFUA OS — Pure-Rust Gaming Linux Desktop" width="760">
  </a>
</p>

<h1 align="center">NFUA OS 26.04 Beta 3.5 (Esports Edition)</h1>

<p align="center">
  <strong>Zero-bloat, zero-telemetry Pure-Rust X11 gaming Linux OS.</strong><br>
  Custom window manager &amp; 86 native desktop apps in one ~45&nbsp;MB binary &mdash; built for real hardware fullscreen, instant launches, and effortless Windows-familiar usability.
</p>

<p align="center">
  <a href="https://nfuaos.org/patches#beta-3.4"><img src="https://img.shields.io/badge/release-26.04%20Beta%203.4-0ea5e9?style=flat-square" alt="Release Beta 3.5"></a>
  <a href="https://github.com/nfuaos/nfua-shell-rs"><img src="https://img.shields.io/badge/desktop-Pure%20Rust%20X11%20(Zero%20Xfce)-f97316?style=flat-square" alt="Pure Rust X11"></a>
  <a href="https://nfuaos.org/patches#beta-2.0"><img src="https://img.shields.io/badge/idle%20RAM-0.69%20GB-22c55e?style=flat-square" alt="0.69 GB Idle RAM"></a>
  <a href="https://nfuaos.org/inside"><img src="https://img.shields.io/badge/built--in%20apps-86%20native-6366f1?style=flat-square" alt="86 Native Apps"></a>
  <a href="https://nfuaos.org/discord"><img src="https://img.shields.io/badge/community-Discord-5865F2?style=flat-square" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://nfuaos.org/#download"><strong>Download ISOs</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/patches#beta-3.4"><strong>Beta 3.5 Patch Notes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/inside"><strong>All 86 Apps</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/leaderboard"><strong>NFUA-IDX Leaderboard</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/discord"><strong>Discord</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/support"><strong>Support</strong></a>
</p>

---

### Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Pure-Rust X11 Speed &amp; Real Fullscreen</h4>
      Zero GNOME, KDE, Xfce, Qt, or Electron. Native <code>nfua-wm</code> + <code>nfua-sessiond</code> + <code>nfua-helperd</code> + 86 built-in apps in one ~45&nbsp;MB binary, running true uncomposited hardware fullscreen (direct GPU scanout), <code>0.00</code> idle CPU wakeups/s, and pipelined <strong>144&nbsp;Hz 4K live wallpapers</strong>.
    </td>
    <td width="50%" valign="top">
      <h4>Day 1 Gaming &amp; Streaming Ready</h4>
      1-click <strong>Epic Games Store / Fortnite Linux Beta</strong> (UEFI Secure Boot + Canonical-signed kernels &amp; NVIDIA 595-open + 4 EAC v2 flags), native-first <strong>Steam</strong> defaults with Shader Pre-Caching off, and zero-copy Vulkan DMA-BUF <strong>OBS capture</strong> across Steam Pressure Vessel.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Familiar UX Without Dark Patterns</h4>
      Classic &amp; Modern (<em>Titanium Neon</em>) themes, tabbed Explorer with inline archive browsing &amp; Smart Extract, Task Manager, Device Manager, Disk Management, Registry Editor with undo, and automatic <strong>System Restore Points</strong>.
    </td>
    <td width="50%" valign="top">
      <h4>Laptop Command Center &amp; 1-Click OTA</h4>
      Dedicated <code>System &rarr; Laptop</code> tab with multi-vendor fan curves, RAPL CPU power-limit unlock, battery charge limits, and 1-click Intel <code>i915</code> PSR2 freeze fix &mdash; plus manual, GPG-signed <strong>1-click APT updates</strong>.
    </td>
  </tr>
</table>

---

### Real-Hardware Proof

<p align="center">
  <a href="https://nfuaos.org/patches#beta-3.4">
    <img src="https://nfuaos.org/assets/beta20-ram-before-after.webp?v=201" alt="Same 4 GB laptop running 16 open apps: Python/Qt 1.6 GB vs Pure Rust 0.8 GB" width="760">
  </a>
  <br>
  <sub><strong>Same 2012 4 GB RAM laptop, exact same 16 apps open simultaneously:</strong> <code>1.6 GB (44%)</code> in Python/Qt &rarr; <strong><code>0.8 GB (22%)</code></strong> in Pure Rust with <code>0 B</code> swap (<code>0.69 GB</code> idle, <code>79.5 MB</code> True PSS across all 23 shell daemons, up to <strong>10&times; faster</strong> app launches).</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/inside">
        <img src="https://nfuaos.org/assets/apps/nfua-install.webp?v=202" alt="NFUA App Installer with 1-click Steam and Epic Games Store Fortnite Linux Beta" width="100%">
      </a>
      <br>
      <sub><strong>1-Click Epic Games / Fortnite Linux Beta &amp; Steam</strong> &mdash; Official native Linux <code>.deb</code>, Canonical-signed kernels &amp; NVIDIA open modules ready for <strong>UEFI Secure Boot + EAC Linux v2</strong> out of the box.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/inside">
        <img src="https://nfuaos.org/assets/apps/nfua-startmenu-modern.webp?v=202" alt="Modern Titanium Neon Start Menu in Pure Rust" width="100%">
      </a>
      <br>
      <sub><strong>Classic &amp; Modern (Titanium Neon)</strong> &mdash; Dual-mode Pure-Rust UI, X11 SHAPE rounded menus with zero compositor lag, 144&nbsp;Hz 4K live wallpapers, and 200% pixel-perfect HiDPI rendering.</sub>
    </td>
  </tr>
</table>

---

### Open-Source Repositories

| Repository | What's Inside |
| --- | --- |
| [**`nfuaos/nfua-os`**](https://github.com/nfuaos/nfua-os) | Complete NFUA OS distribution &mdash; reproducible dual-ISO builder (`nfua-iso`), `linux-gamecapture` (zero-copy Vulkan OBS capture), compatibility matrix, docs &amp; issue tracker. |
| [**`nfuaos/nfua-shell-rs`**](https://github.com/nfuaos/nfua-shell-rs) | **100% Xfce-free Pure-Rust desktop stack** &mdash; native X11 window manager (`nfua-wm`), session supervisor (`nfua-sessiond`), 11/11 root Polkit daemon (`nfua-helperd`), and unified ~45&nbsp;MB multi-call shell (`tiny-skia` + AVX2 SIMD + MIT-SHM + `x11rb`). |

---

<p align="center">
  <sub>Built on Ubuntu 26.04 LTS &middot; Zero Telemetry &middot; Zero Forced Updates &middot; <a href="https://nfuaos.org">nfuaos.org</a></sub>
</p>
