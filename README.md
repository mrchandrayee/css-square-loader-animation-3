# CSS Square Loader Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-square-loader-animation-3/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

Responsive standalone project based on the uploaded screen recording titled **CSS Square Loader Animation**.

## Included loader demos
- Loader 04 — rotating square border
- Loader 05 — bouncing orange square
- Loader 06 — expanding square outline
- Loader 07 — morphing rounded square
- Grid Pulse — four pulsing squares
- Orbit Square — orange square rotating around a dashed circular path
- Loader 10 — 3D fold cube

Each card shows a live CSS animation and its CSS snippet in a dark code panel.

## Run
Open `index.html` directly in a modern browser, or:
```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000.

## Source fidelity
The video title and visible code details were used:
- `.loader4`: 80px square, 6px `#333` border, `#ff6b00` top border, `spin 1s linear infinite`
- `.loader5`: 70px square, orange `#ff6b00`, `bounce .8s infinite`
- `.loader6`: 80px square, 5px orange border, `expandSquare 1.5s`; keyframe scales from 1 to 1.8 and fades out
- `.loader7`: 80px orange square, `morphSquare 1.2s`; border radius morphs to 25px and rotates 180deg at 50%
- `.grid-loader span`: `gridPulse 1s infinite`; scale .5 / opacity .3 to scale 1 / opacity 1
- `.orbit-square`: 22px square, absolute, top -10px, left 48px; orbit keyframe rotates 360deg
- `.loader10`: 80px orange square, `foldCube 1.5s infinite`, `transform-style: preserve-3d`

The recording shows CSS snippets and live previews rather than a complete original repository. Visible values are retained where readable; the rest is a working reconstruction. No libraries or build step required.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
