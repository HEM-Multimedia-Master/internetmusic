2026-11-20
# Class #02 — Modules & The Agent Ecosystem

## Key Outcomes

- **Outcome:** Transitioned from the monolithic "1-file app" paradigm to **Modular Architecture (ES Modules)** without introducing complex build steps or terminal dependencies.
- **Outcome:** Refactored a monolithic Web Audio instrument into decoupled modules: `index.html` (structure), `style.css` (presentation), `synth.js` (Web Audio DSP / audio logic), and `main.js` (orchestration and events).
- **Outcome:** Understood the conceptual evolution of Component-Based Architectures (from jQuery to React/Vue and modern bundlers like Vite) and mapped it directly to modular synthesis (Eurorack, Max/MSP subpatchers `[p]` and `[bpatcher]`).
- **Outcome:** Demystified the commercial landscape of AI agents (November 2026): subscriptions vs. pay-per-token API, Claude vs. OpenAI vs. Gemini vs. DeepSeek, open models, and what it takes to build a custom agent.

---

## Decisions Made

- **Decision:** Keep the development environment **100% build-free and zero-install** for today's online session: native ES Modules (`<script type="module">`) served via **Live Server** in VS Code. Avoid `npm`, bundlers, or Vite setup friction during remote classes.
- **Decision:** Establish a strict separation of concerns for agentic generation: instruct AI agents (Copilot / Claude / ChatGPT) to modify single modules independently, reducing prompt hallucination and code regression.
- **Decision:** Provide students with a clear cost/benefit guide for AI subscriptions: leverage the **GitHub Student Developer Pack** (free Copilot Pro) and **Google AI Studio** free quotas before committing to paid $20/month tiers.

---

## Technical Concepts Covered

### 1. From 1-File Apps to Modular Code (ES Modules)
- **The Monolith Dilemma:** In a 1-file HTML app, markup, styling, Web Audio graphs, and UI event listeners share the same file. Beyond 200 lines, AI prompts become brittle and code maintenance collapses.
- **Native ES Modules (No Bundler Needed):**
  - Declaring a module: `<script type="module" src="main.js"></script>`
  - Exporting capabilities: `export function createVoice(audioCtx) { ... }`
  - Importing dependencies: `import { createVoice } from './synth.js';`
- **Component Anatomy in Music:**
  - **State:** Values that change (frequency, gain, filter cutoff, tempo).
  - **View:** HTML/Canvas/SVG representation.
  - **Behavior/DSP:** Web Audio nodes and math.
  - Analogous to Max/MSP:
    - `synth.js` = Subpatcher `[p synth_voice]` or Abstraction `[bpatcher]`.
    - `main.js` = The top-level patch routing cables between abstractions.

### 2. Historical & Architectural Context (Component-Based Architectures)
- **jQuery Era (2006):** Direct DOM manipulation.
- **MVC Era (2010–2012):** Backbone, AngularJS, Ember.
- **Component Revolution (2013–2016):** React, Vue, Angular — UI as a tree of independent, reactive components.
- **Modern Era (2020+):** Native ES Modules in browsers, Vite (instant dev server via native ESM), Svelte / Astro.

---

## State of AI Coding Agents (November 2026 Map)

### 1. The Big Players: Who Actually Moves the Needle?

| Provider / Tool | Flagship Models | Core Strength for Music & Code | Pricing / Plan | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic (Claude)** | Claude 3.5 / 3.7 Sonnet | Unmatched code architecture, multi-file refactoring, strict prompt compliance. | $20/mo (Pro) or API pay-per-token (~$3 / $15 per M tokens) | Main refactoring agent; Claude Code CLI; MCP integrations |
| **OpenAI** | GPT-4o, o1, o3-mini | Deep reasoning (`o1`/`o3`) for complex math, DSP formulas, microtonal tuning, and bug hunting. | $20/mo (Plus) / $200/mo (Pro with heavy o1) | Difficult algorithmic or debugging tasks; Canvas UI |
| **Google (Gemini)** | Gemini 2.0 / 2.5 Flash & Pro | Massive context window (1M to 2M tokens). Can ingest entire manuals, full books, or long audio/code contexts. | $20/mo (Advanced) or **Free Tier** via Google AI Studio | Ingesting large documentation (Web Audio spec, papers) |
| **DeepSeek** | DeepSeek-V3, DeepSeek-R1 | Extreme open-weights price-to-performance; R1 reasoning matches top frontier models at a fraction of the cost. | **Free** on web; API is ~90% cheaper (~$0.55 / $2.19 per M tokens) | Budget coding; high-volume API automation; local LLMs |
| **GitHub Copilot** | Multi-model (Sonnet 3.5, GPT-4o, Gemini) | Integrated directly in VS Code / github.dev editor; inline completion and Agent Mode. | **FREE for students** (GitHub Student Pack), otherwise $10/mo | The default in-editor classroom copilot |
| **Cursor / Windsurf** | Multi-model agentic IDE | Entire codebase indexing, terminal tool execution, autonomous multi-file edits. | $20/mo (Pro) | Heavy power users and professional software workflows |

### 2. Subscriptions vs. Pay-Per-Token (API)
- **Flat Subscriptions ($20/month):** Great for predictable costs, but subject to rate limits / hourly message caps during peak hours.
- **Pay-Per-Token API (OpenRouter, DeepSeek API, Anthropic API):**
  - Ideal for light to medium coding. A student using DeepSeek-V3 or Claude 3.5 via an extension like *Cline* or *Continue* might only spend $1.00 to $3.00 for an entire month of classes.
- **Do students need to pay? NO.**
  - Students with institutional email (`@hesge.ch`) get **GitHub Copilot Pro for $0**.
  - Google AI Studio provides high daily rate limits for Gemini 2.0 Flash for **$0**.
  - DeepSeek web / API offers dirt-cheap or free access.

### 3. How Close Are We to Building Our Own Agent?
- **Timeline: It is already possible today.**
- A modern agent is **NOT** a new AI model trained from scratch ($$$ millions); it is a 3-part orchestration:
  1. **Brain:** A frontier model via API (DeepSeek, Claude, GPT, or local Ollama).
  2. **Tools (Function Calling / MCP):** Giving the LLM functions it can run (e.g. `playMidiNote()`, `changeFilterCutoff()`, `readPatchFile()`).
  3. **Loop / Memory:** A loop that feeds the tool output back to the LLM to make the next decision.
- In music, an "agent" can be as simple as a 50-line Node.js or browser script connecting Web Audio to an LLM endpoint.

---

## Tooling & Practical Workflow

1. Open workspace folder in VS Code (`Cmd + O` / Open Folder).
2. Create modular project files:
   - `index.html`
   - `style.css`
   - `synth.js`
   - `main.js`
3. Launch with **Live Server** (`Right click on index.html -> Open with Live Server`).
4. In Copilot Chat (`Cmd + Shift + I`):
   - Tag context with `@workspace` or attach specific files (`#file:synth.js`).

---

## Action Items

- **Students:** Refactor your previous instrument (or create a new 2-voice synthesizer) into at least two separate JavaScript modules (`synth.js` and `main.js`).
- **Students:** Verify your GitHub Student Developer Pack status at [education.github.com](https://education.github.com) to guarantee free Copilot Pro access.
- **Students:** Post the GitHub Pages or repository link of your modular instrument to Discord.
