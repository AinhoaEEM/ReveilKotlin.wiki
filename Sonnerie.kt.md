<html>
<body>
<!--StartFragment--><h1><span>Explication du code de gestion des sonneries</span></h1><h2><span>1. Objectif du code</span></h2><p><span>Ce code, écrit en Kotlin, permet de gérer les différentes sonneries de notre application d'alarme. Il permet de générer des sons sans utiliser de fichiers audio externes comme des fichiers MP3.</span></p><p><span>Pour cela, nous utilisons deux bibliothèques :</span></p><ul><li><p><span>MusicTheory : permet de construire des notes, des accords et des gammes musicales.</span></p></li><li><p><span>Java MIDI : permet de transformer les notes musicales en sons audibles grâce à un synthétiseur.</span></p></li></ul><p><span>Le code est divisé en trois grandes parties :</span></p><ul><li><p><span>La construction des notes, des accords et des gammes musicales.</span></p></li><li><p><span>La définition des différentes sonneries disponibles.</span></p></li><li><p><span>La gestion du démarrage, de la lecture et de l'arrêt des sonneries.</span></p></li></ul><h2><span>2. Les importations</span></h2><pre><code><span>import ru.titovtima.musicTheory.Chord
import ru.titovtima.musicTheory.Key
import ru.titovtima.musicTheory.Note
import ru.titovtima.musicTheory.NoteWithOctave
import javax.sound.midi.MidiSystem</span></code></pre><p><span>Les importations permettent d'utiliser des classes déjà développées dans des bibliothèques externes ou dans Java.</span></p><ul><li><p><span>Chord : représente un accord musical.</span></p></li><li><p><span>Key : représente une tonalité musicale.</span></p></li><li><p><span>Note : représente une note musicale.</span></p></li><li><p><span>NoteWithOctave : représente une note associée à une octave.</span></p></li><li><p><span>MidiSystem : permet d'accéder au synthétiseur MIDI de Java.</span></p></li></ul><p><span>MusicTheory permet donc de construire les notes musicales, tandis que MIDI permet de les jouer.</span></p><h2><span>3. La constante SILENCE</span></h2><pre><code><span>const val SILENCE = -1</span></code></pre><p><span>Cette constante représente une absence de son.</span></p><p><span>Le mot-clé val indique que la valeur ne peut pas être modifiée. Le mot-clé const indique que cette valeur est connue dès la compilation.</span></p><p><span>Lorsque le programme rencontre la valeur -1 dans une liste de notes, il effectue une pause sans jouer de son.</span></p><h2><span>4. La fonction note()</span></h2><pre><code><span>fun note(nom: String, octave: Int): Int =
    NoteWithOctave(Note(nom), octave).noteId</span></code></pre><p><span>Cette fonction permet de transformer une note musicale en un identifiant numérique.</span></p><p><span>Elle reçoit deux paramètres :</span></p><ul><li><p><span>nom : le nom de la note musicale.</span></p></li><li><p><span>octave : permet de déterminer si la note est grave ou aiguë.</span></p></li></ul><p><span>La fonction retourne un entier représentant la note.</span></p><p><span>L'instruction Note(nom) crée une note musicale à partir de son nom.</span></p><p><span>L'instruction NoteWithOctave(Note(nom), octave) associe une octave à cette note.</span></p><p><span>Enfin, noteId permet de récupérer son identifiant numérique.</span></p><p><span>Cette fonction peut également être écrite de manière plus détaillée :</span></p><pre><code><span>fun note(nom: String, octave: Int): Int {
    val maNote = Note(nom)
    val noteComplete = NoteWithOctave(maNote, octave)
    return noteComplete.noteId
}</span></code></pre><p><span>Les deux écritures sont équivalentes.</span></p><p><span>La bibliothèque utilise la notation musicale internationale :</span></p><ul><li><p><span>C = Do</span></p></li><li><p><span>D = Ré</span></p></li><li><p><span>E = Mi</span></p></li><li><p><span>F = Fa</span></p></li><li><p><span>G = Sol</span></p></li><li><p><span>A = La</span></p></li><li><p><span>B = Si</span></p></li></ul><h2><span>5. La fonction accord()</span></h2><pre><code><span>fun accord(nom: String, octave: Int): List&lt;Int&gt; {
    val chord = Chord(nom)
    val racine = chord.note.noteId + 12 * octave

    val ecarts = when (chord.type) {
        "" -&gt; listOf(0, 4, 7)
        "m" -&gt; listOf(0, 3, 7)
        "7" -&gt; listOf(0, 4, 7, 10)
        "m7" -&gt; listOf(0, 3, 7, 10)
        "maj7" -&gt; listOf(0, 4, 7, 11)
        "dim" -&gt; listOf(0, 3, 6)
        "sus4" -&gt; listOf(0, 5, 7)
        "sus2" -&gt; listOf(0, 2, 7)
        else -&gt; listOf(0, 4, 7)
    }

    return ecarts.map { racine + it }
}</span></code></pre><p><span>Cette fonction permet de construire une liste de notes correspondant à un accord musical.</span></p><p><span>Un accord est un ensemble de plusieurs notes musicales.</span></p><h3><span>5.1. Création de l'accord</span></h3><pre><code><span>val chord = Chord(nom)</span></code></pre><p><span>Cette instruction crée un accord à partir du nom reçu en paramètre.</span></p><p><span>Par exemple, Chord("Am") représente un accord de La mineur.</span></p><p><span>La propriété chord.note permet de récupérer la note principale de l'accord et chord.type permet de récupérer son type.</span></p><h3><span>5.2. Calcul de la racine</span></h3><pre><code><span>val racine = chord.note.noteId + 12 * octave</span></code></pre><p><span>La racine représente la note de départ de l'accord.</span></p><p><span>Une octave contient 12 demi-tons. C'est pour cette raison que nous multiplions l'octave par 12.</span></p><h3><span>5.3. L'instruction when</span></h3><pre><code><span>val ecarts = when (chord.type) {
    "" -&gt; listOf(0, 4, 7)
    "m" -&gt; listOf(0, 3, 7)
    else -&gt; listOf(0, 4, 7)
}</span></code></pre><p><span>Le when est l'équivalent du switch en Java. Cependant, en Kotlin, il peut directement retourner une valeur.</span></p><p><span>Selon le type d'accord, le programme sélectionne une liste d'écarts en demi-tons.</span></p><p><span>Par exemple :</span></p><ul><li><p><span>Un accord majeur possède les écarts 0, 4 et 7.</span></p></li><li><p><span>Un accord mineur possède les écarts 0, 3 et 7.</span></p></li><li><p><span>Un accord diminué possède les écarts 0, 3 et 6.</span></p></li></ul><p><span>Le else permet de définir un accord majeur par défaut lorsque le type n'est pas reconnu par le when.</span></p><h3><span>5.4. La fonction map et le mot-clé it</span></h3><pre><code><span>return ecarts.map { racine + it }</span></code></pre><p><span>La fonction map permet de parcourir une liste et de transformer chacun de ses éléments afin de créer une nouvelle liste.</span></p><p><span>Le mot-clé it représente l'élément actuellement parcouru.</span></p><p><span>Par exemple, si la racine est égale à 48 et que les écarts sont 0, 4 et 7, le programme effectue les opérations suivantes :</span></p><ul><li><p><span>48 + 0 = 48</span></p></li><li><p><span>48 + 4 = 52</span></p></li><li><p><span>48 + 7 = 55</span></p></li></ul><p><span>La liste retournée est donc [48, 52, 55].</span></p><p><span>Cette instruction peut également être écrite avec une boucle classique :</span></p><pre><code><span>val resultat = mutableListOf&lt;Int&gt;()

for (ecart in ecarts) {
    resultat.add(racine + ecart)
}

return resultat</span></code></pre><p><span>L'utilisation de map permet de rendre le code plus court.</span></p><h2><span>6. La fonction gamme()</span></h2><pre><code><span>fun gamme(nomTonalite: String, octave: Int): List&lt;Int&gt; {
    val tonalite = Key(nomTonalite)
    val depart = tonalite.tonic.noteId + 12 * octave

    return tonalite.mode.degrees.map {
        depart + it
    } + (depart + 12)
}</span></code></pre><p><span>Cette fonction permet de construire une gamme musicale.</span></p><p><span>Une gamme est une succession de notes musicales respectant des intervalles déterminés.</span></p><pre><code><span>val tonalite = Key(nomTonalite)</span></code></pre><p><span>Cette instruction crée une tonalité musicale.</span></p><pre><code><span>val depart = tonalite.tonic.noteId + 12 * octave</span></code></pre><p><span>Cette instruction permet de calculer la note de départ de la gamme.</span></p><pre><code><span>tonalite.mode.degrees</span></code></pre><p><span>Cette propriété permet de récupérer les écarts entre la note de départ et les différentes notes de la gamme, fournis par la bibliothèque MusicTheory.</span></p><pre><code><span>+ (depart + 12)</span></code></pre><p><span>Cette instruction ajoute la note de départ une octave plus haut afin de terminer la gamme.</span></p><p><span>Par exemple, une gamme de Do majeur contient les notes suivantes :</span></p><p><span>Do – Ré – Mi – Fa – Sol – La – Si – Do.</span></p><h2><span>7. L'énumération TypeSonnerie</span></h2><pre><code><span>enum class TypeSonnerie(
    val nom: String,
    val instrument: Int,
    val notes: List&lt;Int&gt;,
    val dureeNoteMs: Int
)</span></code></pre><p><span>Une enum class est une énumération. Elle permet de définir un ensemble de valeurs prédéfinies.</span></p><p><span>Dans notre application, chaque sonnerie possède quatre attributs :</span></p><ul><li><p><span>nom : le nom de la sonnerie affiché dans l'interface.</span></p></li><li><p><span>instrument : l'identifiant de l'instrument MIDI utilisé.</span></p></li><li><p><span>notes : la liste des notes à jouer.</span></p></li><li><p><span>dureeNoteMs : la durée de chaque note en millisecondes.</span></p></li></ul><p><span>Les sonneries disponibles sont :</span></p>
Sonnerie | Instrument MIDI | Durée d'une note
-- | -- | --
Boîte à musique | 10 | 300 ms
Piano doux | 0 | 500 ms
Marimba | 12 | 180 ms
Vibraphone | 11 | 250 ms
Flûte | 73 | 300 ms
Bip électronique | 80 | 120 ms

<p><span>L'utilisation d'une énumération permet de centraliser toutes les sonneries disponibles et de faciliter l'ajout de nouvelles sonneries.</span></p><h3><span>7.1. Exemple de la sonnerie Piano doux</span></h3><pre><code><span>PIANO_DOUX(
    "Piano doux",
    0,
    accord("Am", 4) + accord("Am", 4).reversed(),
    500
)</span></code></pre><p><span>Cette sonnerie utilise un piano et les notes d'un accord de La mineur.</span></p><p><span>La durée de chaque note est de 500 millisecondes.</span></p><h3><span>7.2. La fonction reversed()</span></h3><pre><code><span>accord("Am", 4).reversed()</span></code></pre><p><span>La fonction reversed() permet d'inverser l'ordre des éléments d'une liste.</span></p><p><span>Par exemple :</span></p><p><span>Liste initiale : La, Do, Mi.</span></p><p><span>Liste inversée : Mi, Do, La.</span></p><p><span>Le symbole + permet de concaténer les deux listes.</span></p><p><span>Le résultat est donc :</span></p><p><span>La – Do – Mi – Mi – Do – La.</span></p><p><span>Les notes sont jouées successivement et non simultanément. On parle donc d'un arpège.</span></p><h2><span>8. L'objet Sonnerie et le patron Singleton</span></h2><pre><code><span>object Sonnerie {
    ...
}</span></code></pre><p><span>En Kotlin, le mot-clé object permet de créer un Singleton.</span></p><p><span>Le Singleton est un patron de conception qui permet de disposer d'une seule instance d'un objet.</span></p><p><span>Dans notre application, cela permet de centraliser la gestion des sonneries dans un seul objet partagé par les différentes parties de l'application.</span></p><p><span>Nous pouvons appeler directement ses fonctions sans créer une nouvelle instance :</span></p><pre><code><span>Sonnerie.demarrer("Piano doux")
Sonnerie.arreter()
Sonnerie.liste()</span></code></pre><h2><span>9. Les variables partagées et l'annotation @Volatile</span></h2><pre><code><span>@Volatile
private var enCours = false

@Volatile
private var choix = TypeSonnerie.BOITE_A_MUSIQUE</span></code></pre><p><span>La variable enCours indique si la sonnerie doit continuer à jouer.</span></p><ul><li><p><span>true : la sonnerie doit continuer.</span></p></li><li><p><span>false : la sonnerie doit s'arrêter.</span></p></li></ul><p><span>La variable choix contient la sonnerie actuellement sélectionnée.</span></p><h3><span>Pourquoi utiliser @Volatile ?</span></h3><p><span>Notre application utilise plusieurs threads :</span></p><ul><li><p><span>Le thread de l'interface graphique.</span></p></li><li><p><span>Le thread chargé de jouer la sonnerie.</span></p></li></ul><p><span>Ces deux threads peuvent accéder aux mêmes variables.</span></p><p><span>L'annotation @Volatile garantit que les modifications apportées à une variable par un thread sont visibles par les autres threads lors de leurs lectures.</span></p><p><span>Par exemple, lorsque l'utilisateur termine le mini-jeu, le thread de l'interface modifie enCours en lui attribuant la valeur false.</span></p><p><span>Le thread musical peut alors observer cette modification et arrêter la lecture.</span></p><p><span>Cependant, @Volatile ne garantit pas à lui seul la synchronisation complète de toutes les opérations entre les threads.</span></p><h2><span>10. La fonction liste()</span></h2><pre><code><span>fun liste(): List&lt;String&gt; =
    TypeSonnerie.entries.map { it.nom }</span></code></pre><p><span>Cette fonction retourne la liste des noms des sonneries disponibles.</span></p><p><span>TypeSonnerie.entries permet de récupérer toutes les valeurs de l'énumération.</span></p><p><span>La fonction map permet ensuite de récupérer uniquement le nom de chaque sonnerie.</span></p><p><span>Cette liste peut être utilisée dans une liste déroulante de l'interface graphique afin que l'utilisateur puisse choisir sa sonnerie.</span></p><p><span>Une écriture équivalente serait :</span></p><pre><code><span>fun liste(): List&lt;String&gt; {
    val noms = mutableListOf&lt;String&gt;()

    for (sonnerie in TypeSonnerie.entries) {
        noms.add(sonnerie.nom)
    }

    return noms
}</span></code></pre><h2><span>11. La fonction demarrer()</span></h2><pre><code><span>fun demarrer(nom: String) {
    choix = TypeSonnerie.entries.firstOrNull {
        it.nom == nom
    } ?: TypeSonnerie.entries.first()

    if (enCours) return

    enCours = true

    val thread = Thread { jouer() }
    thread.isDaemon = true
    thread.start()
}</span></code></pre><p><span>Cette fonction permet de démarrer la sonnerie choisie par l'utilisateur.</span></p><h3><span>11.1. La fonction firstOrNull()</span></h3><pre><code><span>TypeSonnerie.entries.firstOrNull {
    it.nom == nom
}</span></code></pre><p><span>La fonction firstOrNull() permet de rechercher le premier élément d'une liste qui respecte une condition.</span></p><p><span>Dans notre cas, elle recherche la sonnerie dont le nom correspond au nom reçu en paramètre.</span></p><p><span>Si aucune sonnerie ne correspond, elle retourne null.</span></p><h3><span>11.2. L'opérateur Elvis</span></h3><pre><code><span>?: TypeSonnerie.entries.first()</span></code></pre><p><span>L'opérateur ?: est appelé opérateur Elvis en Kotlin.</span></p><p><span>Il permet de définir une valeur par défaut lorsque la valeur précédente est null.</span></p><p><span>Si aucune sonnerie ne correspond au nom recherché, le programme sélectionne automatiquement la première sonnerie de l'énumération, c'est-à-dire la boîte à musique.</span></p><h3><span>11.3. Vérification de la lecture</span></h3><pre><code><span>if (enCours) return</span></code></pre><p><span>Cette condition vérifie si une sonnerie est déjà en cours de lecture.</span></p><p><span>Si c'est le cas, la fonction se termine sans créer volontairement un nouveau thread.</span></p><p><span>La variable choix ayant déjà été modifiée, la nouvelle sonnerie pourra être jouée lors de la prochaine répétition.</span></p><h3><span>11.4. Création du thread</span></h3><pre><code><span>enCours = true

val thread = Thread { jouer() }</span></code></pre><p><span>Un thread est un fil d'exécution permettant d'exécuter une tâche indépendamment d'une autre.</span></p><p><span>Nous utilisons un thread séparé pour jouer la sonnerie afin de ne pas bloquer l'interface graphique.</span></p><p><span>Sans ce thread, la boucle musicale pourrait empêcher l'utilisateur d'interagir avec l'application.</span></p><p><span>Dans notre application, cela permet notamment à l'utilisateur de jouer au mini-jeu pendant que l'alarme continue de sonner.</span></p><h3><span>11.5. Le thread Daemon</span></h3><pre><code><span>thread.isDaemon = true</span></code></pre><p><span>Cette instruction indique que le thread est un thread d'arrière-plan.</span></p><p><span>Il n'empêche pas la fermeture de la JVM lorsque les autres threads non-daemon sont terminés.</span></p><h3><span>11.6. Démarrage du thread</span></h3><pre><code><span>thread.start()</span></code></pre><p><span>Cette instruction démarre réellement le thread, qui exécute ensuite la fonction jouer().</span></p><h2><span>12. La fonction arreter()</span></h2><pre><code><span>fun arreter() {
    enCours = false
}</span></code></pre><p><span>Cette fonction permet de demander l'arrêt de la sonnerie.</span></p><p><span>Elle ne détruit pas directement le thread. Elle modifie simplement la variable enCours afin que la boucle musicale puisse se terminer.</span></p><p><span>Dans notre application, cette fonction peut être appelée lorsque l'utilisateur réussit le mini-jeu.</span></p><pre><code><span>Sonnerie.arreter()</span></code></pre><h2><span>13. La fonction jouer()</span></h2><p><span>La fonction jouer() est la fonction principale du système de lecture musicale.</span></p><p><span>Elle permet d'initialiser le synthétiseur, de sélectionner un instrument, de jouer les notes et de répéter la sonnerie.</span></p><p><span>Elle est déclarée private, car elle doit uniquement être utilisée à l'intérieur de l'objet Sonnerie.</span></p><h3><span>13.1. Initialisation du synthétiseur MIDI</span></h3><pre><code><span>val synthe = MidiSystem.getSynthesizer()

synthe.open()

val canal = synthe.channels[0]</span></code></pre><p><span>MidiSystem.getSynthesizer() permet de récupérer un synthétiseur MIDI.</span></p><p><span>La fonction open() permet d'ouvrir le synthétiseur afin de pouvoir l'utiliser.</span></p><p><span>La propriété channels[0] permet de sélectionner le premier canal MIDI.</span></p><p><span>Ce canal permet de choisir un instrument et de jouer des notes musicales.</span></p><h3><span>13.2. La boucle principale</span></h3><pre><code><span>while (enCours) {
    val type = choix
    ...
}</span></code></pre><p><span>La boucle while permet de répéter la sonnerie tant que la variable enCours est égale à true.</span></p><p><span>À chaque répétition, le programme récupère la sonnerie actuellement sélectionnée.</span></p><p><span>Cette boucle permet donc à l'alarme de continuer à sonner jusqu'à ce qu'une demande d'arrêt soit effectuée.</span></p><h3><span>13.3. Le changement d'instrument</span></h3><pre><code><span>var instrumentActuel = -1</span></code></pre><p><span>Cette variable permet de mémoriser l'instrument actuellement sélectionné par le programme.</span></p><pre><code><span>if (type.instrument != instrumentActuel) {
    canal.programChange(type.instrument)
    instrumentActuel = type.instrument
}</span></code></pre><p><span>Cette condition vérifie si l'instrument de la sonnerie sélectionnée est différent de l'instrument actuel.</span></p><p><span>La fonction programChange() permet de sélectionner un instrument MIDI.</span></p><p><span>Cette vérification évite de changer inutilement d'instrument à chaque répétition de la sonnerie.</span></p><h3><span>13.4. Le parcours des notes</span></h3><pre><code><span>for (idNote in type.notes) {
    if (!enCours) break
    ...
}</span></code></pre><p><span>La boucle for permet de parcourir toutes les notes de la sonnerie.</span></p><p><span>La variable idNote représente la note actuellement parcourue.</span></p><p><span>L'instruction suivante permet de vérifier si la lecture doit s'arrêter :</span></p><pre><code><span>if (!enCours) break</span></code></pre><p><span>Le symbole ! représente la négation.</span></p><p><span>Cette instruction est équivalente à :</span></p><pre><code><span>if (enCours == false) {
    break
}</span></code></pre><p><span>Le mot-clé break permet de quitter la boucle for.</span></p><h3><span>13.5. La gestion du silence</span></h3><pre><code><span>if (idNote == SILENCE) {
    Thread.sleep(type.dureeNoteMs.toLong())
}</span></code></pre><p><span>Lorsque la note correspond à la constante SILENCE, le programme effectue une pause sans jouer de son.</span></p><p><span>La fonction Thread.sleep() permet de mettre temporairement le thread en pause.</span></p><p><span>La fonction toLong() permet de convertir un entier de type Int en Long, car Thread.sleep() attend une durée de type Long.</span></p><h3><span>13.6. La lecture d'une note musicale</span></h3><pre><code><span>val midi = idNote + 12

canal.noteOn(midi, 100)

Thread.sleep(type.dureeNoteMs.toLong())

canal.noteOff(midi)</span></code></pre><p><span>Ces instructions constituent le cœur de la lecture musicale.</span></p><p><span>L'instruction idNote + 12 permet d'adapter l'identifiant de la note à la convention MIDI supposée par ce code.</span></p><p><span>La fonction noteOn() permet de commencer à jouer une note.</span></p><p><span>Le nombre 100 représente la vélocité MIDI, qui influence notamment l'intensité de la note. Cette valeur est comprise entre 0 et 127.</span></p><p><span>La fonction Thread.sleep() permet de laisser la note jouer pendant la durée définie dans la sonnerie.</span></p><p><span>Enfin, la fonction noteOff() permet d'arrêter la note.</span></p><p><span>Le fonctionnement est donc le suivant :</span></p><ol start="1"><li><p><span>Sélectionner la note.</span></p></li><li><p><span>Commencer à jouer la note.</span></p></li><li><p><span>Attendre pendant la durée souhaitée.</span></p></li><li><p><span>Arrêter la note.</span></p></li><li><p><span>Passer à la note suivante.</span></p></li></ol><h3><span>13.7. La pause entre les répétitions</span></h3><pre><code><span>if (enCours) Thread.sleep(400)</span></code></pre><p><span>Lorsque toutes les notes ont été jouées, le programme effectue une pause de 400 millisecondes avant de recommencer la sonnerie.</span></p><p><span>Cette pause permet de séparer les différentes répétitions musicales.</span></p><h3><span>13.8. L'arrêt de toutes les notes</span></h3><pre><code><span>canal.allNotesOff()</span></code></pre><p><span>Cette instruction permet de demander l'arrêt de toutes les notes encore actives sur le canal MIDI lorsque la boucle principale se termine.</span></p><h2><span>14. La gestion des erreurs et des ressources</span></h2><pre><code><span>try {
    val synthe = MidiSystem.getSynthesizer()

    try {
        synthe.open()

        // Lecture de la sonnerie

    } finally {
        synthe.close()
    }

} catch (e: Exception) {
    println("Erreur sonnerie : ${e.message}")
    enCours = false
}</span></code></pre><p><span>Les instructions try, catch et finally permettent de gérer les exceptions et de libérer correctement les ressources.</span></p><ul><li><p><span>try : contient les instructions susceptibles de provoquer une erreur.</span></p></li><li><p><span>catch : permet d'intercepter et de traiter une exception.</span></p></li><li><p><span>finally : contient les instructions qui doivent être exécutées même lorsqu'une exception survient.</span></p></li></ul><pre><code><span>synthe.close()</span></code></pre><p><span>Cette instruction permet de fermer le synthétiseur et de libérer les ressources utilisées.</span></p><pre><code><span>println("Erreur sonnerie : ${e.message}")</span></code></pre><p><span>Cette instruction permet d'afficher le message d'erreur dans la console.</span></p><p><span>La syntaxe ${e.message} est appelée interpolation de chaîne de caractères. Elle permet d'insérer directement une valeur dans une chaîne de caractères.</span></p><pre><code><span>enCours = false</span></code></pre><p><span>En cas d'erreur, cette instruction indique que la lecture n'est plus en cours.</span></p><h2><span>15. Exemple de fonctionnement dans notre application</span></h2><p><span>Lorsque l'utilisateur programme une alarme :</span></p><ol start="1"><li><p><span>Il sélectionne une sonnerie dans l'interface graphique.</span></p></li><li><p><span>Lorsque l'heure programmée est atteinte, l'application appelle Sonnerie.demarrer().</span></p></li><li><p><span>Le programme recherche la sonnerie sélectionnée dans l'énumération TypeSonnerie.</span></p></li><li><p><span>La variable enCours passe à true.</span></p></li><li><p><span>Un thread séparé est créé pour jouer la</span></p></li></ol><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h1><span>1. Fichier Sonnerie.kt</span></h1><h2><span>Objectif</span></h2><p><span>Ce fichier permet de générer, de jouer et d'arrêter les différentes sonneries de l'application grâce au système MIDI de Java.</span></p><h2><span>Les fonctions importantes</span></h2><h3><span>note()</span></h3><pre><code><span>fun note(nom: String, octave: Int): Int =
    NoteWithOctave(Note(nom), octave).noteId</span></code></pre><p><span>Transforme une note musicale et son octave en un identifiant numérique.</span></p><h3><span>accord()</span></h3><p><span>Cette fonction permet de construire un accord à partir d'une note principale.</span></p><pre><code><span>val ecarts = when (chord.type) {
    "" -&gt; listOf(0, 4, 7)
    "m" -&gt; listOf(0, 3, 7)
    ...
}

return ecarts.map { racine + it }</span></code></pre><ul><li><p><code><span>when</span></code><span> permet de choisir les intervalles selon le type d'accord.</span></p></li><li><p><code><span>map</span></code><span> transforme chaque intervalle en une note.</span></p></li><li><p><code><span>it</span></code><span> représente l'élément actuellement parcouru.</span></p></li></ul><h3><span>gamme()</span></h3><pre><code><span>return tonalite.mode.degrees.map {
    depart + it
} + (depart + 12)</span></code></pre><p><span>Construit une gamme musicale à partir d'une tonalité et ajoute la dernière note à l'octave supérieure.</span></p><h2><span>L'énumération TypeSonnerie</span></h2><p><span>Chaque sonnerie possède :</span></p><ul><li><p><span>Un nom.</span></p></li><li><p><span>Un numéro d'instrument MIDI.</span></p></li><li><p><span>Une liste de notes.</span></p></li><li><p><span>Une durée pour chaque note.</span></p></li></ul><p><span>L'utilisation d'une </span><code><span>enum class</span></code><span> permet de centraliser toutes les sonneries disponibles.</span></p><h2><span>L'objet Sonnerie</span></h2><pre><code><span>object Sonnerie</span></code></pre><p><span>Le mot-clé </span><code><span>object</span></code><span> permet de créer une instance unique, appelée singleton.</span></p><p><span>Toute l'application utilise ainsi le même gestionnaire de sonnerie.</span></p><pre><code><span>@Volatile
private var enCours = false</span></code></pre><p><code><span>@Volatile</span></code><span> permet aux différents threads de voir les changements de cette variable.</span></p><h3><span>demarrer()</span></h3><pre><code><span>val thread = Thread { jouer() }
thread.isDaemon = true
thread.start()</span></code></pre><p><span>Cette fonction lance la sonnerie dans un thread séparé pour éviter de bloquer l'interface graphique.</span></p><p><span>Un thread daemon n'empêche pas l'application de se terminer.</span></p><h3><span>arreter()</span></h3><pre><code><span>fun arreter() {
    enCours = false
}</span></code></pre><p><span>Demande l'arrêt de la boucle de lecture musicale.</span></p><h3><span>jouer()</span></h3><p><span>C'est la fonction principale de lecture sonore.</span></p><pre><code><span>while (enCours) {
    ...
    canal.noteOn(midi, 100)
    Thread.sleep(type.dureeNoteMs.toLong())
    canal.noteOff(midi)
}</span></code></pre><ul><li><p><code><span>noteOn()</span></code><span> démarre une note.</span></p></li><li><p><code><span>100</span></code><span> représente sa vélocité MIDI.</span></p></li><li><p><code><span>Thread.sleep()</span></code><span> attend pendant la durée de la note.</span></p></li><li><p><code><span>noteOff()</span></code><span> arrête la note.</span></p></li><li><p><code><span>while</span></code><span> permet de répéter la sonnerie.</span></p></li></ul><p><span>Le bloc </span><code><span>try/catch/finally</span></code><span> permet de gérer les erreurs et de fermer le synthétiseur après utilisation.</span></p><h2><span>Notions importantes</span></h2>
Notion | Rôle
-- | --
object | Créer une instance unique
enum class | Définir les sonneries
map() | Transformer une collection
Thread | Exécuter le son séparément
@Volatile | Assurer la visibilité entre threads
MIDI | Jouer des notes musicales
finally | Libérer les ressources

<h2><span>Résumé pour la soutenance</span></h2><p><span>Ce fichier gère les différentes sonneries de notre application. Nous utilisons une bibliothèque de théorie musicale pour construire les notes, les accords et les gammes, puis MIDI pour les jouer. La sonnerie est exécutée dans un thread séparé afin de ne pas bloquer l'interface graphique. Elle se répète jusqu'à ce que le programme demande son arrêt.</span></p><!--EndFragment-->
</body>
</html>