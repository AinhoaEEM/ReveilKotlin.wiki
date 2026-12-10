<html>
<body>
<!--StartFragment--><h1><span>3. Fichier MotsCaches.kt</span></h1><h2><span>Objectif</span></h2><p><span>Ce fichier contient la logique métier du jeu de mots cachés. Il permet de générer une grille aléatoire, de vérifier les mots sélectionnés et de déterminer la victoire.</span></p><h2><span>L'énumération NiveauDifficulte</span></h2><p><span>Elle définit la taille de la grille et le nombre de mots souhaité.</span></p>
Niveau | Grille | Mots
-- | -- | --
Facile | 6 × 6 | 2
Normal | 8 × 8 | 3
Difficile | 10 × 10 | 5
Extrême | 12 × 12 | 8

<h2><span>Résumé pour la soutenance</span></h2><p><span>Ce fichier génère une grille de mots cachés selon le thème et le niveau sélectionnés. Les mots sont placés aléatoirement dans huit directions possibles, puis les cases vides sont remplies avec des lettres aléatoires. Lorsque le joueur sélectionne deux cases, le programme reconstruit le mot et vérifie s'il est recherché. Une fois tous les mots trouvés, la partie est considérée comme gagnée.</span></p><!--EndFragment-->
</body>
</html>