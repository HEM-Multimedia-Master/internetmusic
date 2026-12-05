```mermaid
flowchart TB
    subgraph P1["1 · Architecture générale"]
        A1["Fonction<br/>Coordonner interface, audio, vidéo, cues et DMX"]
        A2["Technologies<br/>Svelte · TypeScript · Vite"]
        A3["Apprentissages<br/>Modularité · Séparation des responsabilités<br/>Typage · Architecture événementielle"]
        A1 --> A2 --> A3
    end

    subgraph P2["2 · Interface de concert"]
        B1["Fonction<br/>Présenter des commandes sobres, lisibles et rapides"]
        B2["Technologies<br/>Composants Svelte · HTML sémantique · CSS"]
        B3["Apprentissages<br/>Composants réutilisables · Réactivité<br/>Ergonomie · Accessibilité"]
        B1 --> B2 --> B3
    end

    subgraph P3["3 · Transport et tempo"]
        C1["Fonction<br/>PLAY / STOP · Chronomètre · Métronome · BPM"]
        C2["Technologies<br/>Web Audio API · Horloge audio<br/>Événements clavier"]
        C3["Apprentissages<br/>Machine à états · Planification temporelle<br/>Différence entre temps audio et temps visuel"]
        C1 --> C2 --> C3
    end

    P1 --> P2 --> P3
```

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




Conçois et développe une application audiovisuelle pour une performance de clavecin en direct. Elle doit réunir le traitement audio du microphone, la génération de visuels réactifs, le mapping vidéo et le contrôle de trois projecteurs DMX.

L’application doit être réellement fonctionnelle et adaptée au concert : commandes rapides, fonctionnement local, interface discrète et paramètres mémorisables par cues.

**1. Architecture et contraintes techniques**

Utiliser **Svelte avec TypeScript et Vite**. Créer des composants réutilisables pour les potentiomètres, faders, boutons, panneaux et cues. Séparer les moteurs audio, vidéo et DMX de la réactivité de l’interface. Exécuter le traitement audio et la simulation des particules indépendamment des mises à jour des composants Svelte.

Utiliser la Web Audio API pour le traitement sonore, avec AudioWorklet lorsque le traitement personnalisé le justifie. Utiliser Canvas ou WebGL pour les visuels et intégrer `hydra-synth`, le moteur d’Hydra créé par Olivia Jack.

Prévoir un fonctionnement sans connexion Internet après installation, avec les dépendances nécessaires disponibles localement.

L’accès au microphone doit commencer après une action explicite de l’utilisateur. Détecter les capacités du navigateur et afficher clairement les fonctions indisponibles.

Pour uDMX, prévoir une couche de communication interchangeable et, si nécessaire, un pont local par WebSocket. Vérifier la compatibilité du matériel avant de promettre un accès USB direct. Ajouter un mode de simulation clairement identifié pour travailler sans interface DMX.

**2. Direction visuelle et organisation**

Créer une interface noire, sobre, compacte et lisible dans une salle de concert.

Tous les boutons doivent être carrés ou rectangulaires, sans coins arrondis. Éviter les bordures décoratives, les ombres et les fonds trop présents. Utiliser des contrastes discrets mais suffisants pour distinguer les états actifs, inactifs et sélectionnés.

Organisation générale :

- En-tête permanent : transport, chronomètre, métronome, tempo et cues.
- Partie gauche : effets audio, sampler, mixeur et matrice de routage.
- Partie inférieure : commandes vidéo et DMX.
- Barre latérale droite : configuration AUDIO repliable.
- Aperçu vidéo toujours visible, avec commandes de détachement et de WARP.

Chaque commande doit afficher son nom, sa valeur et son unité lorsque cela est pertinent. Ajouter des infobulles pour les raccourcis et les fonctions moins évidentes.

**3. En-tête et transport**

Inclure :

- Un bouton PLAY/STOP.
- Un chronomètre indiquant le temps écoulé depuis PLAY.
- PLAY démarre ou reprend le chronomètre ; STOP le met en pause.
- La touche Retour arrière remet le chronomètre à zéro, sauf lorsque l’utilisateur édite un champ de texte. Expliquer ce raccourci dans une infobulle.
- Un bouton à icône pour activer le métronome de répétition, désactivé au démarrage.
- Un champ numérique de tempo, réglé par défaut sur **♩ = 84 BPM**.

Utiliser une horloge audio pour programmer le métronome et les événements rythmiques, plutôt que de dépendre uniquement des timers de l’interface.

**4. Gestion des cues**

Afficher un grand numéro de CUE dans l’en-tête.

La touche **C**, hors édition de texte ou de code, place le focus dans le champ du numéro de cue. L’utilisateur saisit un numéro puis utilise le petit bouton **S** adjacent pour enregistrer l’état courant.

Prévoir une action distincte et explicite pour rappeler un cue, par exemple Entrée ou un bouton RECALL. La simple saisie du numéro ne doit pas modifier le spectacle.

Un cue mémorise :

- Les paramètres des effets et du sampler.
- Les niveaux, panoramiques et routages.
- Le preset vidéo actif et ses paramètres.
- Le code Hydra actif.
- Les paramètres des animations et niveaux DMX.
- Le tempo et les états des modules.

Enregistrer la calibration du mapping avec le projet. Permettre son inclusion dans un cue si nécessaire.

Prévoir une persistance locale et un export/import du projet en JSON. Éviter l’écrasement accidentel d’un cue existant.

**5. Configuration audio**

Dans la barre latérale droite, créer une section repliable intitulée **AUDIO**.

Après autorisation, afficher les entrées et sorties audio accessibles au navigateur sous forme de petits boutons discrets, sans menus déroulants.

Permettre :

- La sélection de l’entrée microphone du clavecin.
- La sélection de la sortie lorsque le navigateur le permet.
- Le rafraîchissement de la liste des périphériques.
- L’affichage du périphérique actif et de l’état de connexion.

Si la sélection de sortie n’est pas disponible, indiquer que la sortie système est utilisée.

Pour la captation musicale, demander la désactivation de l’annulation d’écho, de la réduction de bruit et du contrôle automatique de gain lorsque ces options sont prises en charge.

**6. Effets audio et mixeur**

Créer les modules suivants pour le signal du microphone :

- **Delay** : temps de retard et feedback.
- **Reverb** : durée de réverbération et amortissement.
- **Freeze** : bouton de capture/maintien du son et niveau de sortie.
- **Chopper** : fréquence de découpage et rapport cyclique.

Pour Freeze, préciser le procédé retenu et produire un véritable maintien sonore, avec transitions douces.

Sous les effets, placer un mixeur avec des faders verticaux pour :

- Le microphone direct.
- Le delay.
- La reverb.
- Le freeze.
- Le chopper.
- Le sampler.
- Le synthétiseur d’insectes.
- Le master.

Au-dessus du fader du microphone, afficher un vu-mètre horizontal minimaliste de **3 px de hauteur**. Ajouter un indicateur de saturation et un potentiomètre de panoramique du master.

Adoucir les changements de gain pour éviter les clics. Prévoir un limiteur sur la sortie master et une commande PANIC/MUTE clairement accessible.

**7. Random sampler / pitch shifter**

Créer un sampler qui capture de courts fragments de l’entrée microphone et les rejoue avec des variations aléatoires contrôlées.

Paramètres :

- Transposition en demi-tons.
- Taille de la fenêtre de capture en millisecondes.
- Lecture inversée.
- Panoramique.
- Seuil de déclenchement de l’enregistrement automatique.
- Bouton de déclenchement manuel.
- Bouton d’activation du mode **AUTO — SILENCE GAP**.

Pour le déclenchement après un silence, ajouter un seuil de silence, une durée minimale et un délai minimum entre deux déclenchements.

Préciser si la transposition conserve la durée du fragment ou modifie aussi sa vitesse de lecture. Appliquer de courtes enveloppes aux fragments pour éviter les clics.

**8. Matrice expérimentale de routage 7 × 7**

Créer une matrice de **49 potentiomètres** pour croiser sept bus :

1. Microphone.
2. Delay.
3. Reverb.
4. Freeze.
5. Chopper.
6. Sampler.
7. Synthétiseur d’insectes.

Les lignes représentent les sources et les colonnes les destinations. Chaque potentiomètre contrôle un gain d’envoi.

Définir explicitement le point d’entrée de chaque destination. Pour le synthétiseur d’insectes, les envois peuvent alimenter son analyseur ou son excitation selon le procédé choisi.

Permettre les boucles de feedback entre effets avec un retard minimal dans les cycles et des limites de gain adaptées. Initialiser les croisements à zéro et fournir un bouton de remise à zéro de la matrice.

**9. Vidéo : presets et réactivité audio**

Placer les commandes vidéo sous la section audio.

Utiliser une analyse commune du microphone — amplitude, transitoires et bandes de fréquences — pour piloter les visuels. Ajouter un réglage de sensibilité et un lissage de la réponse.

**Preset A — Noctiluques**

Créer un essaim de particules lumineuses inspirées des noctiluques. Elles doivent scintiller tout en conservant une continuité perceptible de mouvement, avec des traînées ou une persistance réglée avec finesse.

Utiliser un comportement de type boids : séparation, alignement et cohésion.

Commandes :

- Sensibilité audio.
- Taille globale des noctiluques.
- Nombre de particules : **50 par défaut**.
- Taille des points lumineux.
- Rayon de voisinage.
- Vitesse.

Distinguer clairement la taille du halo et celle du point central pour éviter deux commandes redondantes.

**Preset B — Insectes audiovisuels**

Créer un second système de particules évoquant le déplacement et le comportement d’insectes.

Ajouter un synthétiseur d’insectes avec la Web Audio API : stridulations, impulsions et bourdonnements. Les événements peuvent être déclenchés par les attaques ou le niveau du microphone.

Prévoir des contrôles de densité, vitesse, hauteur, durée, modulation et niveau sonore. Permettre d’activer séparément les insectes visuels et leur synthèse sonore.

**10. Éditeur Hydra**

Ajouter un champ multiligne permettant de coller et de modifier du code Hydra.

Inclure :

- RUN/APPLY.
- STOP.
- Un affichage lisible des erreurs.
- Un exemple initial.
- La sauvegarde du code actif dans les cues.

Exécuter le code uniquement sur action explicite. Réutiliser les données d’analyse du microphone sans demander une seconde capture audio.

Intégrer la sortie Hydra à la même chaîne d’aperçu, de projection et de mapping que les autres presets.

**11. Contrôle DMX**

Créer une section DMX pour trois projecteurs reliés à une interface uDMX.

Ne pas supposer que chaque projecteur utilise un seul canal. Prévoir pour chacun une adresse de départ et un profil de canaux configurable : dimmer, RGB ou autres fonctions selon le matériel.

Inclure :

- Les niveaux et commandes propres à chaque projecteur.
- Un indicateur de connexion.
- Un bouton BLACKOUT.
- Une animation **UP/DOWN**, avec vitesse et amplitude.
- Une animation **RANDOM FLASH**, avec fréquence et intensité.
- Des boutons ON/OFF indépendants pour les animations.

Mémoriser les paramètres DMX dans les cues. Définir le comportement de priorité entre contrôle manuel et animations, ainsi que le comportement de STOP et de perte de connexion.

**12. Aperçu et fenêtre de projection détachable**

Afficher en permanence un aperçu du rendu vidéo.

Ajouter une icône en forme de flèche pour ouvrir une fenêtre de projection indépendante, déplaçable manuellement vers un second écran. Conserver l’aperçu dans la fenêtre principale.

La fenêtre de projection doit proposer un affichage plein écran sans commandes visibles pendant le concert.

Utiliser une simulation visuelle unique et partager son rendu entre aperçu et projection, afin d’éviter deux essaims qui évoluent différemment. La fermeture de la fenêtre de projection ne doit pas interrompre le moteur principal.

**13. Mapping, WARP et morphing**

À côté de l’aperçu, ajouter un bouton **WARP** qui active le mode de calibration.

Prévoir :

- Quatre poignées pour la correction de perspective.
- Un masque polygonal pour découper la zone projetée selon la forme du clavecin.
- Une grille de déformation avec des points supplémentaires pour les transformations locales.
- Des positions de contrôle mémorisables et une interpolation pour le morphing.
- Une mire de calibration.
- Des commandes RESET, SAVE et LOCK.

Distinguer la correction de perspective, le masque de découpe et le morphing. Les poignées doivent être visibles uniquement dans le mode d’édition, jamais dans la sortie de concert.

**14. Validation et livrables**

Livrer une application fonctionnelle, avec les instructions d’installation, de lancement local et de connexion du pont uDMX.

Vérifier au minimum :

- La capture et le traitement réels du microphone.
- Le fonctionnement des effets, du sampler et du mixeur.
- L’enregistrement et le rappel des cues.
- La continuité entre aperçu et projection détachable.
- La sauvegarde et la restauration du mapping.
- L’exécution du code Hydra et l’affichage des erreurs.
- Les commandes DMX sur matériel lorsqu’il est disponible.

Identifier explicitement les fonctions testées uniquement en simulation. Aucun contrôle ne doit être présenté comme fonctionnel s’il n’est pas relié à son moteur.

