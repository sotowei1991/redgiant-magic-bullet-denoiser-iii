<h1 align="center">Redgiant Magic Bullet Denoiser Iii - Video Noise Reduction Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Redgiant Magic Bullet Denoiser Iii - video denoiser, temporal noise reduction, grain removal, GPU rendering</i></p>

<p align="center"><img src="./assets/cover.png" alt="Redgiant Magic Bullet Denoiser Iii on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Setup Assistant</h2>

<p align="center">
  <a href="https://sotowei1991.github.io/redgiant-magic-bullet-denoiser-iii/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A video noise reduction plugin for Windows editors with temporal denoising and GPU-accelerated rendering.
* You load a noisy clip, pick a noise profile, and preview the cleaned result in real time.
* After you press Render, the plugin writes a denoised clip back to your project bin.

## First 3 clicks

1. Click **Effect > Magic Bullet Denoiser III** to apply the plugin to your selected clip.
2. Open the **Noise Profile** dropdown and choose the preset that matches your footage (Low Light, High ISO, or Grain).
3. Press **Ctrl+R** to render a preview frame and confirm the noise is gone before full export.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+S | Save project |
| Ctrl+R | Render preview frame |
| Ctrl+E | Export denoised clip |
| Ctrl+D | Duplicate denoiser effect to next clip |
| Ctrl+Shift+P | Open noise profile panel |
| Space | Play or pause timeline preview |
| Ctrl+Z | Undo last adjustment |
| Ctrl+Shift+R | Reset denoiser settings to default |
| F5 | Refresh GPU render cache |
​
## Next steps

* **Build a custom noise profile** - Sample a clean patch of your footage and save it as a reusable profile.
* **Batch denoise a sequence** - Queue multiple clips and render them in one GPU pass.
* **Tune temporal strength** - Balance denoise amount against motion smear on fast-moving shots.

## FAQ

### Does Denoiser III work on footage shot above 6400 ISO?
Yes, the High ISO profile is built for that range, and you can raise temporal strength while keeping the grain slider low.

### Can I denoise without a GPU?
The plugin falls back to CPU rendering, but preview and export times increase sharply on long clips.

### How do I stop motion smear on fast pans?
Lower the temporal denoise slider and switch to the per-frame spatial mode for shots with heavy camera movement.

## Notes

Magic Bullet Denoiser III is a trademark of Red Giant, now part of Maxon. This page is an unofficial quick-start reference and is not affiliated with or endorsed by Maxon.

<!-- m:680555bf1c -->
