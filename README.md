<h1 align="center">Chaos Vray 6 For Maya - CPU and GPU Renderer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Chaos Vray 6 For Maya - offline renderer, V-Ray frame buffer, adaptive sampling, light caching</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Chaos Vray 6 For Maya on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">⚙️ Install Wizard for Windows</h2>

<p align="center">
  <a href="https://mooncoolcache.github.io/chaos-vray-6-for-maya/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds

* Offline CPU and GPU renderer for Maya with a live V-Ray frame buffer.
* Set up a scene, pick CPU or GPU, and render from the V-Ray toolbar.
* A finished render appears in the V-Ray frame buffer with sampling and light cache applied.

## First 3 clicks

1. Open Maya, then click V-Ray > V-Ray Frame Buffer to dock the render window.
2. In Render Settings, choose the V-Ray renderer and set Engine to CPU or GPU.
3. Click the Render button on the V-Ray toolbar to start the frame.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New scene |
| Ctrl+O | Open scene |
| Ctrl+S | Save scene |
| Ctrl+R | Open Render Settings |
| F9 | Render current frame |
| Shift+Q | Start V-Ray render |
| Alt+V | Toggle V-Ray frame buffer |
| Ctrl+Shift+P | Show V-Ray toolbar |
| L | Toggle light cache display |
| Ctrl+Shift+S | Save render output |
​
## Next steps

* **Output paths** - Set your render output folder and file format in Render Settings before batch rendering.
* **Light cache tuning** - Adjust light cache subdivs and sample size on a test frame to balance speed and noise.
* **VFB history** - Use V-Ray frame buffer history to compare render iterations side by side.

## FAQ

### Can I switch between CPU and GPU without reopening the scene?
Yes, the render engine can be changed in Render Settings at any time, though GPU mode requires a supported card and driver.

### Where do adaptive sampling settings live?
They sit in the V-Ray tab of Render Settings under Image Sampler, where you set min and max subdivs and noise threshold.

### Does the V-Ray frame buffer save render history between sessions?
The V-Ray frame buffer keeps a history of rendered frames you can compare, and history can persist depending on your settings.

## Notes

Chaos V-Ray is a trademark of Chaos Group. Maya is a trademark of Autodesk. This page is an independent quick-start reference and is not affiliated with either vendor.

<!-- m:5352b86019 -->
