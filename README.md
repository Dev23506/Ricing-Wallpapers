<div align="center">

# Ricing Wallpapers

**A curated collection of Static & Live wallpapers for Linux desktop ricing.**

[![Browse Gallery](https://img.shields.io/badge/Browse_Interactive_Gallery-7c8cff?style=for-the-badge&logo=githubpages&logoColor=0b0c10)](https://dev23506.github.io/Ricing-Wallpapers/) [![Deploy Status](https://img.shields.io/github/actions/workflow/status/Dev23506/Ricing-Wallpapers/pages.yml?style=for-the-badge&label=Gallery%20Build&color=22c55e)](https://github.com/Dev23506/Ricing-Wallpapers/actions) [![Repo Size](https://img.shields.io/github/repo-size/Dev23506/Ricing-Wallpapers?style=for-the-badge&color=1a1d27)](https://github.com/Dev23506/Ricing-Wallpapers) [![Last Commit](https://img.shields.io/github/last-commit/Dev23506/Ricing-Wallpapers?style=for-the-badge&color=1a1d27)](https://github.com/Dev23506/Ricing-Wallpapers/commits/main) [![Stars](https://img.shields.io/github/stars/Dev23506/Ricing-Wallpapers?style=for-the-badge&color=1a1d27)](https://github.com/Dev23506/Ricing-Wallpapers/stargazers)

</div>

<!-- Once your gallery is live, take a screenshot, save it as .github/preview.png, and uncomment the line below: <p align="center"> <a href="https://dev23506.github.io/Ricing-Wallpapers/"> <img src=".github/preview.png" alt="Ricing Wallpapers Gallery Preview" width="90%" /> </a> </p> -->

---

## Interactive Web Gallery

Skip digging through raw repository folders. Browse fast thumbnails, filter by **Static** or **Live**, inspect full-screen previews, and download original files in one click:

> **Live Gallery:** https://dev23506.github.io/Ricing-Wallpapers/

### Gallery Features

* **Lightweight Thumbnails:** Automatically generated `.webp` previews so you can browse smoothly without downloading massive 4K images or videos upfront.
* **Category Filters & Search:** Instantly filter between `All`, `Static`, and `Live`, search by name or format, sort by size, or shuffle the grid.
* **Full-Screen Lightbox:** Preview full-resolution stills and looping live videos with keyboard navigation (`←`, `→`, `Esc`).
* **Terminal-Friendly Downloads:** Download originals directly or copy a ready-to-run `curl` command from any wallpaper preview.

---

## Repository Structure

| Path | Description | Supported Formats |
| :--- | :--- | :--- |
| `Static/` | High-resolution still wallpapers | `.png`, `.jpg`, `.jpeg`, `.webp`, `.avif` |
| `Live/` | Animated & looping video wallpapers | `.mp4`, `.webm`, `.mkv`, `.gif` |
| `index.html` | Interactive web gallery frontend | HTML / CSS / JS |
| `.github/workflows/pages.yml` | Auto-thumbnailer & GitHub Pages deploy pipeline | GitHub Actions |

---

## Quick Usage on Linux

### Clone the Collection

Use a shallow clone (`--depth 1`) to skip Git history and save bandwidth:

```bash
git clone --depth 1 https://github.com/Dev23506/Ricing-Wallpapers.git
```

### Applying Static Wallpapers

* **Wayland (`swww`):**

  ```bash
  swww img Static/your-wallpaper.png --transition-type grow --transition-fps 60
  ```
* **Wayland (`swaybg`):**

  ```bash
  swaybg -i Static/your-wallpaper.png -m fill &
  ```
* **Hyprland (`hyprpaper`):**

  ```bash
  hyprctl hyprpaper preload "$PWD/Static/your-wallpaper.png"
  hyprctl hyprpaper wallpaper ",$PWD/Static/your-wallpaper.png"
  ```
* **X11 (`feh`):**

  ```bash
  feh --bg-fill Static/your-wallpaper.png
  ```

### Applying Live Wallpapers

* **Wayland (`mpvpaper`):**

  ```bash
  mpvpaper -o "no-audio loop" '*' Live/your-live-wallpaper.mp4
  ```
* **Wayland GIFs (`swww`):**

  ```bash
  swww img Live/your-animated-wallpaper.gif
  ```
* **X11 / Desktop Environments (GNOME, KDE, etc.):** Works great with [Hidamari](https://github.com/jeffshee/hidamari) or `xwinwrap` + `mpv`.

---

## How the Gallery Updates

Every push to `main` automatically triggers the **Build & Deploy Wallpaper Gallery** GitHub Action:

1. Scans `Static/` and `Live/` for supported image and video files.
2. Generates compressed 640px `.webp` thumbnails (using Pillow and FFmpeg) and builds a `manifest.json` index with resolutions and file sizes.
3. Publishes the built site directly to GitHub Pages without committing generated files back to `main`.

---

## Credits & Removal

All wallpapers in this repository are collected from around the web for personal Linux ricing setups, and full credit belongs to their respective artists and creators.

If you are the original creator of any wallpaper here and would like it credited or removed, please open an [issue](https://github.com/Dev23506/Ricing-Wallpapers/issues) and it will be addressed promptly.
