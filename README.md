# GABY — Voice-Driven 3D Design Studio

GABY is a desktop-first web studio that turns spoken or typed descriptions into editable 3D models **step by step**. Watch each design step animate into the viewport, pause or jump between steps, inspect and edit individual part parameters, and refine models with follow-up commands in **English**, **Tamil (தமிழ்)**, and **Tanglish**.

## Key Features

- **Voice & Text Input**: Browser microphone capture using the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) with live interim transcript display, confidence readout, and full text-command fallback.
- **Multilingual Recognition**:
  - **Auto (`en-IN`)**: Smoothly handles English and Tanglish (romanized Tamil / mixed Tamil + English).
  - **English (`en-US`)**: Optimized for English design & edit phrases.
  - **Tamil (`ta-IN`)**: Recognizes spoken Tamil script commands such as `ஒரு நாற்காலி உருவாக்கு` and `நிறத்தை மாற்று`.
  - **Tanglish (`en-IN`)**: Recognizes mixed commands such as `Oru simple naarkali pannu`, `Kalai kuttaiya akku`, and `Blue color maathu`.
- **Graceful Unclear Speech Handling**: Displays what was heard and prompts for clarification with quick suggestions instead of silently creating unrelated geometry.
- **Step-by-Step Incremental 3D Build**:
  - Multi-step blueprints for **chairs, tables, cups/mugs, cutaway rooms, table lamps, bookshelves, sofas, beds**, and **basic primitives** (box, sphere, cylinder, cone, torus).
  - Playback controls: **Pause / Resume**, **Step Back**, **Step Forward**, **Jump to Step**, and **Finish All**.
  - Parametric edits keep objects grounded (e.g., *"Make the legs shorter"* shrinks the legs and lowers the seat, apron, and backrest cleanly to avoid floating parts).
- **Interactive 3D Viewport (Three.js)**:
  - Orbit, pan, zoom, camera presets (`Iso`, `Front`, `Top`, `Side`, `Reset`), grid & wireframe toggles.
  - Click any 3D part to edit position, dimensions, rotation, color, roughness, metalness, and opacity in the **Inspector** panel.
  - Undo, redo, reset, duplicate, delete, and add primitive controls.
- **Export & Local Persistence**:
  - Export models to **GLB (`.glb`)**, **OBJ (`.obj`)**, or editable **GABY Project JSON (`.gaby.json`)**.
  - Save, reopen, import, and delete projects locally via browser `localStorage`.

## Local Demo Mode vs External AI Service

GABY works **100% offline with zero credentials** in **Local Demo Mode**, powered by the deterministic multilingual parser in [`src/engine/commandParser.ts`](src/engine/commandParser.ts).

To connect an optional external LLM for broader free-form phrasing:
1. Open **Settings** (gear icon in the top-right bar).
2. Switch **Command Interpretation Engine** to **External AI API**.
3. Enter an OpenAI-compatible **API Base URL**, **Model**, and **API Key** (no secrets are hard-coded; keys entered here stay only in your browser's `localStorage`).
4. For production deployments, point **API Base URL** to your own server-side proxy so API keys are never exposed in client browsers.

The integration interface lives in [`src/engine/aiProvider.ts`](src/engine/aiProvider.ts).

## Setup & Run

### Prerequisites
- Node.js 18+ (tested with Node v24)
- npm 9+
- Desktop browser with WebGL support (Chrome, Edge, or Safari on macOS recommended for voice input)

### Install & Start

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (default: `http://localhost:5173`).

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm run build` | Type-check and build production bundle into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run test:parser` | Run automated checks on English, Tamil, Tanglish, step-execution, and clarification logic |

## Enabling Microphone Access on macOS

1. Open **System Settings → Privacy & Security → Microphone** and ensure your browser (Chrome, Edge, or Safari) is turned **ON**.
2. Click the lock/tune icon in your browser address bar and set **Microphone** to **Allow**.
3. Reload GABY and click the microphone button.

If microphone access is blocked or unsupported (e.g., Firefox), GABY clearly indicates the state and provides the text command box with identical functionality.

## Example Commands

**Starter objects:**
- `Create a simple chair`
- `Build a walnut wooden table`
- `Make a white coffee cup`
- `Design a simple cozy room`
- `ஒரு நாற்காலி உருவாக்கு` *(Tamil)*
- `Oru chinna room design pannu` *(Tanglish)*

**Follow-up refinements:**
- `Make the legs shorter`
- `நிறத்தை மாற்று` *(Tamil — cycles material color)*
- `Add armrests`
- `Blue color maathu` *(Tanglish)*
- `Kalai kuttaiya akku` *(Tanglish)*
- `Add a cup on the table`
- `Rotate 45 degrees`
- `Make it brushed steel`
