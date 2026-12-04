---
theme: black
highlightTheme: monokai
transition: slide
slideNumber: true
controls: true
---

#02-Modules

| ![\|50](https://i.imgur.com/N8z2xP4.png) |                |                        |
| ---------------------------------------- |:-------------- | ----------------------:|
| **class 05 (online)**                    | Nov 20th, 2026 | *internet et agentic music 26/27* |

# Modular Architectures & The Agent Ecosystem

De la "1-File App" aux Modules ES natifs, et Cartographie des Agents IA (Novembre 2026)

Course: Internet and Agentic Music (HEM)

note: Séance en ligne. Zéro installation de build tools ni bundlers. Nous utilisons Live Server dans VS Code et les modules ECMAScript natifs du navigateur.

---

## Sommaire de la séance

1. **Le mur du monolithe** : pourquoi les applications en 1 fichier s'effondrent.
2. **Architecture modulaire native** : ES Modules (`import` / `export`) sans build step.
3. **Composants musicaux** : analogie Max/MSP (`[p]` / `[bpatcher]`) et séparation des responsabilités.
4. **Histoire de l'architecture web** : de jQuery à React, Vue et Vite.
5. **Cartographie Agents IA (Nov 2026)** : Claude, OpenAI, Gemini, DeepSeek, abonnements vs tokens, et fabriquer son propre agent.

---

## 1. Le Mur du Monolithe (1-File Apps)

Jusqu'ici, nos instruments tenaient dans un seul fichier `index.html` :
- `<style>` (CSS)
- `<body>` (Boutons, Canvas, Sliders)
- `<script>` (Web Audio API, mathématiques, écouteurs d'événements)

```mermaid
flowchart TD
  subgraph Monolithe [index.html 300+ lignes]
    UI[HTML DOM]
    CSS[Styles CSS]
    DSP[Web Audio Graph]
    EVT[Event Listeners]
  end
  Agent[Copilot / LLM] -. "Risque d'effacer le CSS en modifiant l'audio" .-> Monolithe
```

**Le problème avec les agents IA :**
Quand le fichier dépasse 200 lignes, demander à Copilot de *"changer le filtre"* risque de casser l'interface ou d'effacer les styles.

---

## 2. Le Passage aux ES Modules Natifs

Pas besoin de `npm`, Webpack ou Vite pour être modulaire ! Le navigateur moderne supporte les modules nativement :

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <button id="playBtn">Play Note</button>
  <!-- Le mot-clé type="module" active import/export -->
  <script type="module" src="main.js"></script>
</body>
</html>
```

---

## 3. Le Módulo Audio (`synth.js`)

On isole complètement le moteur sonore :

```javascript
// synth.js
const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

export function playNote(freq = 440, duration = 0.5) {
  if (audioCtx.state === 'suspended') audioCtx.resume();

  const osc = audioCtx.createOscillator();
  const gain = audioCtx.createGain();

  osc.type = 'sawtooth';
  osc.frequency.setValueAtTime(freq, audioCtx.currentTime);

  gain.gain.setValueAtTime(0.3, audioCtx.currentTime);
  gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);

  osc.connect(gain);
  gain.connect(audioCtx.destination);

  osc.start();
  osc.stop(audioCtx.currentTime + duration);
}
```

note: Remarquez le mot-clé `export`. Ce fichier ne sait rien des boutons ni du DOM !

---

## 4. L'Orchestrateur (`main.js`)

Le chef d'orchestre qui relie l'interface au son :

```javascript
// main.js
import { playNote } from './synth.js';

const btn = document.getElementById('playBtn');

btn.addEventListener('click', () => {
  // Génère une note aléatoire entre 220Hz et 880Hz
  const freq = 220 * Math.pow(2, Math.random() * 2);
  playNote(freq, 0.8);
});
```

- `main.js` importe ce dont il a besoin.
- **Hygiène de contexte pour l'agent** : On peut dire à Copilot : *"Améliore synth.js en ajoutant un filtre passe-bas, n'ouvre que ce fichier."*

---

## 5. L'Analogie avec Max/MSP

| Concept Web Modulaire   | Équivalent Max/MSP                   | Rôle                                                 |
| :---------------------- | :----------------------------------- | :--------------------------------------------------- |
| **`synth.js` (export)** | `[p synth]` ou abstraction `.maxpat` | Boîte noire sonore réutilisable avec entrées/sorties |
| **`style.css`**         | Présentation / Inspector de Max      | Esthétique, couleurs, typographie                    |
| **`index.html`**        | Objets UI (`live.dial`, `button`)    | Disposition spatiale des contrôles                   |
| **`main.js` (import)**  | Cordons de patch (patch cables)      | Logique de connexion et routage                      |

---

## 6. Pourquoi l'industrie a créé des Frameworks (CBA & Vite)

```mermaid
graph TD
  A[2006 jQuery] --> B[2010 AngularJS]
  B --> E[2013 React - Virtual DOM]
  E --> F[2014 Vue.js]
  E --> G[2015 Redux - State Management]
  E --> I[2017 Next.js]
  F --> K[2020 Vite - ESM Dev Server]
  E --> K
  K --> L[2020+ SvelteKit & Astro]
  style A fill:#f2a,stroke:#333,color:#000;
  style E fill:#ffa,stroke:#333,color:#000;
  style F fill:#7fc,stroke:#333,color:#000;
  style K fill:#7fa,stroke:#333,color:#000;
```

- **Composant** = État (données) + Vue (HTML/CSS) + Comportement (JS).
- **Vite** : utilise les mêmes ES Modules que nous voyons aujourd'hui pour compiler et servir du code à la vitesse de la lumière quand nous aurons besoin de bibliothèques externes (`npm`).

---

## 7. Cartographie des Agents IA (Novembre 2026)

Faut-il payer 20 $/mois ? Quels modèles font une réelle différence aujourd'hui ?

```mermaid
flowchart TD
  U[Besoin de l'étudiant / artiste] --> S{Quel type d'usage ?}
  S -->|Code & Refactoring dans l'éditeur| C[GitHub Copilot - GRATUIT étudiant]
  S -->|Architecture & Raisonnement lourd| P[Claude 3.5/3.7 Sonnet ou OpenAI o1/o3]
  S -->|Exploration gros documents / audio| G[Gemini 2.0 / 2.5 - Gratuit AI Studio]
  S -->|Budget minimal / API ouverte| D[DeepSeek V3 / R1 - 90% moins cher]
```

---

## 8. Les Acteurs Clés : Comparatif Nov 2026

| Agent / Fournisseur | Modèle Phare | Force Principale | Modèle Économique |
| :--- | :--- | :--- | :--- |
| **GitHub Copilot** | Sonnet 3.5 / GPT-4o | Intégration VS Code native | **0 $ (Pack Étudiant)** |
| **Anthropic (Claude)** | Claude 3.5 / 3.7 Sonnet | Le meilleur pour l'architecture de code | 20 $/m ou API à l'usage |
| **OpenAI** | GPT-4o / o1 / o3-mini | Raisonnement mathématique & DSP pur | 20 $/m (Plus) / 200 $ (Pro) |
| **Google (Gemini)** | Gemini 2.0 Flash / Pro | Fenêtre de contexte gigantesque (1M-2M tokens) | Gratuit (AI Studio) / 20 $/m |
| **DeepSeek** | V3 / R1 | Modèles ouverts ultra-compétitifs | Gratuit web / API dérisoire |

---

## 9. DeepSeek est-il compétitif ?

**Absolument, c'est le bouleversement de 2025–2026 :**

- **DeepSeek-V3** rivalise avec GPT-4o et Claude 3.5 Sonnet sur les tâches courantes.
- **DeepSeek-R1** rivalise avec OpenAI `o1` en logique, raisonnement et mathématiques.
- **Coût** : ~10 à 20 fois moins cher que les modèles propriétaires américains (~0,55 $ / million de tokens en entrée).
- **Accessibilité** : Gratuit sur le web, et utilisable localement sans internet sur Mac M-series via Ollama / LM Studio.

---

## 10. Abonnement fixe (20 $/mois) vs API au Token

- **Abonnement à 20 $/mois (Claude Pro, ChatGPT Plus, Cursor Pro) :**
  - *Avantage* : Coût fixe et prévisible.
  - *Inconvénient* : Plafonds horaires ("Rate Limits") en heure de pointe.
- **Paiement au Token (API via OpenRouter, DeepSeek ou Anthropic) :**
  - Un étudiant qui code 3 heures par semaine avec DeepSeek ou Claude Haiku dépense **entre 0,50 $ et 2,00 $ par mois** au total !
- **Faut-il payer pour le cours ? NON.**
  - Le pack étudiant GitHub donne accès gratuitement à Copilot Pro.

---

## 11. Fabriquer son Propre Agent : Combien de temps reste-t-il ?

**Réponse : C'est déjà possible aujourd'hui !**

Un agent musical ne demande pas d'entraîner un modèle (ce qui coûte des millions) :

```mermaid
flowchart LR
  Prompt["1. Intention & Rôle (System Prompt)"] --> LLM["2. Cerveau (LLM via API)"]
  LLM --> Tools["3. Outils (Web Audio / MIDI / Fichiers)"]
  Tools --> Eval["4. Boucle d'Écoute / Décision"]
  Eval --> LLM
```

- En 50 lignes de JavaScript ou Python, vous pouvez créer un script qui demande à un LLM de composer une grille d'accords et de l'envoyer directement à la Web Audio API.

---

## 12. Atelier Pratique du Jour

1. Ouvrez votre projet de la semaine passée (ou créez un nouveau dossier `02-modules` dans VS Code).
2. Séparez votre code en 3 fichiers :
   - `index.html` (Boutons et structure)
   - `style.css` (Mise en page)
   - `synth.js` (`export function playNote(...)`)
   - `main.js` (`import { playNote } from './synth.js'`)
3. Testez avec **Live Server** (`Cmd+Shift+P` -> Live Server).
4. Mission : Demandez à Copilot d'ajouter un module `effects.js` (Delay ou Reverb) sans toucher à `index.html` !
