# AR Fruit: Separation Techniques — Grade 6 (Thai)

This is a WebAR (markerless WebXR) educational prototype: a Fruit-Ninja style game that teaches separation techniques (การแยกสาร) for Grade 6 Thai students.

Features
- Markerless plane detection (WebXR hit-test) — place a play area on a real-world surface.
- 3D fruit models (glTF); swap to sliced-halves model on slice (fallback pop animation if halves not supplied).
- Combo scoring for quick multiple slices.
- Classroom-friendly Thai UI and short explanations for each technique.
- Timed quiz mode (5 questions), per-student local tracking stored in `localStorage`, local leaderboard.
- Thai audio: Web Speech API TTS and optional support for human-recorded MP3s.

Requirements & compatibility
- Chrome for Android with WebXR + "AR" support is recommended.
- Must be served over HTTPS (GitHub Pages works).
- Desktop browsers will not run full AR (the page will not enter AR if WebXR not supported).

How to set up
1. Create a repository on GitHub (e.g., `yourname/ar-fruit-separation`) and enable GitHub Pages on the repo's `main` branch (or `gh-pages`).
2. Add the files from this project (index.html, README.md).
3. Add assets:
   - Place glTF models under `assets/models/`: `avocado_whole.glb`, `avocado_halves.glb`, `banana_whole.glb`, etc.
   - You can get free glTF samples from Khronos: https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0
   - If you don't have sliced-halves models, the game will use a fallback pop/remove animation.
   - Optional audio files for human recordings under `assets/audio/` using file names in the techniques array.
4. Commit & push, then wait for GitHub Pages to publish.

Notes on models
- Good sample: Avocado (Khronos sample)
  - Whole (example): https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Models/master/2.0/Avocado/glTF-Binary/Avocado.glb
- For best sliced animations, provide two-glTF model with halves or a single GLB that contains two named meshes the script can animate. If you cannot create sliced models right away, play with the fallback behavior.

Local testing
- You can test locally over HTTPS (e.g., using `mkcert` + a local static server) but easiest is to push to GitHub Pages.

Want me to push to your GitHub?
- I can create/update files in an existing repository for you. If you want that, please reply with the repository name in `owner/repo` format (the repo must already exist) and confirm I should add the files. I will not create a new repo — only push files to an existing one you name.

Improvements I can make (next if you want)
- Add polished fruit models + pre-made sliced halves and particle VFX.
- Add combo visual effects, sound fx, and per-level progression.
- Multi-user analytics export (CSV) or networked scoreboard.
- Human-recorded audio upload and fallback caching.

License & credits
- This demo code is MIT; models / audio you add keep their original licenses — please ensure you follow model/source licensing.
