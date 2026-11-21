1 : L'interface web affiche des textes poétiques ; 
2 : le style général s'inspire de Ryo Ikeda, avec un effet granuleux ; 
3 : le son repose également principalement sur ce type de bruit granuleux caractéristique de Ryo Ikeda.

---

4 : Ajouter des variations en fonction du nombre de traits de chaque mot : plus un caractère comporte de traits, plus la gamme sonore est large et plus l'amplitude des variations est importante, et inversement. 
5: Utiliser simultanément un affichage en anglais en plein écran, avec les caractères disposés en une sphère semblable à une planète, accompagnée à chaque fois d'un clignotement de l'écran.

6: Je souhaite obtenir un son numérique minimaliste, froid, sec et précis. J'utilise trois éléments sonores : des impulsions sinusoïdales courtes dans les basses fréquences, de légers bips sinusoïdaux dans les hautes fréquences, et des particules de bruit blanc filtrées par un filtre passe-bande.

7: La plupart des sons ne durent que quelques dizaines de millisecondes, avec un attaque nette et pratiquement aucune résonance. Le rythme doit d’abord être régulier, comme un compteur mécanique, puis sauter occasionnellement un temps, ou laisser apparaître soudainement une petite série d’impulsions denses, suivie d’un silence complet. Les sauts entre les basses et les hautes fréquences doivent être clairement perceptibles, les hautes fréquences restant légères et fines. L’ensemble doit rester sec, sans aucune réverbération.
Il ne s’agit pas d’un clignotement de l’image, mais d’un clignotement de chaque caractère pris individuellement lorsque la souris passe dessus.

---


##  typologie synthétisée:

1. **Compter les traits des lettres**
2. **Régler le son selon le mot**
3. **Jouer le coup de basse sec**
4. **Lancer le petit bip aigu**
5. **Créer le grésillement**
6. **Casser le rythme du métronome**
7. **Dessiner la planète de lettres**
8. **Allumer la lettre sous la souris**


9. **Count the strokes in the letters**  [ALGO]
10. **Adjust the sound based on the word**  [MUSIC MAPPING]
11. **Play a sharp bass note** [MUSIC COMPOSITION ]
12. **Play the high-pitched beep** [MUSIC]
13. **Create the crackling sound** [MUSIC]
14. **Break the metronome’s rhythm** [TIME]
15. **Draw the planet of letters** [VISUAL]
16. **Light up the letter under the mouse**  [INTERFACE]

### 1. `analyzeStrokeCount(caractère)`
* **Explication :** Compte le nombre de traits ou de segments d'un caractère pour mesurer sa densité visuelle.
* **Exemple :** La lettre **« I »** = 1 trait (faible complexité) ; la lettre **« B »** ou un idéogramme = 4+ traits (forte complexité).

---

### 2. `mapStrokeToSoundRange(nbTraits)`
* **Explication :** Ajuste la largeur du registre fréquentiel et l'amplitude des variations sonores selon le nombre de traits.
* **Exemple :** Un mot simple reste confiné entre **100 et 120 Hz** ; un mot complexe oscille violemment entre **40 Hz et 14 000 Hz**.

---

### 3. `synthLowPulse(fréquence, durée)`
* **Explication :** Génère une impulsion sinusoïdale pure dans les basses, très brève, tranchante et sans réverbération.
* **Exemple :** Un coup sec à **50 Hz** pendant **30 ms**, comme un « pop » mécanique numérique.

---

### 4. `synthHighBeep(fréquence, durée)`
* **Explication :** Produit un micro-bip sinusoïdal dans les très hautes fréquences, fin, froid et précis.
* **Exemple :** Un signal pur à **12 000 Hz** de **15 ms**, clair et sans résonance.

---

### 5. `synthFilteredNoise(fréquenceCentrale, durée)`
* **Explication :** Isole une particule de bruit blanc avec un filtre passe-bande pour créer le grain granuleux caractéristique de Ryoji Ikeda.
* **Exemple :** Un micro-crépitement numérique centré sur **3 500 Hz** d'une durée de **20 ms**.

---

### 6. `scheduleAgenticRhythm(état)`
* **Explication :** Pilote la cadence : métronome régulier, saut soudain d'un temps, rafale de clics denses ou coupure vers le silence complet.
* **Exemple :** Trois battements réguliers (*tic… tic… tic…*), un temps sauté (*vide*), une salve de 5 impulsions rapides (*t-t-t-t-t*), puis silence absolu.

---

### 7. `projectToPlanetSphere(texte)`
* **Explication :** Calcule les coordonnées 3D pour disposer chaque caractère anglais sur la surface d'une sphère planétaire en plein écran.
* **Exemple :** Répartit 400 lettres sur une sphère en rotation lente, recouverte d'un filtre visuel granuleux monochrome.

---

### 8. `triggerGlyphHoverFlash(caractère)`
* **Explication :** Fait clignoter brièvement et individuellement le caractère survolé par la souris, sans faire clignoter le reste de l'écran.
* **Exemple :** Le curseur passe sur la lettre **« K »** : elle s'inverse en blanc pur pendant **40 ms** en déclenchant un micro-bip synchrone.