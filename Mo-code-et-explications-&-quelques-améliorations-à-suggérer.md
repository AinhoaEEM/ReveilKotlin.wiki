# Résumé technique de « Réveille TOI ! »

## Stack
- Kotlin avec Compose Desktop (interface), projet Amper (module.yaml)
- MusicTheory (ru.titovtima:MusicTheory-jvm) pour construire les notes, accords et gammes
- javax.sound.midi (Java) pour jouer les sons

## Structure des fichiers
- main.kt : modèle Alarme, sauvegarde, logique EtatReveil, écran principal, main()
- DialogueAlarme.kt : fenêtre de création/modification d'une alarme
- DialogueMotsCaches.kt : fenêtre bloquante affichée quand l'alarme sonne
- MotsCaches.kt : niveaux, thèmes, génération et logique de la grille
- Sonnerie.kt : sonneries (enum) et lecteur MIDI

## Fonctionnement général

### 1. Démarrage
- main() crée un seul EtatReveil et ouvre la fenêtre.
- App charge les alarmes depuis ~/.reveilkotlin/alarmes.properties (liste vide si le fichier n'existe pas).

### 2. Interface (Compose)
- L'interface est décrite par des fonctions @Composable ; Compose les redessine automatiquement quand un état change.
- Les états sont des mutableStateOf / mutableStateListOf (liste des alarmes, indexEdition, occurrence).
- Les composants stockent presque rien : ils reçoivent des données et renvoient les actions par des callbacks (onChangement, onValider...).

### 3. Création et modification
- indexEdition vaut null (fermé), -1 (nouvelle alarme) ou un index (modification).
- DialogueAlarme valide, puis enregistrer() écrit le fichier et met à jour la liste à l'écran.
- Chaque changement (interrupteur, suppression, validation) réécrit tout le fichier.

### 4. Détection de l'alarme
- Un LaunchedEffect lance une boucle qui appelle verifierAlarmes() toutes les secondes (delay(1000), sans bloquer l'interface).
- verifierAlarmes() compare la minute actuelle (HH:mm et jour) aux alarmes actives. derniereMinute évite de déclencher plusieurs fois dans la même minute.
- Si une alarme correspond et qu'aucune ne sonne déjà :
  - la fenêtre d'édition se ferme
  - une partie de mots cachés est créée
  - occurrence est renseignée
  - la sonnerie démarre

### 5. Alarme qui sonne
- Quand occurrence != null, App affiche DialogueMotsCaches, une fenêtre modale impossible à fermer (ni clic extérieur, ni Échap).
- La croix de la fenêtre principale est aussi bloquée (fermetureAutorisee).
- Le joueur clique sur la première puis la dernière lettre d'un mot. PartieMotsCaches.selectionner() vérifie que c'est une ligne, une colonne ou une diagonale, lit les lettres (à l'endroit ou à l'envers) et les compare aux mots cachés.
- Si le mot est bon, une nouvelle partie est renvoyée (données immuables), ce qui déclenche le redessin.
- Quand tous les mots sont trouvés, validerVictoire() arrête le son et remet occurrence à null : le dialogue disparaît.

### 6. Génération de la grille
- Le niveau fixe la taille de la grille et le nombre de mots (de 6x6 avec 2 mots à 12x12 avec 8).
- Les mots du thème sont normalisés (majuscules, sans accents ni espaces), mélangés, puis placés au hasard : 100 essais par mot, dans 8 directions, avec croisement possible si la lettre est identique.
- Les cases vides sont remplies de lettres aléatoires.
- Seuls les mots réellement placés sont à trouver : la grille est toujours gagnable.

### 7. Son
- Sonnerie est un singleton. demarrer(nom) lance un thread démon qui boucle sur les notes de la sonnerie (noteOn, sleep, noteOff) tant que enCours est vrai.
- @Volatile rend enCours visible entre le thread du son et celui de l'interface. arreter() met simplement enCours à false.
- Les sonneries sont des valeurs d'une enum : instrument MIDI, liste de notes (venant de MusicTheory) et durée d'une note.
- Le bouton d'écoute de DialogueAlarme joue un aperçu via demarrerApercu, ignoré si une vraie alarme sonne.

## Format de sauvegarde
```
nombre=2
alarme.0.heure=07:30
alarme.0.jours=Lun, Mar, Mer
alarme.0.active=true
alarme.0.sonnerie=Piano doux
alarme.0.niveau=NORMAL
alarme.0.theme=ANIMAUX
alarme.1....
```

## Limites connues
- Une seule alarme sonne à la fois : si deux tombent à la même minute, la deuxième est ignorée.
- Si le fichier est illisible, un message s'affiche, mais ajouter une alarme l'écrasera.
- L'appli doit rester ouverte pour sonner (d'où le démarrage automatique Windows).