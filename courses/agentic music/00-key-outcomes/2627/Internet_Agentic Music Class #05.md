## Key Outcomes

- **LEI** demonstrated a poetry-based granular sound application with interactive text and visual feedback, which the group analyzed for concert-use improvements. 
- **Laura** successfully built a basic 3D-simulated light/sound instrument using **VS Code** and **Copilot**, with a keyboard-to-sound/light mapping. 
- **Luciano** introduced **modular architecture** as the next conceptual step, explaining how to split large applications into smaller, reusable files (modules) using `import` and `export`. 
- The group identified a need to move from random-triggering to **literal mapping** (e.g., specific keys = specific lights/sounds) for more musical control. 

## Decisions Made

- **Decision:** Use **VS Code** (not VS Codeium) for the course to ensure Copilot integration works correctly. 
- **Decision:** Implement a **Help menu** (triggered by `Shift + ?`) and a **full-screen toggle** (`F`) as standard performance-ready features. 
- **Decision:** Use a **"HUD"** (information panel) that can be toggled off during live performances to keep the interface clean for the audience. 
- **Decision:** Adopt a **modular structure** for future projects, separating logic into files like `math.js`, `message.js`, and `instrument.js` rather than one large file. 

## Technical Feedback

- **LEI's application:**
    - **Positive:** Sound quality is "finished" and ready for use; stereo imaging and minimalism work well. 
    - **Improvement:** Remove unnecessary text/lines to make the interface more "didactic" and less cluttered. 
    - **Improvement:** Replace mouse/trackpad interaction with keyboard or other controllers for better concert reliability. 
- **Laura's application:**
    - **Issue:** Random triggering makes the instrument feel unclear; needs a more direct mapping between keys and outputs. 
    - **Issue:** The initial setup was hindered by using the wrong VS Code version and folder permission issues. 

## Architecture & Tools Discussed

- **LiveKit / WebRTC:** Mentioned as a way to build custom Zoom-like applications for low-latency data/audio sharing in concerts without cables. 
- **Modular Frameworks:**
    - **React / Vue / Vite:** Modern web frameworks for building modular applications. 
    - **Svelte:** Recommended for high-performance, live-interactive applications. 
    - **Astro:** Recommended for text-heavy or information-based websites. 
- **DMX Control:** **WebDMX** and **DMXAPI** were identified as libraries to send DMX512 messages directly from a browser to control stage lighting. 
- **Local AI:** Mentioned the possibility of running local agents on machines with **NVIDIA GPUs** or **Apple Metal** (latest Macs). 

## Action Items

- **LEI:** Create a second or third "scene" for the application and experiment with an `Agents.md` file to document the project for AI agents. 
- **LEI:** Research **deployment** concepts, including **Vercel** and **GitHub Pages**. 
- **Laura:** Continue developing the instrument using the provided prompt structure and experiment with different keyboard-to-light/sound mappings. 
- **Laura:** Share a screenshot of the application output in **Discord**. 
- **dl7:** Share the **[Agents.md](https://agents.md)** file and modular architecture notes in the class vault. 
- **dl7:** Lead a discussion in the next class about **paid vs. free AI agents** (ChatGPT, Claude, Copilot, DeepSeek, Gemini) and subscription costs. 
