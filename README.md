<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <img src="docs/logo-light.svg" alt="Instralize logo mark" width="56" align="absmiddle">
  </picture>
  &nbsp;Instralize
</h1>

<h4 align="center">Trace algorithms. Inspect every operation.</h4>

<p align="center">
  An <b>interactive algorithm visualizer</b> for <i>learning through execution traces</i>.
  It uses <code>React</code> and <code>TypeScript</code> to animate sorting, searching, and recursion steps.
  Explore built-in algorithms or run supported sorting code in Code Lab.
</p>
<p align="center"><sub>Open source · MIT License · Local browser workspace</sub></p>

<p align="center">
  <img alt="TypeScript 5.9" src="https://img.shields.io/badge/TypeScript-5.9-555555?style=for-the-badge&logo=typescript&logoColor=white&labelColor=3178C6">
  <img alt="React 19.2" src="https://img.shields.io/badge/React-19.2-555555?style=for-the-badge&logo=react&logoColor=black&labelColor=61DAFB">
  <img alt="Tailwind CSS 4.3" src="https://img.shields.io/badge/Tailwind_CSS-4.3-555555?style=for-the-badge&logo=tailwindcss&logoColor=white&labelColor=06B6D4">
  <img alt="Vite 7.3" src="https://img.shields.io/badge/Vite-7.3-555555?style=for-the-badge&logo=vite&logoColor=white&labelColor=646CFF">
</p>

<p align="center">
  <img src="docs/preview.png" alt="Instralize workspace with algorithm, input, visualization, and execution map nodes" width="90%">
</p>
<p align="center"><sub><i>The workspace connects inputs, algorithm traces, visualizations, and execution maps on an infinite canvas.</i></sub></p>

### What problem does it solve?

Reading an algorithm is not enough to see how each comparison, swap, recursive call, or return changes state. Students and developers need a way to inspect those intermediate operations without manually instrumenting every implementation. Instralize generates trace frames for built-in algorithms and displays the operation text, nearby steps, metrics, and resulting state while playback controls move through the run.

### Features

- **Algorithm explorer**<br>Runs sorting, searching, Fibonacci, factorial, and Tower of Hanoi visualizations.
- **Trace playback**<br>Plays, pauses, seeks, replays, and steps through recorded algorithm frames.
- **Execution inspector**<br>Explains operations, nearby steps, metrics, and recursion state for the current frame.
- **Canvas workspace**<br>Connects algorithm, input, visualization, and execution map nodes on an infinite canvas.
- **Code Lab**<br>Runs supported sorting functions in a dedicated Web Worker without `eval` or `Function`.
- **Code tracing**<br>Highlights executed lines and exposes variables, call stacks, and temporary arrays.
- **Workspace settings**<br>Remembers minimap, dot grid, snap-to-grid, and animated-link preferences locally.
- **Accessible motion**<br>Pairs operation colors with text and respects reduced-motion preferences.

### Usage

Start the Vite development server, then choose Explore or Code Lab from the floating Studio panel.

#### Run the main workflow

```bash
npm run dev
```

In Explore, add an algorithm, input, visualization, or execution map node, then use the playback controls to inspect the generated trace. In Code Lab, choose a starter sorting example, edit `function sort(arr)`, and run it to inspect the recorded array frames.

### Architecture

```mermaid
flowchart LR
  Browser[Browser] --> App[App.tsx]
  App --> Explore[Explore workspace]
  App --> CodeLab[Code Lab]
  App --> Panel[Studio panel]
  Explore --> Algorithms[Algorithms]
  Explore --> Playback[Playback]
  Explore --> Visualizations[Visualizations]
  CodeLab --> Interpreter[AST interpreter]
  Interpreter --> Worker[Dedicated Web Worker]
  CodeLab --> Playback
  Playback --> Visualizations
  Panel --> Settings[(localStorage)]
  App --> Settings
```
<p align="center"><sub><i>Source: <code>docs/diagrams/architecture.mmd</code>. The app coordinates Explore and Code Lab, which share playback and visualization modules.</i></sub></p>

### Project structure

```text
Instralize/  # React algorithm visualizer project
├── .claude/        # Claude project configuration
├── .figma/         # Figma project assets
│   └── make/       # Figma Make workspace files
├── docs/           # README assets and architecture diagram
│   └── diagrams/   # Mermaid architecture sources
├── e2e/            # Playwright production browser tests
├── public/         # Static application assets
├── src/            # Application source code
│   ├── app/        # Workspace composition and canvas nodes
│   ├── features/   # Algorithm visualizer feature modules
│   └── shared/     # Reusable canvas and interface primitives
├── LICENSE
├── README.md
├── package.json
├── tsconfig.json
└── vite.config.ts
```

### Getting started

#### Prerequisites

Install Node.js and npm.

#### Clone and run

```bash
git clone https://github.com/Aicyraa/Instralize.git
cd Instralize
npm install
npm run dev
```

#### Build and lint

```bash
npm run build
npm run lint
```

#### Run the tests

```bash
npm test
```

For browser flows against the production build, install Playwright Chromium and run `npm run test:e2e`.

### Contributors

<a href="https://github.com/Aicyraa/Instralize/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Aicyraa/Instralize" alt="Instralize contributors">
</a>

### License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
