# Voxel Creations 🧱

3D models in a LEGO style, made entirely in **Python**. Every flower, car panel and star facet is built from thousands of tiny cubes (voxels), then lit and spun in real time with OpenGL.

| Lily Bouquet | Showroom Car | Officer Star |
|:---:|:---:|:---:|
| ![bouquet](assets/bouquet/bouquet_spin.gif) | ![car](assets/car/car_spin.gif) | ![star](assets/star/star_spin.gif) |

---

## 💐 Lily Bouquet

A bouquet of stargazer, white and pink lilies with buds, baby's breath, long leaves, a pleated paper wrap and a satin bow, built from about 170,000 cubes.

**How it evolved:**

![progress](assets/bouquet/progress.png)

| Version | What changed |
|---|---|
| v1 | First bouquet: roses and daisies with flat colors |
| v2 | Switched to lilies, but the petals were too chunky to read |
| v3 | Added real lighting and ambient occlusion |
| Final | Doubled the resolution, with petals that have colored veins, spots and wavy edges |

| Stargazer | White | Pink |
|:---:|:---:|:---:|
| ![](assets/bouquet/stargazer.png) | ![](assets/bouquet/white.png) | ![](assets/bouquet/pink.png) |

![close-up](assets/bouquet/closeup.png)

---

## 🚗 Showroom Car

An original sports sedan on a showroom turntable, with slim LED headlights, a full-width tail-light bar, two-tone 10-spoke wheels, red brake calipers, tinted glass and chrome trim. You can switch between 4 paint colors while it spins.

| Gunmetal | Racing Red |
|:---:|:---:|
| ![](assets/car/gunmetal.png) | ![](assets/car/red.png) |

---

## ⭐ Officer Star

A faceted military-style star with two-tone gold arms, a raised center boss, a pulsing golden halo and twinkling sparkles. It sits on a velvet and wood display stand and comes in gold, silver and bronze finishes.

![star](assets/star/star_glow.png)

---

## ⚙️ How it works

1. **Shape:** math decides whether each point in space belongs to the model (inside the star? part of a petal?) and gives it a color.
2. **Meshing:** only the cube faces you can actually see get drawn, which keeps it fast.
3. **Ambient occlusion:** every corner is darkened slightly based on its neighbors, which gives the soft depth between bricks.
4. **Lighting:** a warm key light, a cool fill light and a metallic shine.
5. **Animation:** the scene is redrawn 60 times a second at a slightly different angle, which makes it spin.

**Built with:** Python 3.15 · pygame-ce · PyOpenGL · NumPy · VS Code

---

## 🛠️ Behind the scenes: from zero to running

Getting Python running on a fresh Windows laptop and launching the project from VS Code:

| Step | |
|---|---|
| 1. No Python on the machine yet | ![](guide/01_python_not_found.jpg) |
| 2. Downloaded the official 64-bit installer from python.org | ![](guide/02_download_installer.jpg) |
| 3. **Verified the SHA-256 checksum** against the one python.org publishes, before running the installer | ![](guide/03_sha256_verified.png) |
| 4. Installed Python | ![](guide/04_setup_successful.jpg) |
| 5. Confirmed the install with `py --version` | ![](guide/05_python_version.jpg) |
| 6. Installed the libraries with `py -m pip install pygame-ce PyOpenGL numpy` | ![](guide/06_pip_install.jpg) |
| 7. Opened the project in VS Code, which detected Python 3.15 | ![](guide/07_vscode_python315.jpg) |
| 8. ⚠️ The default ▶ button (Code Runner) failed because Python wasn't on PATH | ![](guide/08_code_runner_error.jpg) |
| 9. ✅ Fix: use the dropdown next to ▶ and choose **Run Python File** | ![](guide/09_run_python_file.jpg) |
| 10. Code on the left, live 3D model on the right | ![](guide/10_running_in_vscode.jpg) |

---

## 📩 Want the code?

The code is **free for my followers** 🌸

1. Follow me on Instagram [@LENDA_ALM](https://www.instagram.com/lenda_alm/)
2. Send me a DM, and I'll send you the code
3. If you make something with it and post it, tag me ✨

---

## 👩‍💻 Creator

**Lenda Almalki · ليندا المالكي**
Cybersecurity student

[![Instagram](https://img.shields.io/badge/Instagram-@LENDA__ALM-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/lenda_alm/)
[![TikTok](https://img.shields.io/badge/TikTok-@LOLIA__I-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@lolia_i)

---

© 2026 Lenda Almalki. All rights reserved. The images, animations and designs in this repository may not be copied, reposted or used commercially without written permission. See [LICENSE](LICENSE).
