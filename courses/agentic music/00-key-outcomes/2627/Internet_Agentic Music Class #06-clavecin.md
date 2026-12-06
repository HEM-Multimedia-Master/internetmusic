## Résultats clés

- **Projet Elytra** : lrich prépare une performance pour février mêlant clavecin, électronique et lumière, centrée sur la thématique des insectes attirés par la lumière la nuit.
- **Structure de l’œuvre** : trois parties — 1) électronique déclenchée par le clavecin avec effets de lumière et sons d’insectes ; 2) mélodies au clavecin avec réverbération et sons d’insectes modifiés par synthétiseur modulaire ; 3) clavecin préparé (pièces en impression 3D) avec sons d’insectes transformés et lumière clignotante.
- **Approche technique** : Luciano a généré un prototype d’application web via Copilot/ChatGPT pour simuler l’interface de contrôle (audio, vidéo, lumière, matrice, cues), en utilisant une architecture modulaire (ES modules) plutôt qu’un fichier unique.
- **Orientation lumière** : Luciano a déconseillé l’usage de flashs et a suggéré le **projection mapping** sur l’instrument comme alternative plus adaptée à une lumière continue et modulable.

```mermaid

flowchart TB
    USER["Interprète"] --> UI["Interface Svelte"]
    UI <-->|"Enregistrer / rappeler"| CUES["Cues et état du projet"]

    MIC["Microphone du clavecin"] --> AUDIO["Moteur audio<br/>Effets · Sampler · Matrice"]
    UI -->|"Paramètres"| AUDIO
    AUDIO --> MASTER["Mixeur et sortie audio"]

    MIC --> ANALYSIS["Analyse audio commune"]
    ANALYSIS -->|"Amplitude et attaques"| VISUAL["Moteur visuel<br/>Noctiluques · Insectes · Hydra"]
    ANALYSIS -->|"Déclenchements"| SYNTH["Synthétiseur d’insectes"]
    SYNTH --> AUDIO

    UI -->|"Paramètres"| VISUAL
    VISUAL --> WARP["Mapping et morphing"]
    WARP --> PREVIEW["Aperçu principal"]
    WARP --> PROJECTOR["Fenêtre de projection"]

    UI -->|"Commandes et animations"| DMX["Contrôleur DMX"]
    DMX --> BRIDGE["Pont local WebSocket"]
    BRIDGE --> USB["Interface uDMX"]
    USB --> LIGHTS["Trois projecteurs"]

    CUES -->|"Restaure les paramètres"| AUDIO
    CUES -->|"Restaure les paramètres"| VISUAL
    CUES -->|"Restaure les paramètres"| DMX
```

## Décisions prises

- **Architecture logicielle** : utiliser des **ES modules natifs** avec des fichiers indépendants (audio, lumière, orchestrateur, etc.) plutôt qu’un seul fichier HTML/JS, pour permettre des projets plus complexes.
- **Flux de travail VS Code** : travailler systématiquement dans un **dossier dédié** ouvert comme **workspace** pour éviter la confusion entre projets.
- **Prototype** : utiliser l’application générée par l’IA comme démonstrateur et base d’apprentissage, sans viser un logiciel professionnel immédiat.

## Retours échangés

- **Complexité technique** : Luciano a identifié un risque de dispersion dû à la diversité des éléments (clavecin, synthé modulaire, Max/Ableton, lumière, vidéo) et a conseillé de simplifier le contrôle.
- **Lumière en Black Box** : les projecteurs de théâtre sont jugés trop puissants pour l’effet recherché ; des options plus artisanales (lampes de poche, mapping) sont préférables.
- **IA et apprentissage** : Luciano a présenté le concept de **deskilling** (perte de savoir-faire technique au profit de la capacité à interroger des agents IA), lrich a exprimé un avis partagé, soulignant l’utilité pour les artistes tout en insistant sur la nécessité de comprendre les outils utilisés.

## En attente de confirmation

- **Choix du logiciel de contrôle** : lrich hésite encore entre **Max** et **Ableton Live** pour la première partie.
- **Vidéo** : lrich a évoqué des images de particules générées à partir des sons d’insectes, en lien avec un professeur de design vidéo, mais l’intégration n’est pas encore confirmée.
- **Lumière** : lrich a mentionné un boîtier **Vmx** vu avec Gilbert, mais la solution finale reste à définir.
- **Clavecin** : lrich doit rencontrer un contact l’après-midi même pour le choix de l’instrument.


## Actions à mener

- **lrich** : tester l’application prototype, notamment la **matrice audio**, et conceptualiser son utilisation.
- **lrich** : demander à ChatGPT ou Copilot de rédiger un **manuel pas à pas** pour l’utilisation de l’application.
- **Luciano** : envoyer à lrich des vidéos de référence sur l’utilisation de la matrice audio.
- **lrich** : continuer à explorer l’intégration de la lumière, du synthétiseur modulaire et de la vidéo dans le cadre du projet.
