<p align="center">
  <a href="https://nfuaos.org">
    <img src="https://raw.githubusercontent.com/nfuaos/nfua-os/main/docs/assets/hero-banner.png?v=40" alt="NFUA OS — Pure-Rust Gaming Linux Desktop" width="760">
  </a>
</p>

<h1 align="center">NFUA OS 26.04 Beta 5.0</h1>

<p align="center">
  <strong>Security-Hardened Pure-Rust Desktop, All-67-Apps i18n (111 Languages), Real-Hardware Laptop Polish &amp; Community Themes.</strong><br>
  Backed by <strong>61 security &amp; hardware audits</strong> across all 83 Pure-Rust crates (0 Critical/High remaining), <strong>firewall ON by default</strong> on fresh ISOs, LUKS2 separate <code>/boot</code> + Argon2id, and sub-2&nbsp;GiB dual ISOs.
</p>

<p align="center">
  <a href="https://nfuaos.org/patches#beta-5.0"><img src="https://img.shields.io/badge/release-26.04%20Beta%205.0-0ea5e9?style=flat-square" alt="Release Beta 5.0"></a>
  <a href="https://github.com/nfuaos/nfua-os"><img src="https://img.shields.io/badge/desktop-Pure%20Rust%20X11%20(83%20crates)-f97316?style=flat-square" alt="Pure Rust X11 (83 crates)"></a>
  <a href="https://github.com/nfuaos/nfua-os/releases/tag/v26.04-beta5.0"><img src="https://img.shields.io/badge/ISOs-Sub--2.00%20GiB%20(GitHub%20%2B%20R2)-38bdf8?style=flat-square" alt="Sub-2.00 GiB ISOs"></a>
  <a href="https://nfuaos.org/patches#beta-5.0"><img src="https://img.shields.io/badge/languages-111%20(All%2067%20Apps)-22c55e?style=flat-square" alt="111 Languages"></a>
  <a href="https://nfuaos.org/themes"><img src="https://img.shields.io/badge/themes-Community%20Hub-6366f1?style=flat-square" alt="Community Themes Hub"></a>
  <a href="https://nfuaos.org/discord"><img src="https://img.shields.io/badge/community-Discord-5865F2?style=flat-square" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://nfuaos.org/#download"><strong>Download ISOs</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/patches#beta-5.0"><strong>Beta 5.0 Patch Notes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/nfuaos/nfua-os/releases/tag/v26.04-beta5.0"><strong>GitHub Release</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/themes"><strong>Community Themes</strong></a> &nbsp;&middot;&nbsp;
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
      <h4>61-Audit Security Hardening &amp; Firewall-On-By-Default</h4>
      Crate-by-crate security audit across all <strong>83 Pure-Rust crates</strong> (0 Critical/High remaining). Fresh Beta 5.0 ISOs boot with <strong><code>ufw</code> ON</strong> (default-deny incoming), hardened SSH (key-only on WAN, LAN password fallback), LLMNR off, LUKS2 separate <code>/boot</code> + Argon2id + atomic Btrfs rollback, Desktop untrusted <code>.desktop</code> gating, Polkit grab/arming, and <strong>0 personal path leaks</strong>.
    </td>
    <td width="50%" valign="top">
      <h4>100% All-67-Apps Localization &amp; Real-Hardware Laptop Polish</h4>
      Every Pure-Rust GUI app &amp; shared dialog wired into <strong>111 global languages</strong> (<code>13,577</code> catalog entries, <code>6,210/6,210</code> keys, native Ukrainian QA, zero Russian leaks). Dual-laptop hardware verified: <code>nfua-power --daemon</code> idle/lid/AC-battery, 5-backend battery charge limits, RTD3 0% dGPU wakeups, <code>earlyoom</code>, fractional <code>1.5&times;</code>/<code>1.75&times;</code> HiDPI &amp; <code>1366&times;768</code> fit.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Pure-Rust X11 Speed &amp; Day 1 Gaming</h4>
      Zero GNOME, KDE, Xfce, Qt, Electron, or NFUA Python. True uncomposited hardware fullscreen (direct GPU scanout), <strong>Crisp Springs</strong> window physics, <strong>Flat 1:1 Raw Mouse</strong>, <strong>Non-DSC 144&nbsp;Hz 4K</strong> live init, 1-click <strong>Epic Games / Fortnite Linux Beta</strong> (Secure Boot + 4 EAC v2 flags) &amp; Steam, and zero-copy Vulkan OBS capture (<code>linux-gamecapture</code>).
    </td>
    <td width="50%" valign="top">
      <h4>15-Control Performance Hub &amp; 1-Click OTA</h4>
      Modernized <strong>15-control Performance Options</strong> + native <strong>Pure-Rust font smoothing</strong>, <strong>True Power Engine</strong> GPU/CPU clock control, Laptop Command Center, tabbed Explorer with Map Network Drive, <strong>System Restore Points</strong>, and manual GPG-signed <strong>1-click APT updates</strong> (<code>dl.nfuaos.org/apt-rust</code>).
    </td>
  </tr>
</table>

---

### Real-Hardware Proof

<p align="center">
  <a href="https://nfuaos.org/patches#beta-2.0">
    <img src="https://nfuaos.org/assets/beta20-ram-before-after.webp?v=201" alt="Same 4 GB laptop running 16 open apps: Beta 1.3 Python 1.6 GB vs Beta 2.0 Pure Rust 0.8 GB" width="760">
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
      <sub><strong>Classic &amp; Modern (Titanium Neon)</strong> &mdash; Independent 4-control Look &amp; Style switcher, <strong>Crisp Springs</strong> physics, centered taskbar default, <strong>Live Art Engine</strong> wallpapers, and 200% pixel-perfect HiDPI rendering.</sub>
    </td>
  </tr>
</table>

---

### Open-Source Repositories

| Repository | What's Inside |
| --- | --- |
| [**`nfuaos/nfua-os`**](https://github.com/nfuaos/nfua-os) | Complete NFUA OS distribution &mdash; Pure-Rust desktop workspace, `nfua-setup` OS installer (`1.37 MB`), reproducible sub-2&nbsp;GiB dual-ISO builder (`nfua-iso`, `87/87` UEFI + BIOS QEMU checks), `linux-gamecapture`, compatibility matrix, docs &amp; issue tracker. |
| [**`nfuaos/nfua-shell-rs`**](https://github.com/nfuaos/nfua-shell-rs) | **100% Xfce-free, Zero-Python Pure-Rust desktop stack** &mdash; native X11 window manager (`nfua-wm`), session supervisor (`nfua-sessiond`), 11/11 root Polkit daemon (`nfua-helperd`), OS installer (`nfua-setup`), and unified multi-call shell (`tiny-skia` + AVX2 SIMD + MIT-SHM + `x11rb`). |

---

<p align="center">
  <sub>Built on Ubuntu 26.04 LTS &middot; Zero Telemetry &middot; Zero Forced Updates &middot; <a href="https://nfuaos.org">nfuaos.org</a></sub>
</p>
