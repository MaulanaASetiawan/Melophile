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
    <a href="#why-melophile">Why Melophile</a>
    ·
    <a href="#interface-preview">Screenshots</a>
    ·
    <a href="#inside-every-view">Inside every view</a>
    ·
    <a href="#download-and-install">Install guide</a>
  </p>

  <img src="assets/screenshots/home.png" alt="Melophile Home view" width="100%" />
</div>

## Why Melophile

Most desktop music wrappers ship a full Chromium browser just to play audio. Melophile is compiled directly to a single Windows executable with `eframe`/`egui` and OpenGL (`glow`), so startup is fast and background memory stays small.

| What matters | How Melophile handles it |
| --- | --- |
| Low RAM and gaming-friendly playback | Minimizing to the System Tray drops cover textures, clears prefetch buffers, and trims Windows working-set RAM while audio continues. When unfocused on a second monitor, frame updates throttle down so games keep GPU priority. |
| Ready in Guest Mode | Play songs, build playlists, save likes, and tune the EQ without logging into a Google account. Your library and playback session save locally in SQLite and restore across restarts, including the current track, queue, playback position, and lyric scroll position. |
| Continuous audio engine | Direct streaming with automatic HLS fallback, random-access RAM caching, upcoming-track prefetch, gapless transitions, crossfade from 0 to 8 seconds, a 10-band equalizer with 6 presets, `-14 LUFS` loudness normalization, live output device switching, and local track downloads. |
| Synced lyrics with CJK romanization | Fetches word-synced and line-synced lyrics from Unison, Better Lyrics, LRCLIB, and Innertube. Click any line to seek, shift timing offsets when a track drifts, and turn on romanization for Japanese, Korean, and Chinese lyrics. |
| Native Windows integration | Frameless toolbar with Windows 11 rounded corners, hardware media keys, Windows SMTC flyout controls, System Tray menu, optional Discord Rich Presence, and built-in update checking with SHA-256 verification. |

## Interface preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/home.png" alt="Home view with mood filters and quick picks" width="100%" />
      <br /><sub>Home with mood chips and quick picks</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/explore.png" alt="Explore view with new releases, moods, trending, and videos" width="100%" />
      <br /><sub>Explore: new releases, moods, trending, and videos</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/karaoke.png" alt="Now Playing and synced karaoke lyrics" width="100%" />
      <br /><sub>Now Playing with synced karaoke lyrics</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/library.png" alt="Library with local playlists and liked songs" width="100%" />
      <br /><sub>Library, local playlists, and liked songs</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/screenshots/queue.png" alt="Up Next Queue with live drag-lift reordering" width="100%" />
      <br /><sub>Up Next Queue with live drag-lift reordering</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/screenshots/equalizer.png" alt="10-band Equalizer with presets and crossfade" width="100%" />
      <br /><sub>10-band Equalizer, presets, and crossfade</sub>
    </td>
  </tr>
</table>

## Inside every view

### Top toolbar and live search
A frameless 44px bar spans the top of the window with native Windows 11 rounded corners and drag-to-move/double-click-to-maximize support. It holds the Melophile Home button, back, forward, and refresh controls, a sidebar toggle, a Now Playing toggle (with an accent dot when music is playing), custom window buttons, and a centered search bar. Typing shows instant query and track suggestions with arrow-key navigation; pressing `Enter` opens the full search page with Songs, Videos, Albums, and Artists.

### Home
Mood filter chips (`All`, `Relax`, `Feel good`, `Focus`, `Romance`, `Commute`, `Sleep`) sit above Quick Picks, Recently Played, and curated shelves so you can switch listening moods without leaving the start page.

### Explore
Covers four sections from YouTube Music: New albums & singles, Moods & genres (color-coded tiles that open full track lists), Trending tracks with a one-click Play all button, and New music videos rendered in true aspect ratio.

### Library
Stores your local playlists, Liked Songs, and Play History in SQLite. Playlist cards automatically pick up the first track's cover art and song count, update live when tracks change, support rename/delete from the card menu, and let you drag tracks up and down with real-time slot shifting. You can also jump straight to your downloaded audio folder from the header.

### Queue
Shows the Up Next list with live drag-lift reordering, an animated slot indicator, a green dot marking tracks already cached in RAM, right-click actions to play or remove, and full Shuffle and Repeat (`Off`, `All`, `One`) state.

### Equalizer
Provides 10 vertical frequency bands (`32`, `64`, `125`, `250`, `500`, `1k`, `2k`, `4k`, `8k`, `16k` Hz) with 6 built-in presets (`Flat`, `Bass Boost`, `Vocal`, `Rock`, `Electronic`, `Jazz`), a `-14 LUFS` loudness normalization toggle, and crossfade control from `0.0s` to `8.0s`.

### Now Playing and lyrics
Slides up from the bottom player bar with high-resolution album art and synced lyrics (word-by-word when available, line-synced otherwise). Click any line to seek, adjust timing offset in milliseconds, toggle romanization for Japanese, Korean, and Chinese tracks, or launch with `--wgpu` for an animated DirectX 12 backdrop shader.

### Settings
Switch between five themes (`Midnight Dark`, `Riot Crimson`, `Dynamic Accent`, `Soft Clay Light`, `Windows Fluent`), turn on reduced motion, pick your audio output device live, configure minimize-to-tray and Discord Rich Presence, manually trim RAM cache, and check for app updates.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+K` or `Ctrl+F` | Focus the global live search bar |
| `Ctrl+B` | Collapse or expand the sidebar |
| `Alt+Left` / `Alt+Right` | Navigate back or forward |
| `Arrow Up` / `Arrow Down` | Move through live search suggestions |
| `Enter` | Submit search or play the selected suggestion |
| `Esc` | Close popovers and modals, or cancel an active drag |

## Download and install

Requirements: Windows 10 or Windows 11 (64-bit).

1. Open the [latest GitHub Release](https://github.com/MaulanaASetiawan/Melophile/releases/latest) and download `Melophile-Setup-<version>-x64.exe` (and `SHA256SUMS.txt` if you want to verify the file).
2. Optional checksum check in PowerShell:

   ```powershell
   Get-FileHash .\Melophile-Setup-<version>-x64.exe -Algorithm SHA256
   ```

   Confirm the printed hash matches the entry inside `SHA256SUMS.txt`.
3. Run the installer. Because the installer is not signed with a commercial code-signing certificate yet, Windows Defender SmartScreen may show a "Windows protected your PC" prompt with "Unknown publisher":
   - Confirm you downloaded the file from the official [GitHub Releases](https://github.com/MaulanaASetiawan/Melophile/releases/latest) page.
   - Click `More info` (or `Info selengkapnya` on Indonesian Windows).
   - Click `Run anyway` (or `Tetap jalankan`).
4. Launch Melophile from the Start Menu or Desktop shortcut.

## Updates, downloads, and GPU mode

- Melophile checks for new releases in the background and lets you review and install updates from **Settings -> Updates**. Downloaded installers are verified against `SHA256SUMS.txt` before running.
- Audio downloads are saved inside the `downloads` folder next to `melophile.exe`. If Melophile is installed in a read-only system directory, downloads fall back to `Music\Melophile`.
- Default rendering uses OpenGL (`glow`) to keep idle RAM and GPU usage low. Run `melophile.exe --wgpu` if you want the animated DirectX 12 shader backdrop in Now Playing.
