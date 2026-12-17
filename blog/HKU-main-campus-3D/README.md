<div align="center">
  <h1>HKU 3D Map · Main Campus</h1>
  <p><strong>An editable 3D reconstruction of The University of Hong Kong’s Main Campus</strong></p>
  <p>Blender source scenes · GLB models · Open for community refinement</p>
  <p><strong>Created by <a href="https://github.com/knowzou">Difan Zou</a></strong></p>
  <p>
    <a href="https://www.blender.org/"><img alt="Blender 5.3+" src="https://img.shields.io/badge/Blender-5.3%2B-EA7600?logo=blender&logoColor=white"></a>
    <img alt="3D assets" src="https://img.shields.io/badge/Assets-BLEND%20%2B%20GLB-245B4A">
    <img alt="Large files managed with Git LFS" src="https://img.shields.io/badge/Large%20files-Git%20LFS-4B6B88?logo=gitlfs&logoColor=white">
    <a href="LICENSE-MODEL.md"><img alt="Model terms" src="https://img.shields.io/badge/Model%20terms-mixed%20sources-8064A2"></a>
  </p>
</div>

<p align="center">
  <a href="#visual-tour">Visual tour</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#scenes-and-models">Scenes and models</a> ·
  <a href="#refine-with-gpt-63">Refine with GPT-6.3</a> ·
  <a href="#credit-and-citation">Credit and citation</a>
</p>

## Visual Tour

### Main campus panorama

Rendered directly from `blender/scenes/hku-main-campus.blend` (animation frame 1), showing the campus in its wider terrain context.

![Aerial panorama of the HKU Main Campus 3D reconstruction](previews/campus-panorama.jpg)

### Main campus · architectural detail

Rendered directly from `blender/scenes/hku-main-campus.blend` (animation frame 700), with the University Street terraces, elevated walkways, and surrounding building façades in view.

![Detailed oblique view of HKU Main Campus buildings and elevated walkways](previews/main-campus.jpg)

### University Street · escalator and promenade

A street-level view of the covered escalators and glazed canopy along University Street.

![Close view from the University Street escalator](previews/university-street.jpg)

## Project at a Glance

| Editable scenes | Web and exchange models | Git LFS download | Author |
|---:|---:|---:|---|
| 3 Blender scenes | 3 GLB models | 1,170.5 MiB total | Difan Zou |

The project is an editable starting point for campus visualization and community-led refinement. It is not a survey-grade model. Reference photographs, finished videos, review renders, and the large offline HTML export are not included.

## Get Started

The `.blend` and `.glb` files are stored with **Git LFS**. A full checkout downloads about **1.14 GiB** of model assets.

```sh
git lfs install
git clone https://github.com/knowzou/HKU-3D-MAP-MainCampus.git
cd HKU-3D-MAP-MainCampus
git lfs pull
```

Open a `.blend` file in **Blender 5.3 or later**. Textures used by the delivered Blender scenes are packed into the project files.

## Scenes and Models

| Scene | Blender source | GLB export | Best for |
|---|---|---|---|
| Campus overview | [`campus-overview.blend`](blender/scenes/campus-overview.blend) | [`campus-overview.glb`](models/glb/campus-overview.glb) | Lightweight campus context and quick experiments |
| Main campus | [`hku-main-campus.blend`](blender/scenes/hku-main-campus.blend) | [`hku-main-campus.glb`](models/glb/hku-main-campus.glb) | Detailed campus scene and animated aerial camera |
| University Street | [`university-street.blend`](blender/scenes/university-street.blend) | [`university-street.glb`](models/glb/university-street.glb) | Upper and lower levels, escalators, and camera animation |

Blender scenes are the editable source assets. GLB exports are intended for exchange and web viewing; Blender-specific materials, modifiers, and animation behavior may not transfer exactly. Building IDs and coordinate information are documented in [`metadata/`](metadata/).

## Open the Web Viewer

A starter Three.js viewer is included at [`viewer/index.html`](viewer/index.html). After downloading the GLB files, start a local server from the repository root. The viewer opens with the lightweight campus overview already loaded; select another scene to switch models:

```sh
python3 -m http.server 8000
```

Open <http://localhost:8000/viewer/> in a browser. Do not open the HTML file directly with `file://` or use GitHub’s source preview; the page must be served over HTTP. The viewer loads GLB files as separate assets and fetches Three.js from a CDN, so an internet connection is required. Blender creates and exports the model; the web viewer is implemented separately and loads the GLB.

## Render a Camera Animation

Open a scene in Blender and check **Output Properties** for the resolution, frame rate, frame range, and output location. Select **Render → Render Animation**, or render from a terminal:

```sh
blender -b blender/scenes/hku-main-campus.blend -a
```

The scene’s output settings determine the render configuration. Use FFmpeg separately to encode rendered frames as MP4. Results can vary with Blender version, render engine, hardware, and settings; the project does not promise a byte-for-byte or pixel-identical recreation of previously rendered videos.

## Refine with GPT-6.3

For AI-assisted modeling, rendering, or viewer work, use **GPT-6.3 with access to the local repository, terminal, and Blender**. Ask it to inspect the actual files and project notes before editing. A model without local file and application access cannot open or modify the Blender scenes directly.

<details>
<summary><strong>Copy the project prompt</strong></summary>

```text
You are working locally in the repository “HKU 3D Map — Main Campus”. You have access to the repository files, terminal, and Blender. Use GPT-6.3-level reasoning and inspect the actual files before making changes.

First read:
- README.md
- LICENSE-MODEL.md, NOTICE.md, and ASSET-LICENSES.csv
- metadata/coordinate-system.md
- metadata/buildings.csv and metadata/anchors.json
- metadata/provenance/final-model-notes.md

Then:
1. Identify the Blender version, scene contents, object naming, materials, packed textures, cameras, animation, render settings, and relevant building IDs. Verify these from the files; do not infer missing details.
2. Work on a copy of the selected scene. Never overwrite the original .blend or GLB files. Keep generated scripts, logs, and renders in a separate local working/output folder.
3. [Describe the building, route, visual refinement, video, or web viewer you want.] Use only reference images or datasets that I provide or that have terms permitting the intended use. Record source URLs, access dates, rights notes, and what each source supports. Do not copy reference photos into the public asset package unless redistribution is allowed.
4. For Blender changes, write a repeatable Blender Python script, run it with the installed Blender version, save a new .blend file, and render preview frames before producing a full video. For a web viewer, load the appropriate GLB as a separate asset; do not embed the large model inside a single HTML file.
5. Compare previews against the supplied reference material and the existing scene. Correct visible issues before final rendering. Do not claim survey accuracy or visual details that the evidence does not establish.
6. At the end, report the files created, commands and software versions used, render settings, checks performed, remaining limitations, and any source or license questions. Preserve the CSDI and third-party attribution requirements in NOTICE.md.
```

</details>

## Project Layout

```text
blender/scenes/       Editable Blender scenes
blender/scripts/      Export and helper scripts
models/glb/           GLB exchange and web-viewing models
metadata/             Building IDs, anchors, coordinates, and provenance
references/            Source and rights metadata; original photos are not included
previews/              README preview images
viewer/                Starter Three.js viewer
releases/              SHA-256 checksums for the six model files
```

## Credit and Citation

**Please credit the creator when you reuse or adapt the project’s model assets.** Original geometry and edits are offered under CC BY 4.0 only to the extent the project authors control those rights. That license requires attribution, a link to the license, and an indication of changes. The scenes also contain separately governed source material, so retain the relevant notices and follow each upstream source’s terms.

Suggested credit for a render, presentation, or adapted model:

> HKU 3D Map — Main Campus by Difan Zou, https://github.com/knowzou/HKU-3D-MAP-MainCampus. Original project contributions licensed under CC BY 4.0 where applicable. Changes: [describe changes]. Third-party data and materials remain subject to their own terms; see NOTICE.md.

For academic or technical work, cite the repository:

```bibtex
@software{zou_hku_3d_map_main_campus,
  author  = {Difan Zou},
  title   = {HKU 3D Map — Main Campus},
  url     = {https://github.com/knowzou/HKU-3D-MAP-MainCampus},
  version = {1.0.0},
  date    = {2026-12-16}
}
```

The scenes combine original project geometry with Hong Kong Government spatial data and third-party materials. Before reusing or redistributing assets, read [`LICENSE-MODEL.md`](LICENSE-MODEL.md), [`NOTICE.md`](NOTICE.md), and [`ASSET-LICENSES.csv`](ASSET-LICENSES.csv). Preserve the [CSDI source attribution and terms](https://portal.csdi.gov.hk/csdi-webpage/doc/TNC) when redistributing models that include CSDI data. This project’s license does not relicense underlying government data or third-party materials. Photograph metadata records provenance only; it does not grant rights to the photographs.

This is an independent community project. It is not affiliated with or endorsed by The University of Hong Kong or the Government of the Hong Kong Special Administrative Region, and it is not a surveying product. See [`final-model-notes.md`](metadata/provenance/final-model-notes.md) for model scope and known limitations.

## Contributing

Improvements to geometry, labels, coordinates, materials, and documentation are welcome. Follow [`CONTRIBUTING.md`](CONTRIBUTING.md) and include the affected area, supporting sources, and applicable rights information with each contribution.
