<div align="center">
  <img src="assets/logo.png" alt="Melophile logo" width="96" />

  <h1>Melophile</h1>

  <p>A native Windows desktop YouTube Music player built in Rust. No Electron, no WebView2, and no sign-in required.</p>

  <p>
    <a href="https://github.com/MaulanaASetiawan/Melophile/releases/latest">
      <img src="https://img.shields.io/github/v/release/MaulanaASetiawan/Melophile?style=flat-square&label=release&color=2f81f7" alt="Latest release" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(x64)-1f2937?style=flat-square" alt="Platform Windows 10 or 11 x64" />
    <a href="https://github.com/MaulanaASetiawan/Melophile/releases">
      <img src="https://img.shields.io/github/downloads/MaulanaASetiawan/Melophile/total?style=flat-square&color=2ea043" alt="Total downloads" />
    </a>
    <img src="https://img.shields.io/badge/built%20with-Rust-b7410e?style=flat-square" alt="Built with Rust" />
  </p>

  <p>
    <a href="https://github.com/MaulanaASetiawan/Melophile/releases/latest">Download Latest Installer</a>
    ·
    <a href="https://melophile.my.id/studio">Theme Studio</a>
    ·
    <a href="#why-melophile">Why Melophile</a>
    ·
    <a href="#interface-preview">Screenshots</a>
    ·
    <a href="#custom-themes-create-and-import">Custom Themes</a>
    ·
    <a href="#settings-guide-import-playlists-and-back-up-your-library">Import Playlists</a>
    ·
    <a href="#download-and-install">Install Guide</a>
  </p>

  <img src="assets/screenshots/home.jpg" alt="Melophile Home view" width="100%" />
</div>

## Why Melophile

Most desktop music wrappers bundle Chromium just to play audio. Melophile compiles to a single Windows executable using `eframe`/`egui` and OpenGL (`glow`), so it starts fast and uses less memory in the background.

| What matters | How Melophile handles it |
| --- | --- |
| Low RAM and gaming-friendly playback | Minimizing to the System Tray releases cover textures and theme GPU assets, clears prefetch buffers, and trims Windows working-set RAM while audio keeps playing. Fixed glyph sizing prevents font-atlas memory growth, and unfocused frame rates throttle down so games keep GPU priority. |
| Ready in Guest Mode | Play tracks, build playlists, save likes, and tune the EQ without signing in to a Google account. Your library, recent search history, and playback session persist locally in SQLite across restarts, including the active track, queue, and position. |
| Modular custom themes | Import `.melotheme` archives or `.json` palettes created in [Theme Studio](https://melophile.my.id/studio). Add custom colors, static or animated wallpapers, click-through GIF/image overlays with 11 motion modes, and custom Now Playing layouts. |
| Continuous audio engine | Direct streaming with automatic HLS fallback, random-access RAM caching, upcoming-track prefetch, gapless transitions, crossfade from `0.0s` to `8.0s`, a 10-band equalizer with 6 presets, `-14 LUFS` loudness normalization, live output device switching, and local track downloads. |
| Synced lyrics with romaji and translation | Fetches word-synced and line-synced lyrics from Unison, Better Lyrics, LRCLIB, and Innertube. Uses offline IPADIC parsing and Apple TTML transliterations for Japanese alongside Korean and Chinese romaji, live translations (`ID`, `EN`, `JA`, `KO`) cached in SQLite, free manual scrolling with a floating `Sync lyrics` button, click-to-seek, and timing offset adjustments. |
| Native Windows integration and in-place updates | Frameless toolbar with Windows 11 rounded corners, hardware media keys, SMTC flyout controls, System Tray menu, optional Discord Rich Presence, 2-hour background update checks, and SHA-256 verified **Restart to Update** starting with `v0.2.0`. |

## Interface preview

### Core views

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/home.jpg" alt="Home view with mood filters and quick picks" width="100%" />
      <br /><sub>Home with mood chips and quick picks</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/explore.jpg" alt="Explore view with new releases, moods, and trending tracks" width="100%" />
      <br /><sub>Explore: new releases, moods, and trending</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/karaoke.jpg" alt="Now Playing lyrics with romanization and Indonesian translation" width="100%" />
      <br /><sub>Synced lyrics with romaji and translation</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/up-next.jpg" alt="Now Playing Up Next panel with Autoplay similar songs" width="100%" />
      <br /><sub>Now Playing Up Next panel with autoplay radio</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/library.jpg" alt="Library with local playlists and play history" width="100%" />
      <br /><sub>Library, local playlists, and play history</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/queue.jpg" alt="Up Next Queue with live drag-lift reordering and RAM cache dots" width="100%" />
      <br /><sub>Up Next Queue with live drag-lift reordering</sub>
    </td>
  </tr>
</table>

### Lyrics controls and audio

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/karaoke-options.jpg" alt="Lyrics options popover with Romanized, Translate, and timing offset" width="100%" />
      <br /><sub>Lyrics options: romaji, translation, and timing offset</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/karaoke-sync.jpg" alt="Manual lyrics scroll with floating Sync lyrics pill button" width="100%" />
      <br /><sub>Free manual scroll with floating Sync lyrics button</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/equalizer.jpg" alt="10-band Equalizer with presets and crossfade" width="100%" />
      <br /><sub>10-band Equalizer, presets, and crossfade</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/playlist.jpg" alt="Playlist detail view with inline search filter and drag handles" width="100%" />
      <br /><sub>Playlist detail with inline filter and drag-to-reorder</sub>
    </td>
  </tr>
</table>

### Custom themes showcase

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/theme-solar.jpg" alt="Home view styled with the Solar Orbit custom theme and overlays" width="100%" />
      <br /><sub>Solar Orbit custom theme with wallpaper and GIF overlays</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/theme-autumn.jpg" alt="Home view styled with the Autumn Dusk custom theme and overlays" width="100%" />
      <br /><sub>Autumn Dusk custom theme with animated accents and overlays</sub>
    </td>
  </tr>
</table>

## Inside every view

### Top toolbar and live search
A frameless 44px bar spans the top edge with drag-to-move and double-click-to-maximize support. It holds the Melophile Home button, back/forward/refresh controls, sidebar and Now Playing toggles (with an accent dot during playback), custom window controls, and a centered search bar. Typing returns instant query and track suggestions with arrow-key navigation; pressing `Enter` opens full results for Songs, Videos, Playlists, Albums, and Artists. Focusing an empty search bar (or pressing `Ctrl+K`) opens **Recent Searches**, storing up to 10 queries with arrow-key navigation, single-item removal (`×`), and **Clear** all. Artist names are clickable across the app and jump straight to that artist's songs.

### Home
Mood filter chips (`All`, `Relax`, `Feel good`, `Focus`, `Romance`, `Commute`, `Sleep`) sit above Quick Picks, Recently Played, and curated shelves so you can switch moods from the start screen.

### Explore
Loads New albums & singles, Moods & genres (tiles opening full track lists), Trending tracks with a **Play all** button, and New music videos in their native aspect ratio.

### Library
Keeps local playlists, Liked Songs, and Play History in SQLite. Playlist cards pick up the first track's cover art and update counts live. Drag tracks up or down with real-time slot shifting, rename or delete from the card menu, and filter inside playlists or Liked Songs without changing saved order. Remote playlists, albums, mood categories, and artist pages offer a one-click **Save to Library** button.

### Queue
Shows Up Next with live drag-lift reordering, green dots for tracks cached in RAM, right-click play/remove actions, Shuffle, and Repeat (`Off`, `All`, `One`). The **Autoplay similar songs** toggle keeps loading related tracks as the queue runs low, including an initial batch when starting a single track under Repeat. The bottom player bar also provides a **Sleep Timer** (`15`, `30`, `45`, `60` minutes, or `End of current track`) that continues ticking in the System Tray.

### Equalizer
Ten vertical bands (`32`, `64`, `125`, `250`, `500`, `1k`, `2k`, `4k`, `8k`, `16k` Hz), six presets (`Flat`, `Bass Boost`, `Vocal`, `Rock`, `Electronic`, `Jazz`), a `-14 LUFS` loudness normalization toggle, and crossfade from `0.0s` to `8.0s`.

### Now Playing and lyrics
Slides up from the player bar with animated transitions between Cover, Up Next, and Lyrics. Synced tracks highlight word-by-word when available and fall back to smooth line highlighting otherwise. Click any line to seek, shift timing offset in `250ms` steps, enable **Romanized** (offline IPADIC Japanese parsing, Apple TTML transliterations, Korean, and Chinese), or enable **Translate** (`ID`, `EN`, `JA`, `KO`) with SQLite caching. Scroll freely up or down at any point, then press the floating **Sync lyrics** button or click a line to resume auto-scroll. Launch with `--wgpu` to enable the animated DirectX 12 backdrop shader.

### Settings
Houses five built-in themes (`Midnight Dark`, `Riot Crimson`, `Dynamic Accent`, `Soft Clay Light`, `Windows Fluent`), Custom Themes management, reduced motion, minimize-to-tray, Discord Rich Presence, Autoplay similar songs, optional `yt-dlp` path, downloads folder shortcut, manual RAM cache trim, Release Notes viewer, update checks, and Library Backup & Import.

<p align="center">
  <img src="assets/screenshots/settings.jpg" alt="Melophile v0.2.0 Settings view" width="100%" />
</p>

## Custom themes: create and import

<p align="center">
  <img src="assets/screenshots/settings-theme.jpg" alt="Settings Custom Themes section showing Solar Orbit installed and active" width="100%" />
</p>

1. Create a theme at [melophile.my.id/studio](https://melophile.my.id/studio) (or click **Open Theme Studio** under **Settings -> Custom Themes**). You can customize palette colors, add a static or animated wallpaper, attach up to 10 click-through image/GIF overlays (11 motion modes and custom anchor positions), and adjust Now Playing layout options (backdrop, cover shape/position, progress bar style, lyric highlight/alignment, and Up Next card style).
2. Export the theme as a `.melotheme` archive (includes images and GIFs) or a standalone `.json` file (palette and layout only).
3. In Melophile, open **Settings -> Custom Themes**, click **Import Theme...**, and select the exported `.melotheme` or `.json` file. Melophile checks file signatures, enforces size limits, clamps colors for WCAG AA contrast readability, and installs the theme under `%APPDATA%\Melophile\themes\`.
4. Click the imported theme card to activate it immediately. Toggle **Show theme overlays (click-through GIFs)** to hide or show overlays without removing the theme, or click **Del** to uninstall it. Animations pause automatically when Melophile is unfocused, minimized, or when **Reduced motion** is enabled.

## Settings guide: import playlists and back up your library

<p align="center">
  <img src="assets/screenshots/backup.jpg" alt="Settings Library Backup & Import section" width="100%" />
</p>

Open **Settings** and scroll down to **Library Backup & Import**:

- **Import YouTube / YouTube Music playlist URL**: copy a public or unlisted playlist link (`https://music.youtube.com/playlist?list=...`), paste it into the URL field, and click **Import URL**. Private lists (`LM`, `WL`) require a Google login and cannot be fetched in Guest Mode.
- **Import Spotify Exportify CSV / Google Takeout CSV**: export a Spotify playlist to `.csv` with Exportify or download your YouTube Music playlist `.csv` from Google Takeout. Click **Import CSV...**, pick the file, and Melophile matches tracks in the background without login and saves them as a local playlist.
- **Melophile backup (`.json`)**: click **Export Backup** to save local playlists, Liked Songs, and settings into a `.json` file. On another PC or after reinstalling, click **Restore Backup** to merge the data atomically without deleting existing local playlists or timestamps.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+K` or `Ctrl+F` | Focus the global live search bar (and show Recent Searches when empty) |
| `Ctrl+B` | Collapse or expand the sidebar |
| `Alt+Left` / `Alt+Right` | Navigate back or forward |
| `Space` | Play or pause |
| `Arrow Left` / `Arrow Right` | Seek backward or forward 5 seconds |
| `Arrow Up` / `Arrow Down` | Adjust volume by 5% (or move through search suggestions/history when open) |
| `M` | Mute or unmute audio |
| `Shift+N` / `Shift+P` | Next or previous track |
| `Enter` | Submit search or play the selected suggestion |
| `Esc` | Close popovers and modals, or cancel an active drag |

## Download and install

Requirements: Windows 10 or Windows 11 (64-bit).

1. Open the [latest GitHub Release](https://github.com/MaulanaASetiawan/Melophile/releases/latest) and download `Melophile-Setup-<version>-x64.exe` (and `SHA256SUMS.txt` if you want to verify the hash).
2. Optional checksum verification in PowerShell:

   ```powershell
   Get-FileHash "$env:USERPROFILE\Downloads\Melophile-Setup-*-x64.exe" -Algorithm SHA256
   ```

   Confirm the hash matches the corresponding line in `SHA256SUMS.txt`.
3. Run the installer. Because the executable is not signed with a commercial code-signing certificate yet, Windows Defender SmartScreen may display "Windows protected your PC" ("Unknown publisher"):
   - Verify the file came from the official [GitHub Releases](https://github.com/MaulanaASetiawan/Melophile/releases/latest) page.
   - Click `More info` (or `Info selengkapnya`).
   - Click `Run anyway` (or `Tetap jalankan`).
4. Launch Melophile from the Start Menu or Desktop shortcut.

## Updates, downloads, and GPU mode

- **In-place updates (`v0.2.0+`)**: Melophile checks for new releases every 2 hours in the background and also on demand via **Settings -> Updates -> Check for Updates**. Downloaded updates are verified against `SHA256SUMS.txt` before swapping in place via **Restart to Update** with automatic rollback on failure. If installed in a read-only system directory (or updating from `v0.1.4` to `v0.2.0`), Melophile uses the installer instead.
- **Audio downloads**: saved in the `Downloads` folder next to `melophile.exe` (click **Open Downloads** in Settings). If that directory is read-only, downloads fall back to `Music\Melophile`.
- **GPU renderer**: OpenGL (`glow`) is the default to keep idle RAM and GPU usage low. Run `melophile.exe --wgpu` for the animated DirectX 12 backdrop shader in Now Playing.
