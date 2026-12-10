<html>
<body>
<!--StartFragment--><h1><span>Explication du fichier Main.kt – Application Réveille TOI !</span></h1><h2><span>1. Objectif du fichier Main</span></h2><p><span>Le fichier Main.kt constitue une partie centrale de notre application de réveil.</span></p><p><span>Il permet de gérer :</span></p><ul><li><p><span>La création des alarmes.</span></p></li><li><p><span>La modification des alarmes.</span></p></li><li><p><span>La suppression des alarmes.</span></p></li><li><p><span>L'activation et la désactivation des alarmes.</span></p></li><li><p><span>La sauvegarde et le chargement des alarmes.</span></p></li><li><p><span>La vérification de l'heure.</span></p></li><li><p><span>Le déclenchement des sonneries.</span></p></li><li><p><span>Le lancement du jeu de mots cachés.</span></p></li><li><p><span>L'arrêt de l'alarme lorsque l'utilisateur gagne le jeu.</span></p></li><li><p><span>L'affichage de l'interface graphique.</span></p></li></ul><p><span>Nous utilisons Kotlin et Compose Desktop pour développer l'application graphique.</span></p><p><span>Le fichier est divisé en cinq grandes parties :</span></p><ol start="1"><li><p><span>Le modèle de données.</span></p></li><li><p><span>La sauvegarde et le chargement des alarmes.</span></p></li><li><p><span>La logique du réveil.</span></p></li><li><p><span>L'interface graphique.</span></p></li><li><p><span>Le point d'entrée de l'application.</span></p></li></ol><div><hr></div><h2><span>2. Les importations</span></h2><h3><span>2.1. La bibliothèque Compose</span></h3><pre><code><span>import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.*
import androidx.compose.runtime.*</span></code></pre><p><span>Compose est une bibliothèque permettant de créer des interfaces graphiques de manière déclarative.</span></p><p><span>Contrairement à Swing, où nous manipulons directement les composants graphiques, Compose permet de décrire ce que l'interface doit afficher en fonction de l'état de l'application.</span></p><p><span>Lorsque cet état change, Compose peut automatiquement mettre à jour les parties concernées de l'interface.</span></p><p><span>Les principaux composants utilisés sont :</span></p>
Composant | Rôle
-- | --
Column | Dispose les éléments verticalement
Row | Dispose les éléments horizontalement
Text | Affiche du texte
Button | Crée un bouton
Card | Crée une carte graphique
Switch | Crée un interrupteur
Spacer | Ajoute un espace vide
Modifier | Personnalise un composant
Window | Crée une fenêtre
MaterialTheme | Applique un thème graphique

<h3><span>4.1. La fonction lireJours()</span></h3><pre><code><span>fun lireJours(texte: String): Set&lt;String&gt; =
    texte.split(',')
        .map { it.trim() }
        .filter { it in joursSemaine }
        .toSet()</span></code></pre><p><span>Cette fonction permet de transformer une chaîne de caractères contenant plusieurs jours en un ensemble de jours valides.</span></p><p><span>Par exemple :</span></p><pre><code><span>lireJours("Lun, Mar, Ven")</span></code></pre><p><span>Le résultat est un ensemble contenant Lun, Mar et Ven.</span></p><p><span>Cette fonction utilise plusieurs opérations successives.</span></p><h3><span>La fonction split()</span></h3><pre><code><span>texte.split(',')</span></code></pre><p><span>La fonction split() permet de découper une chaîne de caractères selon un séparateur.</span></p><p><span>Exemple :</span></p><pre><code><span>"Lun, Mar, Ven".split(',')</span></code></pre><p><span>Résultat :</span></p><pre><code><span>["Lun", " Mar", " Ven"]</span></code></pre><h3><span>La fonction map() et trim()</span></h3><pre><code><span>.map { it.trim() }</span></code></pre><p><span>La fonction map() permet de transformer chaque élément de la liste.</span></p><p><span>Le mot-clé it représente l'élément actuellement parcouru.</span></p><p><span>La fonction trim() permet de supprimer les espaces inutiles au début et à la fin d'une chaîne de caractères.</span></p><p><span>Résultat :</span></p><pre><code><span>["Lun", "Mar", "Ven"]</span></code></pre><h3><span>La fonction filter()</span></h3><pre><code><span>.filter { it in joursSemaine }</span></code></pre><p><span>La fonction filter() permet de conserver uniquement les éléments qui respectent une condition.</span></p><p><span>L'opérateur in permet de vérifier si un élément appartient à une collection.</span></p><p><span>Par exemple :</span></p><pre><code><span>"Lun" in joursSemaine</span></code></pre><p><span>Retourne true.</span></p><p><span>En revanche :</span></p><pre><code><span>"Bonjour" in joursSemaine</span></code></pre><p><span>Retourne false.</span></p><p><span>Cette instruction permet donc d'éliminer les jours invalides.</span></p><h3><span>La fonction toSet()</span></h3><pre><code><span>.toSet()</span></code></pre><p><span>Cette fonction transforme une liste en ensemble.</span></p><p><span>Contrairement à une liste, un Set ne contient pas de doublons.</span></p><p><span>Par exemple :</span></p><pre><code><span>lireJours("Lun, Mar, Lun, Bonjour")</span></code></pre><p><span>Retourne un ensemble contenant uniquement Lun et Mar.</span></p><h3><span>Version simplifiée avec une boucle</span></h3><p><span>La fonction lireJours() pourrait également être écrite de cette manière :</span></p><pre><code><span>fun lireJours(texte: String): Set&lt;String&gt; {
    val resultat = mutableSetOf&lt;String&gt;()

    for (element in texte.split(',')) {
        val jour = element.trim()

        if (jour in joursSemaine) {
            resultat.add(jour)
        }
    }

    return resultat
}</span></code></pre><p><span>Les deux versions ont le même objectif.</span></p><p><span>La première utilise les fonctions de manipulation de collections proposées par Kotlin.</span></p><h3><span>4.2. La fonction formaterJours()</span></h3><pre><code><span>fun formaterJours(jours: Set&lt;String&gt;): String =
    joursSemaine.filter { it in jours }
        .joinToString(", ")</span></code></pre><p><span>Cette fonction réalise l'opération inverse de lireJours() pour les jours valides.</span></p><p><span>Elle transforme un ensemble de jours en une chaîne de caractères.</span></p><pre><code><span>formaterJours(setOf("Ven", "Lun", "Mer"))</span></code></pre><p><span>Résultat :</span></p><pre><code><span>"Lun, Mer, Ven"</span></code></pre><p><span>La fonction filter() permet de conserver uniquement les jours sélectionnés.</span></p><p><span>Comme nous parcourons joursSemaine, les jours sont automatiquement remis dans l'ordre de la semaine.</span></p><p><span>La fonction joinToString() permet ensuite de réunir les éléments dans une seule chaîne de caractères en utilisant une virgule comme séparateur.</span></p><h3><span>4.3. La fonction jourAujourdhui()</span></h3><pre><code><span>fun jourAujourdhui(
    date: LocalDate = LocalDate.now()
): String =
    joursSemaine[date.dayOfWeek.ordinal]</span></code></pre><p><span>Cette fonction permet de récupérer le jour de la semaine correspondant à une date.</span></p><pre><code><span>LocalDate.now()</span></code></pre><p><span>Permet de récupérer la date actuelle.</span></p><pre><code><span>date.dayOfWeek</span></code></pre><p><span>Permet de récupérer le jour de la semaine.</span></p><pre><code><span>date.dayOfWeek.ordinal</span></code></pre><p><span>Permet de récupérer la position du jour dans l'énumération DayOfWeek.</span></p><p><span>Par exemple, lundi possède l'indice 0 et jeudi possède l'indice 3.</span></p><pre><code><span>joursSemaine[3]</span></code></pre><p><span>Retourne donc "Jeu".</span></p><p><span>Cette fonction est utilisée pour vérifier si une alarme doit sonner aujourd'hui.</span></p><div><hr></div><h2><span>5. La sauvegarde et le chargement des alarmes</span></h2><p><span>La sauvegarde permet de conserver les alarmes même lorsque l'utilisateur ferme l'application.</span></p><p><span>Sans sauvegarde, toutes les alarmes seraient perdues lorsque l'application se termine.</span></p><p><span>Nous utilisons un fichier au format .properties.</span></p><p><span>Ce format permet de stocker les données sous la forme clé = valeur.</span></p><p><span>Par exemple :</span></p><pre><code><span>nombre=1
alarme.0.heure=08:00
alarme.0.jours=Lun, Mer
alarme.0.active=true
alarme.0.sonnerie=Piano doux
alarme.0.niveau=NORMAL
alarme.0.theme=ANIMAUX</span></code></pre><p><span>Chaque alarme possède un indice permettant de distinguer ses informations de celles des autres alarmes.</span></p><h2><span>6. La fonction chargerAlarmes() – Très importante</span></h2><pre><code><span>fun chargerAlarmes(chemin: Path): List&lt;Alarme&gt; {
    if (Files.notExists(chemin)) return emptyList()

    val p = Properties()

    Files.newInputStream(chemin).use {
        p.load(it)
    }

    val nombre = p.getProperty("nombre").toInt()

    return List(nombre) { i -&gt;
        val prefixe = "alarme.$i."

        Alarme(
            heure = p.getProperty(prefixe + "heure"),
            jours = p.getProperty(prefixe + "jours"),
            active = p.getProperty(prefixe + "active") == "true",
            sonnerie = p.getProperty(prefixe + "sonnerie"),
            niveau = NiveauDifficulte.valueOf(
                p.getProperty(prefixe + "niveau")
            ),
            theme = ThemeMotsCaches.valueOf(
                p.getProperty(prefixe + "theme")
            )
        )
    }
}</span></code></pre><p><span>Cette fonction permet de récupérer les alarmes précédemment enregistrées.</span></p><p><span>Elle reçoit en paramètre le chemin du fichier et retourne une liste d'objets Alarme.</span></p><h3><span>6.1. Vérification de l'existence du fichier</span></h3><pre><code><span>if (Files.notExists(chemin)) return emptyList()</span></code></pre><p><span>Cette instruction vérifie si le fichier de sauvegarde existe.</span></p><p><span>Lors du premier lancement de l'application, aucun fichier n'a encore été créé.</span></p><p><span>Dans ce cas, la fonction retourne une liste vide grâce à emptyList().</span></p><p><span>Cela évite d'essayer</span></p><!--EndFragment-->
</body>
</html>