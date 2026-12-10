<p align="center">
  <a href="https://nfuaos.org">
    <img src="https://raw.githubusercontent.com/nfuaos/nfua-os/main/docs/assets/hero-banner.png?v=40" alt="NFUA OS — Fast, Familiar X11 Gaming Linux Desktop" width="760">
  </a>
</p>

<h1 align="center">NFUA OS 26.04 Beta 9.0</h1>

<p align="center">
  <strong>A fast, familiar X11 gaming desktop built from scratch in Rust.</strong><br>
  Low input latency, real uncomposited fullscreen, <code>0.4 GB</code> in-use idle RAM (<code>~0.6 GB</code> <code>free -m</code>), <strong>89 built-in apps</strong> (including native <strong>NFUA Remote</strong> LAN &amp; Phone QR streaming), firewall ON by default, 111 languages, and 1-click signed OTA updates.
</p>

<p align="center">
  <a href="https://nfuaos.org/patches#beta-9.0"><img src="https://img.shields.io/badge/release-26.04%20Beta%209.0-0ea5e9?style=flat-square" alt="Release Beta 9.0"></a>
  <a href="https://github.com/nfuaos/nfua-shell-rs"><img src="https://img.shields.io/badge/desktop-Rust%20X11%20(84%20crates)-f97316?style=flat-square" alt="Rust X11 (84 crates)"></a>
  <a href="https://github.com/nfuaos/nfua-os/releases/tag/v26.04-beta9.0"><img src="https://img.shields.io/badge/OTA-1--Click%20Signed%20APT-38bdf8?style=flat-square" alt="1-Click Signed OTA"></a>
  <a href="https://nfuaos.org/patches#beta-9.0"><img src="https://img.shields.io/badge/languages-111%20(35%20Full%20Offline)-22c55e?style=flat-square" alt="111 Languages"></a>
  <a href="https://nfuaos.org/themes"><img src="https://img.shields.io/badge/themes-Community%20Hub-6366f1?style=flat-square" alt="Community Themes Hub"></a>
  <a href="https://nfuaos.org/discord"><img src="https://img.shields.io/badge/community-Discord-5865F2?style=flat-square" alt="Discord"></a>
</p>

<p align="center">
  <a href="https://nfuaos.org/#download"><strong>Download ISOs</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/patches#beta-9.0"><strong>Beta 9.0 Patch Notes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/nfuaos/nfua-os/releases/tag/v26.04-beta9.0"><strong>GitHub Release</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/themes"><strong>Community Themes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/inside"><strong>All 89 Apps</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/leaderboard"><strong>NFUA-IDX Leaderboard</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/discord"><strong>Discord</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/support"><strong>Support</strong></a>
</p>

---

### Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>NFUA Remote — Built-In LAN &amp; Phone QR Streaming</h4>
      Host, Client, and GUI in one native binary (<code>/usr/bin/nfua-remote</code>) with hardware NVENC/VAAPI encode, <code>0.34 ms</code> desktop decode, <code>4000 Hz</code> mouse coalescing, <code>0.0 ms</code> local cursor, Raw Gaming Mouse lock, audited Ed25519 + X25519 + ChaCha20-Poly1305 encryption, and instant <strong>60 FPS iOS/Android QR WebRTC PWA</strong> streaming.
    </td>
    <td width="50%" valign="top">
      <h4>6-VM Security Hardening &amp; Firewall ON by Default</h4>
      Verified across 6 air-gapped KVM/QEMU security &amp; chaos VMs plus 61 crate audits across <strong>84 Rust crates</strong>. Fresh installs boot with <strong><code>ufw</code> ON</strong>, hardened SSH &amp; kernel sysctls, systemd sandboxing on all 7 root units, LUKS2 + Argon2id, silent boot, and <strong>0 personal path leaks</strong>.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Esports X11 Speed &amp; Day 1 Gaming</h4>
      Zero GNOME, KDE, Xfce, Qt, Electron, or NFUA Python. True uncomposited hardware fullscreen, <strong><code>nfua-sched</code> CCD0 isolation</strong>, <strong>Flat 1:1 Raw Mouse</strong> + 4K Hz mouse oscilloscope, 1-click <strong>Epic Games / Fortnite Linux Beta</strong> (Secure Boot + EAC v2) &amp; Steam, and zero-copy Vulkan OBS capture (<code>linux-gamecapture</code>).
    </td>
    <td width="50%" valign="top">
      <h4>4K 160 Hz Live Wallpapers &amp; 1-Click OTA</h4>
      <code>0.36%</code>&ndash;<code>2.20%</code> CPU 4K 160 Hz live scenes (<code>0%</code> in games), 4-mode Solar System display selector, <code>nfua-power</code> <code>0%</code> idle fix, <strong>35 full offline languages</strong> (111 total with HarfBuzz RTL/Indic), <strong>System Restore Points</strong>, and manual GPG-signed <strong>1-click APT updates</strong> (<code>dl.nfuaos.org/apt-rust</code>).
    </td>
  </tr>
</table>

---

### Real-Hardware Proof

<p align="center">
  <a href="https://nfuaos.org/patches#beta-2.0">
    <img src="https://nfuaos.org/assets/beta20-ram-before-after.webp?v=201" alt="Same 4 GB laptop running 16 open apps: Beta 1.3 Python 1.6 GB vs Beta 2.0 native Rust 0.8 GB" width="760">
  </a>
  <br>
  <sub><strong>Same 2012 4 GB RAM laptop, exact same 16 apps open simultaneously:</strong> <code>1.6 GB (44%)</code> in Python/Qt &rarr; <strong><code>0.8 GB (22%)</code></strong> native with <code>0 B</code> swap (<code>0.4 GB</code> in-use idle / <code>~0.6 GB</code> <code>free -m</code>, <code>79.5 MB</code> True PSS across all 23 shell daemons, up to <strong>10&times; faster</strong> app launches).</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/patches#beta-9.0">
        <img src="https://raw.githubusercontent.com/nfuaos/nfua-os/main/docs/assets/beta90-hud-style.webp" alt="NFUA HUD v4.1 Settings studio with Classic Multi theme, Smooth/Sharp 4K text, and ECG frametime graph" width="100%">
      </a>
      <br>
      <sub><strong>NFUA HUD v4.1, Latency Probe v1.1 &amp; Linux 7.3.8-nfua3 (Beta 9.0)</strong> &mdash; Built-in Vulkan/OpenGL overlay with live 1:1 settings studio, universal Clang 21 ThinLTO kernel + automatic Secure Boot fallback, and hardened <code>nfua-sched</code>.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/inside">
        <img src="https://nfuaos.org/assets/apps/nfua-install.webp?v=202" alt="NFUA App Installer with 1-click Steam and Epic Games Store Fortnite Linux Beta" width="100%">
      </a>
      <br>
      <sub><strong>1-Click Epic Games / Fortnite Linux Beta &amp; Steam</strong> &mdash; Official native Linux <code>.deb</code>, Canonical-signed kernels &amp; NVIDIA open modules ready for <strong>UEFI Secure Boot + EAC Linux v2</strong> out of the box.</sub>
    </td>
  </tr>
</table>

---

### Open-Source Repositories

| Repository | What's Inside |
| --- | --- |
| [**`nfuaos/nfua-os`**](https://github.com/nfuaos/nfua-os) | Complete NFUA OS distribution &mdash; desktop workspace, `nfua-setup` OS installer (`1.37 MB`), reproducible sub-2&nbsp;GiB dual-ISO builder (`nfua-iso`, `87/87` UEFI + BIOS QEMU checks), `linux-gamecapture`, compatibility matrix, docs &amp; issue tracker. |
| [**`nfuaos/nfua-shell-rs`**](https://github.com/nfuaos/nfua-shell-rs) | **Xfce-free, zero-Python Rust desktop stack** &mdash; native X11 window manager (`nfua-wm`), session supervisor (`nfua-sessiond`), 11/11 root Polkit daemon (`nfua-helperd`), OS installer (`nfua-setup`), `nfua-remote`, and unified multi-call shell (`tiny-skia` + AVX2 SIMD + MIT-SHM + `x11rb`). |

---

<p align="center">
  <sub>Built on Ubuntu 26.04 LTS &middot; Zero Telemetry &middot; Zero Forced Updates &middot; <a href="https://nfuaos.org">nfuaos.org</a></sub>
</p>
