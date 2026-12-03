<p align="center">
  <a href="https://nfuaos.org">
    <img src="https://nfuaos.org/assets/og-home.png" alt="NFUA OS — Pure-Rust Gaming Linux Desktop" width="760">
  </a>
</p>

<h1 align="center">NFUA OS 26.04 Beta 3.0</h1>

<p align="center">
  <strong>100% Xfce-free Pure-Rust desktop OS (<code>nfua-wm</code> + <code>nfua-sessiond</code> + <code>nfua-helperd</code> + 86 built-in apps) on uncomposited X11 — 1-click Steam &amp; Fortnite Linux Beta (UEFI Secure Boot + 4 EAC v2 flags), OS-wide animated AppStarting cursor, and Windows-parity UX out of the box.</strong>
</p>

<p align="center">
  <a href="https://nfuaos.org/#download"><strong>Download Beta 3.0 ISOs</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/patches#beta-3.0"><strong>Patch Notes</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/inside"><strong>All 86 Apps</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/leaderboard"><strong>NFUA-IDX v3.0 Leaderboard</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/discord"><strong>Join Discord</strong></a> &nbsp;&middot;&nbsp;
  <a href="https://nfuaos.org/support"><strong>Support</strong></a>
</p>

---

### Pure-Rust Optimization — Real Hardware Proof

<p align="center">
  <a href="https://nfuaos.org/patches#beta-2.0">
    <img src="https://nfuaos.org/assets/beta20-ram-before-after.webp?v=201" alt="Same 4 GB laptop running 16 open apps: Beta 1.3 Python 1.6 GB vs Beta 2.0 Pure Rust 0.8 GB" width="760">
  </a>
  <br>
  <sub><strong>Same 2012 4 GB RAM laptop, exact same 16 apps open simultaneously:</strong> <code>1.6 GB (44%)</code> in Python/Qt &rarr; <strong><code>0.8 GB (22%)</code></strong> in Pure Rust with <code>0 B</code> swap (<code>0.69 GB</code> idle, <code>79.5 MB</code> True PSS across all 23 shell daemons, up to <strong>10× faster</strong> app launches).</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/inside">
        <img src="https://nfuaos.org/assets/apps/nfua-install.webp?v=202" alt="NFUA App Installer with 1-click Steam and Epic Games Store Fortnite Linux Beta" width="100%">
      </a>
      <br>
      <sub><strong>1-Click Epic Games / Fortnite Linux Beta &amp; Steam</strong> — Official native Linux <code>.deb</code>, Canonical-signed kernels &amp; NVIDIA open modules ready for <strong>UEFI Secure Boot + EAC Linux v2</strong> out of the box.</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://nfuaos.org/inside">
        <img src="https://nfuaos.org/assets/apps/nfua-startmenu-modern.webp?v=202" alt="Modern Titanium Neon C6 Start Menu in Pure Rust" width="100%">
      </a>
      <br>
      <sub><strong>Classic &amp; Modern (Titanium Neon)</strong> — Dual-mode Pure-Rust UI, X11 SHAPE rounded menus with zero compositor lag, built-in live wallpapers, and 200% pixel-perfect HiDPI rendering.</sub>
    </td>
  </tr>
</table>

---

### Repositories &amp; Open-Source Releases

| Resource | Description |
| --- | --- |
| [**`nfuaos/nfua-shell-rs`**](https://github.com/nfuaos/nfua-shell-rs) | **100% Xfce-free Pure-Rust desktop stack** — native X11 window manager (`nfua-wm`), session supervisor (`nfua-sessiond`), 11/11 root Polkit daemon (`nfua-helperd`), and unified ~44 MB multi-call desktop shell (`tiny-skia` + MIT-SHM + `x11rb`, zero Qt/GTK/Xfce). |
| [**`nfuaos/nfua-os`**](https://github.com/nfuaos/nfua-os) | Complete NFUA OS distribution repository — reproducible dual-ISO builder (`nfua-iso`), `linux-gamecapture`, documentation, issue tracker, and full compatibility matrix. |
| [**`v26.04-beta3.0` Release**](https://github.com/nfuaos/nfua-os/releases/tag/v26.04-beta3.0) | GPG-signed **Beta 3.0** Dual ISOs (**NVIDIA 595-open** `2.20 GB` &amp; **Standard** `1.87 GB`), `SHA256SUMS`, `.asc` signatures, and full release notes. |
| [**`nfuaos.org/leaderboard`**](https://nfuaos.org/leaderboard) | Live Season 2026 **NFUA-IDX v3.0** Community Rig Benchmarks (7 tiers from Potato PC to Supercomputer). |

---

### Verification &amp; Contact
- **CDN Downloads:** `https://dl.nfuaos.org/beta3.0/`
- **Offline Primary GPG Fingerprint:** `DEF0 17D6 768B 0C7F 5D27 7037 815B 6BD8 8CD3 15D2`
- **Contact:** `hinoobfromua@gmail.com`
