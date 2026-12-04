---
type: note
title: Principes génératifs — Généalogie et systèmes / Generative Principles — Genealogy & Systems
tags: [generativity, generative-art, agentic-music, cybernetics, complexity, web-audio]
---

# Principes Génératifs : Généalogie, État de l'Art et Systèmes Audio-Visuels
# Generative Principles: Genealogy, State of the Art & Audiovisual Systems

---

## Introduction (FR / EN)

**🇫🇷 Français**
L'**art génératif** et la **musique générative** désignent toute pratique artistique dans laquelle l'artiste conçoit un **système partiellement ou totalement autonome** — un ensemble de règles formelles, un algorithme informatique, un réseau cybernétique, un processus physico-chimique ou une architecture multi-agents — capable de produire des formes sensibles qui excèdent le geste d'écriture note à note. Selon la définition canonique de **Philip Galanter** (2003), la générativité ne dépend pas d'un style ni même du numérique, mais d'une **délégation contrôlée d'agence** (*controlled delegation of agency*) située sur le spectre de la complexité : entre la répétition cristalline (ordre total) et l'aléatoire pur (entropie maximale). Dans le cadre d'*Agentic Music*, comprendre ces principes fondamentaux permet de dépasser la « boîte noire » du prompt IA pour orchestrer lucidement règles déterministes, hasard borné, émergence locale et sélection humaine (*artist-in-the-loop*).

**🇬🇧 English**
**Generative art** and **generative music** refer to any artistic practice in which the creator designs a **partially or fully autonomous system**—a set of formal rules, a computer algorithm, a cybernetic feedback loop, a physical-chemical process, or a multi-agent architecture—capable of unfolding perceptual forms beyond note-by-note manual authorship. Following **Philip Galanter's** classic definition (2003), generativity is defined not by medium or visual style, but by a **controlled delegation of agency** across the complexity spectrum: poised between crystalline repetition (total order) and pure randomness (maximum entropy). Within *Agentic Music*, mastering these foundational mechanisms allows musicians to move past "black-box" AI prompting and deliberately compose the contract between deterministic rules, bounded chance, local emergence, and human curation (*artist-in-the-loop*).

---

## Arbre Généalogique Historique : Tech + Musique → Art Génératif
## Historical Genealogical Tree: Tech + Music → Generative Art

```mermaid
flowchart TD
  subgraph R1["1. Racines Formelles & Cybernétique / Formal Roots & Cybernetics (XIe–1955)"]
    COMBIN["Combinatoire musicale : Guido d'Arezzo (1026), Musikalisches Würfelspiel (Mozart, 1792)"]
    ADA["Ada Lovelace (1843) : la machine analytique comme compositrice potentielle"]
    CYB["Cybernétique, Information & Morphogenèse : Wiener (1948), Shannon (1948), Turing (1952)"]
  end

  subgraph R2["2. Laboratoires Pionniers : Son Calculé & Traceurs / Pioneer Labs (1956–1965)"]
    ILLIAC["Hiller & Isaacson — Illiac Suite (1957) : contrepoint algorithmique & Monte Carlo"]
    BELL_CP["Corridor Bell Labs & Columbia-Princeton (1957–1962) : Max Mathews (MUSIC I–V), RCA Mark II (Babbitt, Ussachevsky)"]
    STOCH["Iannis Xenakis — Musiques formelles / ST-10 (IBM 7090, 1962) & Koenig (Project 1, 1964)"]
    PLOT["Premiers arts algorithmiques : Vera Molnár (Machine imaginaire), Nees, Nake, Noll (Bell Labs, 1962–65)"]
  end

  subgraph R3["3. Le Tournant Systémique & Performatif / The Systemic & Performative Turn (1966–1968)"]
    NINE["9 Evenings: Theatre & Engineering (Oct. 1966, NY / NJ Bell Labs) : John Cage (Variations VII), Tudor, Rauschenberg, Billy Klüver + 30 ingénieurs -> E.A.T."]
    SERENDIP["Cybernetic Serendipity (ICA Londres, 1968, Jasia Reichardt) : Pask, Zinovieff, Xenakis, Cage, Paik, Csuri, Nees — fusion Tech + Music + Generative Art"]
  end

  subgraph R4["4. Émergence, ALife & Generative Music (1968–1999)"]
    ALIFE["Grammaires, Chaos & ALife : Lindenmayer (L-systems, 1968), Lorenz, Wolfram (CA, 1983), Reynolds (Boids, 1987), Karl Sims (1991)"]
    COMP_SYS["Systèmes improvisateurs & autonomes : Laurie Spiegel (GROOVE / Music Mouse, 1986), George Lewis (Voyager, 1987)"]
    ENO["Brian Eno — Generative Music (Koan, 1995–96) : la composition comme jardin de graines"]
    ENV["Environnements modulaires temps réel : Max/MSP (Puckette, 1988), Pure Data, SuperCollider (1996)"]
  end

  subgraph R5["5. Complexité, Live Coding & Web Audio (2000–2015)"]
    GAL["Philip Galanter (2003) : Complexité effective (ordre <-> désordre) comme théorie de l'art génératif"]
    CODE["Creative Coding & Live Coding : Processing (2001), TOPLAP, TidalCycles, Sonic Pi, Web Audio API (2011) -> Hyperphones"]
  end

  subgraph R6["6. État de l'Art : Audio Neuronal & Musique Agentique / State of the Art (2016–2026)"]
    NEURAL["Audio neuronal & espaces latents temps réel : WaveNet (2016), Magenta DDSP (2020), IRCAM RAVE (2021), Diffusion"]
    AGENTIC["Musique Agentique & Co-créativité (2024–2026) : Agents LLM + moteurs DSP/Web Audio, autonomie paramétrée & artist-in-the-loop"]
  end

  COMBIN --> ILLIAC
  ADA --> BELL_CP
  CYB --> ILLIAC
  CYB --> STOCH
  CYB --> PLOT
  BELL_CP --> NINE
  STOCH --> SERENDIP
  ILLIAC --> SERENDIP
  PLOT --> SERENDIP
  NINE --> SERENDIP
  NINE --> COMP_SYS
  SERENDIP --> ALIFE
  SERENDIP --> ENO
  ALIFE --> GAL
  COMP_SYS --> ENV
  ENO --> GAL
  ENV --> CODE
  GAL --> CODE
  CODE --> NEURAL
  NEURAL --> AGENTIC
  CODE --> AGENTIC
```

---

### Jalons Historiques : de la Cybernétique à l'État de l'Art Agentique
### Historical Milestones: from Cybernetics to the Agentic State of the Art

#### 1. Racines formelles & Cybernétique / Formal Roots & Cybernetics (1026–1955)
- **🇫🇷** Bien avant l'ordinateur, la musique a été le laboratoire premier de la pensée algorithmique : de la génération vocalique de Guido d'Arezzo (*Micrologus*, 1026) aux jeux de dés musicaux du XVIIIe siècle (*Musikalisches Würfelspiel* attribué à Mozart) et à l'intuition prophétique d'**Ada Lovelace** (1843) affirmant que la machine analytique de Babbage pourrait composer des pièces scientifiques d'une complexité quelconque. Entre 1948 et 1952, la **cybernétique** de **Norbert Wiener** (boucles de rétroaction), la **théorie de l'information** de **Claude Shannon** (entropie, chaînes de Markov) et la **morphogenèse chimique** d'**Alan Turing** posent le socle mathématique de l'auto-organisation.
- **🇬🇧** Long before digital computing, music served as the primary laboratory for algorithmic thought: from Guido d'Arezzo's pitch-mapping rules (1026) and 18th-century musical dice games (*Musikalisches Würfelspiel*) to **Ada Lovelace's** 1843 insight that Babbage's Analytical Engine could compose elaborate pieces of music if pitch and harmony relations were formalized. Between 1948 and 1952, **Norbert Wiener's** cybernetics (feedback loops), **Claude Shannon's** information theory (entropy, Markov chains), and **Alan Turing's** reaction–diffusion morphogenesis laid the mathematical foundations of self-organizing art.

#### 2. Le corridor Bell Labs / Princeton & la musique calculée / The Bell Labs–Princeton Nexus & Early Computer Music (1957–1965)
- **🇫🇷** En 1957, deux jalons inaugurent l'informatique musicale : l'*Illiac Suite* de **Lejaren Hiller & Leonard Isaacson** (première partition générée par règles et méthode de Monte Carlo) et le programme `MUSIC I` de **Max Mathews** aux **Bell Labs** (Murray Hill, New Jersey, voisin de l'écosystème de **Princeton** et du **Columbia-Princeton Electronic Music Center** fondé en 1959 autour du synthétiseur RCA Mark II avec Milton Babbitt et Vladimir Ussachevsky). En parallèle, **Iannis Xenakis** formalise la musique stochastique sur IBM 7090 (*ST/10*, 1962), tandis que **Vera Molnár** (*Machine imaginaire*), **A. Michael Noll** (aux Bell Labs), **Georg Nees** et **Frieder Nake** transforment les traceurs mécaniques (*plotters*) en instruments d'art génératif visuel.
- **🇬🇧** Two 1957 breakthroughs inaugurated computer music: **Lejaren Hiller & Leonard Isaacson's** *Illiac Suite* (rule-based counterpoint and Monte Carlo sampling) and **Max Mathews's** `MUSIC I` digital synthesis at **Bell Labs** in Murray Hill, New Jersey—forming a dense research corridor alongside **Princeton** and the **Columbia-Princeton Electronic Music Center** (1959, RCA Mark II with Milton Babbitt and Vladimir Ussachevsky). Simultaneously, **Iannis Xenakis** computed stochastic scores on an IBM 7090 (*ST/10*, 1962), while **Vera Molnár** (*Machine imaginaire*), **A. Michael Noll** (at Bell Labs), **Georg Nees**, and **Frieder Nake** pioneered algorithmic plotter art.

#### 3. *9 Evenings: Theatre and Engineering* — Cage, les ingénieurs & le pont New Jersey / Princeton – New York (1966)
- **🇫🇷** En octobre 1966, l'ingénieur des Bell Labs **Billy Klüver** et **Robert Rauschenberg** orchestrent ***9 Evenings: Theatre and Engineering*** (69th Regiment Armory, New York), associant pendant dix mois **10 artistes d'avant-garde** et **plus de 30 ingénieurs des Bell Labs** (issus du pôle scientifique du New Jersey / région de Princeton). **John Cage** y crée ***Variations VII*** avec l'ingénieur Cecil Coker : aucune note écrite, mais un réseau temps réel de lignes téléphoniques urbaines, récepteurs radio, oscillateurs et cellules photoélectriques déclenchées par les déplacements des interprètes dans l'espace ; **David Tudor** présente *Bandoneon !*, écosystème cybernétique auto-modulé. Ces « nuits » fondent **E.A.T. (*Experiments in Art and Technology*)** et déplacent l'art technologique vers la **performance systémique en boucle ouverte avec l'environnement**.
- **🇬🇧** In October 1966, Bell Labs physicist **Billy Klüver** and **Robert Rauschenberg** staged ***9 Evenings: Theatre and Engineering*** in New York, pairing **10 avant-garde artists** with **over 30 engineers from Bell Labs** (operating out of the New Jersey / Princeton research corridor). **John Cage** premiered ***Variations VII*** alongside engineer Cecil Coker: instead of a fixed score, photocells broken by performers' movements gated live telephone lines, contact mics, and electromagnetic receivers across the city; **David Tudor** unveiled *Bandoneon !*, a self-modulating audiovisual feedback circuit. Directly birthing **E.A.T. (*Experiments in Art and Technology*)**, those landmark nights reframed art as a **live, open-ended socio-technical system**.

#### 4. *Cybernetic Serendipity* — ICA Londres (1968) : la cristallisation de l'art génératif
- **🇫🇷** Commissariée par **Jasia Reichardt** à l'Institute of Contemporary Arts (ICA) de Londres en 1968, l'exposition ***Cybernetic Serendipity*** marque l'acte de naissance public et transdisciplinaire de l'art génératif. Sans hiérarchie entre ingénieurs, mathématiciens, compositeurs et plasticiens, elle réunit sculptures cybernétiques dialoguantes (**Gordon Pask**, *Colloquy of Mobiles* ; **Wen-Ying Tsai**), studios informatiques interactifs (**Peter Zinovieff** avec un PDP-8 improvisant à partir de mélodies sifflées par les visiteurs), partitions et écoutes algorithmiques (**John Cage**, **Iannis Xenakis**, **Herbert Brün**, **Lejaren Hiller**) et graphismes calculés (**Charles Csuri**, **Georg Nees**, **Frieder Nake**, **Nam June Paik**). L'exposition démontre que le **même substrat formel** (code, probabilité, rétroaction) engendre aussi bien le son que l'image ou le comportement cinétique.
- **🇬🇧** Curated by **Jasia Reichardt** at London's Institute of Contemporary Arts (ICA) in 1968, ***Cybernetic Serendipity*** stands as the watershed exhibition where **tech + music converged into generative art**. Dissolving boundaries between scientists, engineers, composers, and visual artists, it exhibited conversing cybernetic sculptures (**Gordon Pask's** *Colloquy of Mobiles*, **Wen-Ying Tsai**), interactive music computers (**Peter Zinovieff's** PDP-8 improvising variations on visitors' whistled tunes), algorithmic music (**John Cage**, **Iannis Xenakis**, **Herbert Brün**, **Hiller**), and mainframe plotter graphics (**Charles Csuri**, **Nees**, **Nake**, **Nam June Paik**). It proved that **a single formal substrate**—rules, randomness, and feedback—could drive sound, visual form, and machine behavior alike.

#### 5. Vie Artificielle (ALife), Improvisation Multi-Agents & « Generative Music » (1970–1999)
- **🇫🇷** Les décennies 1970–1990 élargissent la générativité aux modèles biologiques et distribués : **grammaires de Lindenmayer** (*L-systems*, 1968), **automates cellulaires** (Conway, Wolfram), **nuées d'agents** (*Boids* de Craig Reynolds, 1987) et **évolution interactive** (Karl Sims, 1991). En musique, **Laurie Spiegel** conçoit *GROOVE* puis *Music Mouse* (« instrument intelligent », 1986), tandis que le tromboniste et compositeur **George Lewis** développe ***Voyager*** (1987), système multi-agents improvisant d'égal à égal avec des musiciens humains sans chef d'orchestre central. En 1995–1996, **Brian Eno** popularise l'expression ***Generative Music*** (avec le moteur Koan) : composer revient désormais à « planter des graines » plutôt qu'à figer un enregistrement, pendant que **Max/MSP** (Puckette) et **SuperCollider** (McCartney) démocratisent la lutherie algorithmique temps réel.
- **🇬🇧** From the 1970s through the 1990s, biological and distributed paradigms expanded generative practice: **L-systems** (Lindenmayer, 1968), **cellular automata** (Conway, Wolfram), **flocking agents** (Craig Reynolds's *Boids*, 1987), and **interactive genetic algorithms** (Karl Sims, 1991). Musically, **Laurie Spiegel** created *GROOVE* and *Music Mouse* ("an intelligent instrument", 1986), while **George Lewis** built ***Voyager*** (1987), a non-hierarchical multi-agent improvising partner listening and responding autonomously to live performers. In 1995–1996, **Brian Eno** coined the term ***Generative Music*** (working with the Koan engine), likening composition to gardening with algorithmic seeds, alongside the rise of real-time environments like **Max/MSP** and **SuperCollider**.

#### 6. Complexité effective, Live Coding & État de l'Art Agentique (2000–2026)
- **🇫🇷** Dans les années 2000–2010, **Philip Galanter** synthétise l'art génératif par la théorie de la **complexité effective** (Gell-Mann), tandis que **Processing**, le mouvement **Live Coding / TOPLAP** (*TidalCycles*, *Strudel*, *Sonic Pi*) et la **Web Audio API** (2011) transforment le code et l'URL en scènes performatives (*hyperphones*). Depuis 2016, l'apprentissage profond audio (**WaveNet**, **Magenta DDSP**, **IRCAM RAVE** pour les espaces latents temps réel, modèles de diffusion) a ouvert la synthèse neuronale continue. En **2025–2026**, l'état de l'art converge vers la **musique agentique et co-créative** (cf. Maya Ackerman, *Creative Machines*, 2026) : plutôt que de subir une génération monolithique opaque, la musicienne ou le musicien articule **agents logiciels, graphes DSP lisibles et rétroaction gestuelle** — exactement les 10 briques élémentaires explorées ci-dessous.
- **🇬🇧** In the 2000s–2010s, **Philip Galanter** unified generative theory around **effective complexity** (Gell-Mann), while **Processing**, **TOPLAP live coding** (*TidalCycles*, *Strudel*, *Sonic Pi*), and the **Web Audio API** (2011) turned live source code and browser URLs into playable instruments (*hyperphones*). Since 2016, neural audio synthesis (**WaveNet**, **Magenta DDSP**, **IRCAM RAVE** real-time latent spaces, diffusion) introduced data-driven timbral manifolds. Today's **2025–2026 state of the art** centers on **agentic and co-creative music** (cf. Maya Ackerman, *Creative Machines*, 2026): rather than accepting opaque, end-to-end "push-button" outputs, creators orchestrate **hybrid systems combining readable DSP rules, autonomous agents, and live human steering**—grounded in the ten principles below.

---

# 1. symmetry/tiling (ordered repetition) — : symmetry and tiling

> **🇫🇷 Argument** — Situé à l'extrême « ordonné » du spectre de Galanter, le pavage périodique possède une **entropie minimale** et une **compressibilité maximale** : une règle courte suffit à prédire l'intégralité de l'espace et du temps (des *girih* géométriques islamiques aux canons de J.S. Bach ou aux processus phasés de Steve Reich). Ici, une grille modulaire `(x + y) % 2` est balayée par un oscillateur sinusoïdal régulier : la symétrie procure une stabilité perceptive immédiate, mais sans brisure ni perturbation, elle épuise rapidement l'effet de surprise.
>
> **🇬🇧 Argument** — Positioned at the strictly "ordered" pole of Galanter's spectrum, periodic tiling exhibits **minimal entropy** and **maximal compressibility**: a compact rule predicts every point in space and time (from Islamic *girih* tessellations to J.S. Bach's canons and Steve Reich's phase patterns). Here, a modular `(x + y) % 2` grid is scanned by a sinusoidal LFO driving sine pitch: pure symmetry establishes instant perceptual grounding, yet without symmetry-breaking, predictability quickly saturates surprise.

```dataviewjs
const W=480,H=200; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); let t=0; const cols=16, rows=8, cw=W/cols, rh=H/rows;

// helper + toggle (independent)
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)();
  function mkIR(sec=1.2){ const L=Math.floor(AC.sampleRate*sec), buf=AC.createBuffer(2,L,AC.sampleRate);
    for(let ch=0; ch<2; ch++){ const d=buf.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/L,2.2);} return buf;}
  const conv=AC.createConvolver(); conv.buffer=mkIR(1.4);
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='sine',gain=0.05,freq=220)=>{ const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=freq; g.gain.value=gain; o.connect(g).connect(comp); o.start(); return {o,g}; };
  return {AC, mkVoice, destroy: async()=>{try{await AC.close();}catch{}}};
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}}; }
addStartStop.call(this,(A)=>{ const v=A.mkVoice('sine',0.05,220); (function loop(){
  ctx.clearRect(0,0,W,H);
  for(let y=0;y<rows;y++) for(let x=0;x<cols;x++){ ctx.fillStyle=((x+y)%2)?`hsl(${(x*20+y*10)%360},60%,50%)`:'#111'; ctx.fillRect(x*cw,y*rh,cw-1,rh-1); }
  const m=Math.floor((Math.sin(t*0.02)*0.5+0.5)*(cols-1)); ctx.fillStyle='rgba(255,255,255,0.35)'; ctx.fillRect(m*cw,0,cw,H);
  v.o.frequency.value = 200+8*m; t++; requestAnimationFrame(loop);
})()},(A)=>{});
```



# 2. randomization (controlled disorder) — : random walk

> **🇫🇷 Argument** — Le bruit blanc pur (indépendance totale d'un tirage au suivant) maximise l'entropie de Shannon mais dissout la forme dans une grisaille statistique uniforme. En contraignant le hasard dans une **marche aléatoire** (*random walk* / mouvement brownien, où chaque pas `y(t)` dépend de `y(t-1)`), on introduit une **mémoire locale** et une continuité mélodique. Dans la lignée des opérations de hasard de Cage et des nuages glissants de Xenakis (*Pithoprakta*), le désordre borné transforme l'imprévisibilité brute en trajectoire organique.
>
> **🇬🇧 Argument** — Uncorrelated white noise maximizes Shannon entropy yet paradoxically flattens perceptual form into uniform statistical static. Constraining randomness into a **bounded random walk** (Brownian motion, where `y(t)` steps incrementally from `y(t-1)`) injects **short-term memory** and melodic contour (`1/f^2` spectral character). Echoing Cage's chance operations and Xenakis's stochastic glissandi (*Pithoprakta*), bounded disorder turns raw unpredictability into an organic trajectory.

```dataviewjs
const W=480,H=200; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); let y=H/2;
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)();
  function mkIR(s=1.0){ const L=AC.sampleRate*s|0, b=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=b.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.exp(-i/L*3);} return b;}
  const conv=AC.createConvolver(); conv.buffer=mkIR(1.1); const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='triangle',g0=0.05,f=180)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ const v=A.mkVoice('triangle',0.05,180); (function loop(){
  ctx.fillStyle='rgba(0,0,0,0.1)'; ctx.fillRect(0,0,W,H);
  y=Math.max(0,Math.min(H,y+(Math.random()-0.5)*6)); ctx.fillStyle='#0cf'; ctx.fillRect((performance.now()/8)%W,y,2,2);
  v.o.frequency.value = 160 + y; requestAnimationFrame(loop);
})()},(A)=>{});
```


# 3. effective complexity sweep (order <- ->disorder) — : effective complexity peak

> **🇫🇷 Argument** — Ce balayage met en scène la thèse centrale de **Murray Gell-Mann** et **Philip Galanter** : la **complexité effective** (la longueur de la description des régularités non triviales d'un système) est faible aussi bien dans le cristal figé (`k → 0`, colonnes parfaitement alignées) que dans le gaz chaotique (`k → 1`, dispersion aléatoire maximale). Son pic esthétique et cognitif émerge **à la frontière entre ordre et désordre** (*edge of chaos*), là où l'oreille et l'œil perçoivent simultanément une pulsation structurante et une micro-variation vivante.
>
> **🇬🇧 Argument** — This continuous sweep stages **Murray Gell-Mann** and **Philip Galanter's** foundational insight: **effective complexity** (the information needed to describe a system's structured regularities) drops near zero in both rigid crystal (`k → 0`, strictly aligned columns) and random gas (`k → 1`, full spatial jitter). Perceptual and musical richness peaks in the **transitional zone ("edge of chaos")**, where underlying pulse and local contingency coexist in productive tension.

```dataviewjs
const W=480,H=200; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);

const ctx=c.getContext('2d'); let t=0;

function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)();

  function mkIR(s=1.3){ const L=AC.sampleRate*s|0, b=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=b.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/L,2.5);} return b;}

  const conv=AC.createConvolver(); conv.buffer=mkIR(1.3); const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);

  const mkVoice=(type='sawtooth',g0=0.04,f=140)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};

  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}

}

function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);

  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}

addStartStop.call(this,(A)=>{ const v=A.mkVoice('sawtooth',0.04,140); (function draw(){

  ctx.fillStyle='rgba(0,0,0,0.08)'; ctx.fillRect(0,0,W,H);

  const k=(Math.sin(t*0.005)*0.5+0.5), cols=12, s=W/cols;

  for(let i=0;i<cols;i++){ const base=i*s+s*0.5, jitter=k*(Math.random()-0.5)*s; ctx.fillStyle=`hsl(${(i*30+t/2)%360},70%,55%)`; ctx.fillRect(base+jitter-3,20,6,H-40); }

  v.o.frequency.value=140+60*k; t++; requestAnimationFrame(draw);

})()},(A)=>{});
```


# 4. L-system (recursive grammar) — : grammar-based forms

> **🇫🇷 Argument** — Introduits par le biologiste **Aristid Lindenmayer** en 1968 pour modéliser la croissance végétale, les **L-systems** montrent comment une réécriture symbolique récursive (`F → F[+F]F[-F]F`) déploie des formes auto-similaires et hiérarchiques à partir d'un axiome minimal. En musique, cette logique rejoint les grammaires génératives (Chomsky, Lerdahl & Jackendoff) et les mélodies auto-similaires de Tom Johnson : ici, la pile mémoire (`[` empiler / `]` dépiler) devient directement une **partition granulaire**, où la profondeur d'embranchement gouverne le filtrage fréquentiel, les clics de bifurcation et le souffle directionnel.
>
> **🇬🇧 Argument** — Introduced by biologist **Aristid Lindenmayer** in 1968 to model plant morphogenesis, **L-systems** demonstrate how recursive string rewriting (`F → F[+F]F[-F]F`) unfolds multiscale, self-similar architectures from a single axiom. Musically akin to generative grammars (Chomsky, Lerdahl & Jackendoff) and Tom Johnson's self-similar melodies, this sketch turns stack memory (`[` push / `]` pop) directly into a **granular sequencer**: recursion depth modulates bandpass frequency, junction clicks, and rotational stereo swooshes—syntax literally becomes score.

```dataviewjs
// Canvas setup
const W=540, H=320;
const c=document.createElement('canvas'); c.width=W; c.height=H; c.style.border='1px solid #ccc';
this.container.appendChild(c);
const ctx=c.getContext('2d');

// L-system (grammar)
const axiom = 'F';
const rules  = { 'F': 'F[+F]F[-F]F' };   // simple bush
const iter   = 3;                         // grammar depth
function expand(s){ let out=''; for(const ch of s) out += (rules[ch]||ch); return out; }
let str = axiom; for(let i=0;i<iter;i++) str = expand(str);

// Turtle parameters
const step  = 13;
const dTh   = 0.40;                       // radians
const origin= {x: W/2, y: H-16};
const startAngle = -Math.PI/2;

// Precompute segments + token stream aligned to grammar
const segments = [];   // [{x1,y1,x2,y2, depth, ang}]
const tokens   = [];   // one entry per drawable/event step: 'F','+','-','[',']'
{
  const stack = [];
  let x=origin.x, y=origin.y, ang=startAngle, depth=0;
  for(const ch of str){
    tokens.push(ch);
    if(ch==='F'){
      const nx = x + Math.cos(ang)*step, ny = y + Math.sin(ang)*step;
      segments.push({x1:x,y1:y,x2:nx,y2:ny, depth, ang});
      x=nx; y=ny;
    } else if(ch==='+'){ ang += dTh; }
      else if(ch==='-'){ ang -= dTh; }
      else if(ch==='['){ stack.push({x,y,ang}); depth++; }
      else if(ch===']'){ const s=stack.pop(); x=s.x; y=s.y; ang=s.ang; depth=Math.max(0,depth-1); }
  }
}

// Draw static skeleton once
function drawSkeleton(){
  ctx.clearRect(0,0,W,H);
  ctx.lineWidth = 1;
  ctx.strokeStyle = '#2e2e2e';
  ctx.beginPath();
  for(const s of segments){ ctx.moveTo(s.x1,s.y1); ctx.lineTo(s.x2,s.y2); }
  ctx.stroke();
}
drawSkeleton();

// Sequencer state (visual progress)
let segIndex = 0;
function drawProgress(k=120){ // draw last k segments highlighted
  drawSkeleton();
  ctx.lineWidth = 1.4;
  ctx.strokeStyle = '#6c6';
  ctx.beginPath();
  for(let i=Math.max(0, segIndex-k); i<Math.min(segIndex, segments.length); i++){
    const s=segments[i]; ctx.moveTo(s.x1,s.y1); ctx.lineTo(s.x2,s.y2);
  }
  ctx.stroke();
}

// Audio: build/destroy per toggle. Events are tied to grammar tokens.
function makeAudio(){
  const AC = new (window.AudioContext||window.webkitAudioContext)();

  // Reverb IR
  function mkIR(sec=1.2){
    const L = Math.floor(AC.sampleRate*sec);
    const buf = AC.createBuffer(2,L,AC.sampleRate);
    for(let ch=0; ch<2; ch++){
      const d = buf.getChannelData(ch);
      for(let i=0;i<L;i++) d[i] = (Math.random()*2-1)*Math.pow(1 - i/L, 2.0);
    }
    return buf;
  }
  const conv = AC.createConvolver(); conv.buffer = mkIR(1.4);
  const comp = AC.createDynamicsCompressor();
  comp.connect(conv); conv.connect(AC.destination);

  // Noise grain voice factory: bandpassed burst, optional pan
  function scheduleGrain(time, freq=400, dur=0.08, gain=0.06, type='band'){
    const src = AC.createBufferSource();
    const len = Math.max(1, Math.floor(AC.sampleRate*dur));
    const nb  = AC.createBuffer(1, len, AC.sampleRate);
    const data= nb.getChannelData(0);
    for(let i=0;i<len;i++){ data[i] = (Math.random()*2-1) * Math.pow(1 - i/len, 1.8); }
    src.buffer = nb;

    const g = AC.createGain(); g.gain.setValueAtTime(0, time);
    g.gain.linearRampToValueAtTime(gain, time+0.005);
    g.gain.exponentialRampToValueAtTime(1e-4, time+dur);

    const pan = AC.createStereoPanner();

    let node = src;
    if(type==='band' || type==='high'){
      const biq = AC.createBiquadFilter();
      biq.type = (type==='high')?'highpass':'bandpass';
      biq.frequency.setValueAtTime(freq, time);
      biq.Q.value = 6;
      node.connect(biq).connect(pan).connect(g).connect(comp);
    } else {
      node.connect(pan).connect(g).connect(comp);
    }
    // simple angle-to-pan mapping via freq proxy
    pan.pan.setValueAtTime(Math.max(-1, Math.min(1, (freq-600)/600)), time);

    src.start(time);
  }

  // Low woody click for branch junctions
  function scheduleClick(time, depth){
    scheduleGrain(time, 160 + depth*60, 0.035, 0.07, 'high');
  }

  // Whispery wind on rotations
  function scheduleSwoosh(time, angSign){
    // angle sign → pan direction
    scheduleGrain(time, 1200, 0.06, 0.045, 'high');
  }

  return {
    AC, comp, conv,
    destroy: async ()=>{ try{ await AC.close(); } catch(e){} },
    scheduleGrain, scheduleClick, scheduleSwoosh
  };
}

// Transport toggle
function addStartStop(onStart,onStop){
  const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0';
  this.container.appendChild(b);
  let A=null;
  b.onclick=async()=>{
    if(!A){ A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart?.(A); }
    else  { onStop?.(A); await A.destroy(); A=null; b.textContent='Start Audio'; }
  };
}
let rafId=null, intervalId=null;

// Sequencer: step through tokens at tempo, loop, and sonify grammar
addStartStop.call(this, (A)=>{
  const BPM = 110;              // tempo
  const div = 2;                // events per beat (2 = eighths)
  const stepDur = 60/BPM/div;   // seconds
  let nextT = A.AC.currentTime + 0.05;
  let iTok = 0;
  let depth = 0;

  // schedule-ahead loop
  intervalId = setInterval(()=>{
    while(nextT < A.AC.currentTime + 0.12){
      const ch = tokens[iTok];
      // Visual progress: advance segIndex when we hit 'F'
      if(ch==='F'){
        const s = segments[Math.min(segIndex, segments.length-1)];
        // Map depth→band frequency; deeper branches = lower freq
        const freq = 250 + depth*120;
        A.scheduleGrain(nextT, freq, 0.07, 0.06, 'band');
        A.scheduleClick(nextT, depth);
        segIndex = Math.min(segIndex+1, segments.length);
      } else if(ch==='+'){
        A.scheduleSwoosh(nextT, +1);
      } else if(ch==='-'){
        A.scheduleSwoosh(nextT, -1);
      } else if(ch==='['){
        depth++;
        // subtle junction tick
        A.scheduleClick(nextT, depth);
      } else if(ch===']'){
        depth = Math.max(0, depth-1);
        A.scheduleClick(nextT, depth);
      }

      // advance token and loop
      iTok = (iTok + 1) % tokens.length;
      if(iTok===0){ segIndex = 0; drawSkeleton(); } // restart visual sweep
      nextT += stepDur;
    }
  }, 25);

  // visual animation
  (function loop(){
    drawProgress(140);
    rafId = requestAnimationFrame(loop);
  })();

}, (A)=>{
  if(rafId){ cancelAnimationFrame(rafId); rafId=null; }
  if(intervalId){ clearInterval(intervalId); intervalId=null; }
  // AudioContext is closed in destroy(); nothing else to clean
});
```




# 5. chaos (Lorenz projection) — : deterministic yet unpredictable

> **🇫🇷 Argument** — Le chaos déterministe (**Edward Lorenz**, 1963) brise l'équivalence intuitive entre « déterminisme » et « prévisibilité » : la boucle de calcul ne fait appel à **aucun `Math.random()`**, mais la non-linéarité des équations couplées et la sensibilité aux conditions initiales engendrent des orbites qui ne se répètent jamais tout en demeurant captives d'un **attracteur étrange** à deux lobes. Pour la synthèse et le contrôle musical (oscillateurs chaotiques, Agostino Di Scipio), le chaos offre un phrasé infini doté d'une signature morphologique immédiatement reconnaissable — ni boucle mécanique, ni bruit arbitraire.
>
> **🇬🇧 Argument** — Deterministic chaos (**Edward Lorenz**, 1963) shatters the naive equation of "rule-bound" with "predictable": the integration loop uses **zero `Math.random()`**, yet nonlinear coupling and extreme sensitivity to initial conditions trace non-repeating trajectories confined to a two-lobed **strange attractor**. In sound synthesis and composition (chaotic oscillators, Agostino Di Scipio), strange attractors yield endless phrase variation within a coherent morphological identity—escaping both mechanical looping and arbitrary noise.

```dataviewjs
const W=480,H=240; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); ctx.fillStyle='black'; ctx.fillRect(0,0,W,H);
let x=0.01,y=0,z=0; const a=10,b=28,c2=8/3;
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)();
  const conv=AC.createConvolver(); const L=(AC.sampleRate*1.2)|0, ir=AC.createBuffer(2,L,AC.sampleRate);
  for(let ch=0;ch<2;ch++){ const d=ir.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/L,2.3);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='square',g0=0.02,f=200)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ const v=A.mkVoice('square',0.02,200); (function step(){
  for(let i=0;i<6;i++){ const dt=0.005; const dx=a*(y-x), dy=x*(b-z)-y, dz=x*y-c2*z; x+=dx*dt; y+=dy*dt; z+=dz*dt;
    const px=(x+20)/40*W, py=(z)/50*H; ctx.fillStyle='rgba(0,255,160,0.5)'; ctx.fillRect(px,H-py,1,1); }
  v.o.frequency.value=200+z*3; requestAnimationFrame(step);
})()},(A)=>{});
```


# 6. cellular automaton (local rules) — : emergence via local interactions

> **🇫🇷 Argument** — Dans un **automate cellulaire** (Von Neumann, Ulam, **Stephen Wolfram**), il n'existe aucun plan directeur global : chaque cellule décide de son prochain état uniquement en comptant ses deux voisines immédiates (`L + C + R === 1`). Pourtant, de cette myopie purement locale émergent à grande échelle des triangles imbriqués et des pulsations de densité macroscopiques (procédé utilisé par Xenakis dès *Horos* en 1986 pour distribuer l'orchestration). Ici, la densité collective d'activation pilote la hauteur de l'onde en dents de scie : le macro-timbre naît d'interactions micro-locales.
>
> **🇬🇧 Argument** — In an elementary **cellular automaton** (Von Neumann, Ulam, **Stephen Wolfram**), there is no central conductor: each cell updates its binary state solely from its immediate left and right neighbors (`L + C + R === 1`). Yet purely myopic local rules spontaneously self-assemble macro-scale geometric weaves and density waves (famously adopted by Xenakis in *Horos*, 1986, to govern orchestral timbres). Mapping global active-cell density to sawtooth pitch makes statistical **bottom-up emergence** directly audible.

```dataviewjs
const W=320,H=160; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); const cols=160, rows=80, s=W/cols; let grid=new Array(cols).fill(0).map(()=>Math.random()<0.5?1:0);
function rule(a,b,c){ const n=a+b+c; return (n==1)?1:0; }
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)(); const conv=AC.createConvolver();
  const L=AC.sampleRate, ir=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=ir.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.exp(-i/L*3);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='sawtooth',g0=0.03,f=120)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ const v=A.mkVoice('sawtooth',0.03,120); let y=0; (function tick(){
  for(let x=0;x<cols;x++){ ctx.fillStyle=grid[x]?'#fff':'#111'; ctx.fillRect(x*s,y*(H/rows),s,H/rows); }
  const next=[]; for(let x=0;x<cols;x++){ const L=grid[(x-1+cols)%cols],C=grid[x],R=grid[(x+1)%cols]; next[x]=rule(L,C,R); }
  grid=next; y=(y+1)%rows; v.o.frequency.value=120+(grid.reduce((a,b)=>a+b,0)/cols)*200; requestAnimationFrame(tick);
})()},(A)=>{});
```


# 7. reaction–diffusion feel (cheap Gray–Scott) — : complex generative fields

> **🇫🇷 Argument** — Prolongeant l'article visionnaire d'**Alan Turing** sur la morphogenèse chimique (1952), le modèle de **Gray–Scott** couple la diffusion spatiale de deux substances (`DA`, `DB`) à une réaction autocatalytique (`a * b²`). Lorsqu'une espèce diffuse à un rythme différent de l'autre, une **brisure spontanée de symétrie** fait surgir taches léopard, labyrinthes et coraux. Pour l'art sonore et visuel, ce paradigme remplace la liste discrète de notes par un **champ continu métabolique**, dont la concentration globale infléchit lentement la masse sonore.
>
> **🇬🇧 Argument** — Extending **Alan Turing's** seminal *Chemical Basis of Morphogenesis* (1952), the **Gray–Scott** reaction–diffusion system couples spatial Laplacian diffusion (`DA`, `DB`) with nonlinear autocatalysis (`a * b²`). Differential diffusion rates trigger **spontaneous symmetry breaking**, growing organic spots, coral ridges, and labyrinths out of random seeds. Musically, continuous generative fields shift composition from discrete event lists toward **metabolic, ecological textures** that propagate, compete, and settle over time.

```dataviewjs
const W=300,H=300; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); const img=ctx.createImageData(W,H); const A=new Float32Array(W*H), B=new Float32Array(W*H);
for(let i=0;i<W*H;i++){A[i]=1;B[i]=0;} for(let i=0;i<200;i++){B[(~~(Math.random()*H))*W+~~(Math.random()*W)]=1;}
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)(); const conv=AC.createConvolver();
  const L=(AC.sampleRate*1.4)|0, ir=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=ir.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/L,2);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='sine',g0=0.03,f=220)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ const v=A.mkVoice('sine',0.03,220);
  (function loop(){ const DA=1,DB=0.5,f=0.055,k=0.062,dt=1.0;
    const lap=(F,x,y)=>F[y*W+x-1]+F[y*W+x+1]+F[(y-1)*W+x]+F[(y+1)*W+x]-4*F[y*W+x];
    for(let y=1;y<H-1;y++)for(let x=1;x<W-1;x++){const i=y*W+x,a=A[i],b=B[i];
      const na=a+(DA*lap(A,x,y)-a*b*b+f*(1-a))*dt, nb=b+(DB*lap(B,x,y)+a*b*b-(k+f)*b)*dt;
      A[i]=Math.max(0,Math.min(1,na)); B[i]=Math.max(0,Math.min(1,nb));
    }
    const d=img.data; let p=0; for(let i=0;i<W*H;i++){const v=Math.floor((A[i]-B[i])*255); d[p++]=v; d[p++]=255-v; d[p++]=200; d[p++]=255;}
    ctx.putImageData(img,0,0); if(v) v.o.frequency.value=200+(B.reduce((s,x)=>s+x,0)/(W*H))*600; requestAnimationFrame(loop);
  })();
},(A)=>{});
```


# 8. flocking (self-organization) — : agent systems and emergence

> **🇫🇷 Argument** — Inspiré des ***Boids*** de **Craig Reynolds** (1987) et parent philosophique du système improvisateur ***Voyager*** de **George Lewis** (1987), le *flocking* substitue l'interaction entre **agents situés** à toute horloge ou partition centralisée. Chaque particule obéit à deux pulsions antagonistes — **cohésion** (rejoindre le voisinage proche) et **séparation** (éviter la collision) — d'où émerge une chorégraphie collective fluide dont l'énergie cinétique moyenne module la fréquence. C'est le seuil direct de la **musique agentique** : négociation décentralisée entre entités autonomes.
>
> **🇬🇧 Argument** — Inspired by **Craig Reynolds's** ***Boids*** (1987) and philosophically resonant with **George Lewis's** multi-agent improvising system ***Voyager*** (1987), flocking replaces a master timeline with decentralized **perception–action loops**. Each autonomous particle balances **cohesion** (pull toward neighbors) against **separation** (short-range repulsion), yielding lifelike swarm choreography whose mean kinetic velocity drives oscillator pitch—marking the direct conceptual threshold of **agentic music**.

```dataviewjs
const W=480,H=220; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); const N=80; const P=[...Array(N)].map(()=>({x:Math.random()*W,y:Math.random()*H,vx:Math.random()*2-1,vy:Math.random()*2-1}));
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)(); const conv=AC.createConvolver();
  const L=AC.sampleRate, ir=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=ir.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.exp(-i/L*2.5);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='triangle',g0=0.03,f=180)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ const v=A.mkVoice('triangle',0.03,180); (function step(){
  ctx.fillStyle='rgba(0,0,0,0.2)'; ctx.fillRect(0,0,W,H);
  for(const p of P){ let cx=0,cy=0,cnt=0,sx=0,sy=0;
    for(const q of P){ if(q===p) continue; const dx=q.x-p.x,dy=q.y-p.y,d=dx*dx+dy*dy; if(d<120*120){cx+=q.x;cy+=q.y;cnt++;} if(d<20*20){sx-=dx;sy-=dy;} }
    if(cnt){ p.vx+=(cx/cnt-p.x)*0.0005; p.vy+=(cy/cnt-p.y)*0.0005; } p.vx+=sx*0.002; p.vy+=sy*0.002;
    p.x=(p.x+p.vx+W)%W; p.y=(p.y+p.vy+H)%H; ctx.fillStyle='#7fffd4'; ctx.fillRect(p.x,p.y,2,2);
  }
  const d = P.reduce((a,p)=>a+Math.hypot(p.vx,p.vy),0)/N; v.o.frequency.value=180+d*40; requestAnimationFrame(step);
})()},(A)=>{});
```


# 9. evolutionary palette (artist-in-the-loop) — : evolutionary systems, human selection

> **🇫🇷 Argument** — Les algorithmes génétiques interactifs (*Biomorphs* de **Richard Dawkins**, 1986 ; créatures évoluées de **Karl Sims**, 1991) résolvent l'impasse de la « fonction d'évaluation esthétique » : puisqu'on ne peut pas coder mathématiquement le beau ou la pertinence musicale, **l'écoute et le regard humains deviennent l'opérateur de sélection naturelle** (*cliquez sur une palette pour engendrer ses descendants mutés*). Ce couplage cybernétique entre mutation machinique et jugement humain incarne le modèle même de la **co-créativité** contemporaine.
>
> **🇬🇧 Argument** — Interactive evolutionary algorithms (**Richard Dawkins's** *Biomorphs*, 1986; **Karl Sims's** evolved virtual sculptures, 1991) bypass the impossibility of writing an explicit mathematical "aesthetic fitness function" by placing **human perception directly inside the loop as the selection operator** (*click any palette column to breed mutated offspring*). Pairing machine variation with human judgment provides an enduring blueprint for **co-creative** sound and synthesis exploration.

```dataviewjs
const W=480,H=120; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); const POP=8; let gen=[...Array(POP)].map(()=>[...Array(5)].map(()=>`hsl(${~~(Math.random()*360)},70%,50%)`));
function render(){ ctx.clearRect(0,0,W,H); gen.forEach((pal,i)=> pal.forEach((col,j)=>{ ctx.fillStyle=col; ctx.fillRect(i*(W/POP)+j*(W/POP/5),0,(W/POP/5),H);})); }
function evolve(i){ const base=gen[i]; const kids=[base]; while(kids.length<POP){ kids.push(base.map(c=>{ const h=(parseInt(c.match(/\d+/)[0])+(Math.random()*60-30)+360)%360; return `hsl(${h},70%,50%)`; })); } gen=kids; render(); }
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)(); const conv=AC.createConvolver();
  const ir=AC.createBuffer(2,AC.sampleRate,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=ir.getChannelData(ch); for(let i=0;i<ir.length;i++) d[i]=(Math.random()*2-1)*Math.exp(-i/ir.length*3);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='sine',g0=0.02,f=220)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ A.mkVoice('sine',0.02,220); render(); },(A)=>{});
c.onclick=(e)=>{ const i=Math.floor(e.offsetX/(W/POP)); evolve(i); };
```


# 10. functional autonomy (parameterized machine) — : authorship vs autonomy axis

> **🇫🇷 Argument** — Ce dernier dispositif pose la question politique et esthétique décisive de tout art génératif et agentique (Margaret Boden, Brian Eno, Maya Ackerman) : lorsqu'une machine paramétrée à registre à décalage (*PRNG Xorshift* initialisé par une graine unique `seed`) tourne indéfiniment sans nouvelle intervention, **où se loge l'auctorialité ?** Elle se déplace de l'objet fini vers le **méta-design** : écrire les bornes de l'espace des possibles, choisir la graine initiale et assumer ce que l'on délègue à l'automate face à ce que l'humain garde en main.
>
> **🇬🇧 Argument** — This closing sketch foregrounds the central philosophical and political axis of generative and AI art (Margaret Boden, Brian Eno, Maya Ackerman): once a parameterized machine (here, a deterministic *Xorshift PRNG* initialized by a single `seed`) runs indefinitely without further intervention, **where does authorship reside?** Authorship shifts from crafting individual events to **meta-design**: bounding the space of possibilities, curating the seed, and explicitly deciding what agency is delegated to the machine versus retained by the human musician.

```dataviewjs
const W=480,H=200; const c=document.createElement('canvas'); c.width=W;c.height=H; c.style.border='1px solid #ccc'; this.container.appendChild(c);
const ctx=c.getContext('2d'); let seed=Math.random()*1e6|0; function rnd(){seed^=seed<<13; seed^=seed>>>17; seed^=seed<<5; return ((seed>>>0)%1e9)/1e9;}
function makeAudio(){ const AC=new (window.AudioContext||window.webkitAudioContext)(); const conv=AC.createConvolver();
  const L=(AC.sampleRate*1.2)|0, ir=AC.createBuffer(2,L,AC.sampleRate); for(let ch=0;ch<2;ch++){const d=ir.getChannelData(ch); for(let i=0;i<L;i++) d[i]=(Math.random()*2-1)*Math.pow(1-i/L,2.2);} conv.buffer=ir;
  const comp=AC.createDynamicsCompressor(); comp.connect(conv); conv.connect(AC.destination);
  const mkVoice=(type='sawtooth',g0=0.03,f=110)=>{const o=AC.createOscillator(), g=AC.createGain(); o.type=type; o.frequency.value=f; g.gain.value=g0; o.connect(g).connect(comp); o.start(); return {o,g};};
  return {AC,mkVoice,destroy:async()=>{try{await AC.close();}catch{}}}
}
function addStartStop(onStart,onStop){ const b=document.createElement('button'); b.textContent='Start Audio'; b.style.margin='8px 0'; this.container.appendChild(b);
  let A=null; b.onclick=async()=>{ if(!A){A=makeAudio(); await A.AC.resume(); b.textContent='Stop Audio'; onStart&&onStart(A);} else {onStop&&onStop(A); await A.destroy(); A=null; b.textContent='Start Audio';}};}
addStartStop.call(this,(A)=>{ A.mkVoice('sawtooth',0.03,110); (function draw(){
  ctx.fillStyle='rgba(0,0,0,0.15)'; ctx.fillRect(0,0,W,H);
  for(let i=0;i<50;i++){ const x=rnd()*W, y=rnd()*H, r=3+rnd()*20; ctx.fillStyle=`hsl(${rnd()*360},60%,60%)`; ctx.beginPath(); ctx.arc(x,y,r,0,Math.PI*2); ctx.fill(); }
  requestAnimationFrame(draw);
})()},(A)=>{});
```
