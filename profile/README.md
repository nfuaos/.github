<p align="center">
  <a href="https://nfuaos.org">
    <img src="https://nfuaos.org/assets/og-home.png" alt="NFUA OS — Pure-Rust Gaming Linux Desktop" width="760">
  </a>
</p>

<h1 align="center">NFUA OS 26.04 Beta 3.3</h1>

<p align="center">
  <strong>Zero-bloat, zero-telemetry Pure-Rust X11 gaming Linux OS — <code>nfua-wm</code> + <code>nfua-sessiond</code> + <code>nfua-helperd</code> + 86 native desktop apps in one ~45 MB binary. Real uncomposited hardware fullscreen, 0.69 GB idle RAM, Day 1 Fortnite Linux Beta, Laptop Command Center, Pressure Vessel zero-copy OBS capture &amp; 1-click signed OTA updates.</strong>
</p>

<p align="center">
  <a href="https://nfuaos.org/#download"><strong>Download ISOs</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/patches#beta-3.3"><strong>Beta 3.3 Patch Notes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/inside"><strong>Explore All 86 Apps</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/leaderboard"><strong>NFUA-IDX v3.0 Leaderboard</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/discord"><strong>Join Discord</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/support"><strong>Support</strong></a>
</p>

---

### Why Gamers &amp; Power Users Switch to NFUA OS

- **Familiar Windows-Parity UX Without the Bloat:** Classic and Modern (*Titanium Neon*) themes, tabbed File Explorer with non-blocking copies &amp; inline archive browsing, instant Task Manager, Device Manager, Disk Management, Services, Event Viewer, Registry Editor with undo journal, and 1-click System Restore Points — all written in **Pure Rust** (zero GNOME, KDE, Xfce, Qt, or Electron).
- **Real Uncomposited Hardware Fullscreen:** Games scan out directly to the GPU without compositor buffering or forced Wayland-style borderless overhead, plus automatic borderless-fullscreen stacking and raw XInput2 fullscreen-proof `Ctrl+Alt+Del`.
- **Day 1 Gaming &amp; Streaming Ready:** 1-click **Epic Games Store / Fortnite Linux Beta** (UEFI Secure Boot + Canonical-signed kernels &amp; NVIDIA modules + 4 EAC v2 flags), native-first **Steam** defaults with Shader Pre-Caching off, and zero-copy Vulkan DMA-BUF **OBS capture** (`linux-gamecapture`) working seamlessly inside Steam Linux Runtime / Pressure Vessel containers.
- **Laptop Command Center &amp; 144 Hz 4K Live Wallpapers:** Dedicated `System → Laptop` Settings tab with multi-vendor fan profiles, RAPL CPU power-limit unlock, battery charge limits, and 1-click Intel `i915` PSR2 freeze fix — plus a pipelined 4K 144 Hz live wallpaper engine that auto-pauses in games and on battery.
- **Live 1-Click GPG-Signed APT OTA:** Install the verified Beta 3.2 ISO and click **Updates** to jump straight to **Beta 3.3** in seconds. Updates are always manual — never forced while you play.

---

### Real-Hardware Proof — Pure-Rust Optimization

<p align="center">
  <a href="https://nfuaos.org/patches#beta-3.3">
    <img src="https://nfuaos.org/assets/beta20-ram-before-after.webp?v=201" alt="Same 4 GB laptop running 16 open apps: Python/Qt 1.6 GB vs Pure Rust 0.8 GB" width="760">
  </a>
  <br>
  <sub><strong>Same 2012 4 GB RAM laptop, exact same 16 apps open simultaneously:</strong> <code>1.6 GB (44%)</code> in Python/Qt &rarr; <strong><code>0.8 GB (22%)</code></strong> in Pure Rust with <code>0 B</code> swap (<code>0.69 GB</code> idle, <code>79.5 MB</code> True PSS across all 23 shell daemons, <code>0.00</code> idle wakeups/s, up to <strong>10&times; faster</strong> app launches).</sub>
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
      <sub><strong>Classic &amp; Modern (Titanium Neon)</strong> &mdash; Dual-mode Pure-Rust UI, X11 SHAPE rounded menus with zero compositor lag, 144 Hz 4K live wallpapers, and 200% pixel-perfect HiDPI rendering.</sub>
    </td>
  </tr>
</table>

---

### Repositories &amp; Open-Source Releases

| Repository | Description |
| --- | --- |
| [**`nfuaos/nfua-os`**](https://github.com/nfuaos/nfua-os) | Complete NFUA OS distribution repository &mdash; reproducible dual-ISO builder (`nfua-iso`), `linux-gamecapture` (zero-copy Vulkan OBS capture), full compatibility matrix, documentation, and issue tracker. |
| [**`nfuaos/nfua-shell-rs`**](https://github.com/nfuaos/nfua-shell-rs) | **100% Xfce-free Pure-Rust desktop stack** &mdash; native X11 window manager (`nfua-wm`), session supervisor (`nfua-sessiond`), 11/11 root Polkit daemon (`nfua-helperd`), and unified ~45 MB multi-call desktop shell (`tiny-skia` + AVX2 SIMD + MIT-SHM + `x11rb`, zero Qt/GTK/Xfce/Electron). |

---

<p align="center">
  <sub>Built on Ubuntu 26.04 LTS &middot; Zero Telemetry &middot; Zero Forced Updates &middot; <a href="https://nfuaos.org">nfuaos.org</a></sub>
</p>
