# NeonRider Arcade

A pure frontend rendering of a retro 1980s arcade cabinet shell built entirely out of semantic HTML5 and vanilla CSS3. This interface uses advanced CSS transformation matrices, 3D perspective distortion, flickering neon text drops, and custom scanline overlays to accurately replicate a classic physical CRT gaming machine completely inside a modern browser window.

## Overview & Value Proposition

Most frontend UI challenges focus on flat component layouts or standard card patterns. NeonRider Arcade is an exploration of skeuomorphic UI engineering. It provides a visual template for retro-gaming dashboards, emulator frontends, or interactive web portfolios. By relying solely on CSS box-shadow stacks, perspective properties, and keyframe intervals, it avoids the heavy overhead of large Canvas engines or WebGL frameworks for rendering immersive UI shells.

## Key Features

* **CRT Screen Matrix simulation:** Emulates classic cathode-ray monitors using CSS linear-gradient layering for micro-scanlines paired with an organic inner shadow bezel depth.
* **Pseudo-3D Perspective Layers:** Uses `transform: perspective() rotateX()` on individual structural blocks (marquee, screen housing, control deck) to fake physical depth and viewing angles.
* **Animated Light Flux:** A complex CSS keyframe system mimicking imperfect physical neon gas firing, causing realistic random title flickers and blinking coin buttons.
* **Interactive Mechanical Inputs:** Fully styled joystick components and interactive active-state buttons mapping natural physics clicks via translate transforms.

## Tech Stack Breakdown

* **Structure:** HTML5 Semantic Layout
* **Styling:** CSS3 (Custom Grid/Flex Foundations, CSS Variables, Hardware-Accelerated 3D Transform Properties)
* **Typography:** Google Fonts ('Press Start 2P' vector-mapped retro typeface)

## Quick Start (Web-Based)

You can launch and view this project entirely inside your browser without configuring local build chains.

### 1. Using GitHub Codespaces
1. At the top right of this repository page, click the green **<> Code** button.
2. Select the **Codespaces** tab.
3. Click **Create codespace on main**.
4. Once the web container loads, run a web server preview or simply right-click `index.html` and use a built-in preview extension.

### 2. Quick Local Check
If you want to view it on your local machine, clone the repository or download the zip archive, and open the `index.html` file in any modern web browser (Chrome, Edge, Firefox, or Safari). No dependencies, compilation, or web servers are required.

## Project Structure

```text
neonrider-arcade/
├── .github/
│   └── workflows/
│       └── ci.yml       # Automates code structure validation
├── .gitignore           # Strips system metadata
├── LICENSE              # MIT Open-Source Authorization
├── README.md            # Technical documentation
├── index.html           # Structural markup for arcade layout
└── style.css            # Skeuomorphic 3D rendering engine
```

## Roadmap
[ ] Add JavaScript event listeners to button states for custom mechanical sound effects (.mp3).

[ ] Integrate a retro canvas-based mini-game (like Snake or Pong) directly inside the .crt-screen wrapper.

[ ] Add a full-screen toggle mode that morphs the outer bezel into an immersive first-person cabinet environment.
