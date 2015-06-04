[TOC]

### 0-Introduction
Ce tutoriel a pour but de montrer comment créer un filtre personnalisé pour le <a href="http://gmic.sourceforge.net/gimp.shtml">greffon G'mic pour Gimp</a>. Il part du principe que le lecteur ne connaît pas du tout le langage en ligne de commande G'mic.

Vous pouvez trouver des informations sur la façon de faire un filtre au début du <a href="http://cimg.cvs.sourceforge.net/viewvc/cimg/CImg/examples/gmic_def.gmic">fichier de commandes personnalisées par défaut</a> et directement dans le greffon dans <code>A propos &gt; Création de filtres</code> et aussi ci-dessous.

Ici, vous serez d'abord invité à créer un filtre très simple afin de comprendre les bases puis il s'agira d'assembler différents filtres afin d'en créer un meilleur.
### 1-Mon premier filtre
#### 1.1-Le fichier des filtres personnalisés
Tous les filtres personnalisés que vous faites doivent être écrits dans un unique fichier texte appelé "<code>.gmic</code>" sous Linux et MacOS et seulement "<code>gmic</code>" sous Windows (il y a un point au début du nom sous Linux et MacOS, mais pas sous Windows). Pour ceux qui ont du mal à créer un fichier qui commence par un point sous McOS, utiliser le logiciel TextEdit.

Vous devez créer ce fichier dans votre répertoire "<code>home</code>" si vous êtes sous Linux ou MacOS et dans votre répertoire <code>Application Data</code> si vous êtes sous Windows.

#### 1.2-Le filtre apparaît
Pour apparaître dans le greffon, vous devez inclure une ligne qui commence par <code>#@gimp</code> donnant le nom de votre filtre, la commande associée à ce filtre et optionnellement, la commande pour créer l'aperçu. Quelque chose comme:

    #@gimp Mon premier filtre: mon_premier_filtre_commande, mon_premier_filtre_commande_preview
Vous pouvez essayer, mettez cette ligne dans votre fichier <code>.gmic</code>, rafraichissez les filtres G'mic et il devrait apparaître en haut de vos <code>Filtres disponibles</code>.
### 1.3-Le filtre dit quelque chose
Dans la partie droite de la fenêtre du greffon, vous pouvez mettre du texte et proposer différentes sortes de variables utilisables par le filtre. Pour cela, vous devez encore ajouter des lignes commençant par <code>#@gimp</code>. Vous pouvez par exemple recopier les lignes ci-dessous dans votre fichier <code>.gmic</code> et rafraîchir les filtres.

    #@gimp Mon premier filtre: mon_premier_filtre_commande, mon_premier_filtre_commande
    #@gimp : note = note("C'est mon premier filtre, je suis tellement excité!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Remplir l'espace vide = choice("en noir","comme les bords","en répétant l'image")
#### 1.4-Le filtre fait quelque chose
Jusqu'ici, votre filtre ne marche pas, si vous cliquer sur <code>Valider</code>, une erreur apparaîtra. C'est parce qu'aucune commande ne s'appelle "<code>mon_premier_filtre_commande</code>", elle doit être créée en utilisant le langage G'mic. Donc, notre premier filtre peut être fini avec 2 lignes supplémentaires pour devenir:

    #@gimp Mon premier filtre: mon_premier_filtre_commande, mon_premier_filtre_commande
    #@gimp : note = note("C'est mon premier filtre, je suis tellement excité!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Remplir l'espace vide = choice("en noir","comme les bords","en répétant l'image")
    mon_premier_filtre_commande :
      -rotate $1,$2
si vous mettez ceci dans votre fichier <code>.gmic</code> et rafraichissez les filtres une fois de plus, vous avez un filtre pleinement fonctionnel capable de tourner une image. Vous pouvez ajuster l'angle de rotation de 0 à 360° et la valeur proposée par défaut est 45. Vous avez 3 choix pour "remplir l'espace vide".
La commande utilisée par votre filtre est "<code>mon_premier_filtre_commande</code>" et c'est une commande très simple qui utilise l'instruction <code>-rotate</code> et les 2 variables $1 et $2 font référence à celles proposées au-dessus: "Angle" et "Remplir l'espace vide".
#### 1.5-Le filtre fait ce que vous voulez
Maintenant, vous avez les bases, vous avez juste besoin de vous inspirer des filtres déjà disponibles et <a href="http://cimg.cvs.sourceforge.net/viewvc/cimg/CImg/examples/gmic_def.gmic">de leur code source</a> et si vous ne le connaissez pas encore, apprenez <a href="https://sourceforge.net/p/gmic/wiki/Initiation%20%C3%A0%20la%20ligne%20de%20commande%20G%27mic">le langage de programmation G'mic</a>. Pour ceux encore réticents à son apprentissage, il est possible d'assembler des filtres déjà existant en connaissant juste quelques trucs en plus.
### 2-Assembler des filtres
Après avoir utilisé le greffon, vous trouvez peut-être que ce serait bien si certains de vos filtres favoris pouvaient être assemblés afin de minimiser le nombre de clics. C'est d'une certaine façon possible.
#### 2.1-Mimer un travail séquentiel
Si votre travail est purement séquentiel, c.à.d. si vous appliquez votre premier filtre sur une image, puis vous appliquez votre second filtre sur le résultat obtenu, etc. il est alors relativement facile de créer un filtre qui effectue les deux en un seul clic. Pour ça, vous devez récupérer les lignes de commandes exécutées par le greffon et les utiliser pour recréer un filtre comme expliqué au <a href="https://sourceforge.net/p/gmic/wiki/Comment%20cr%C3%A9er%20un%20filtre%20dans%20le%20greffon%20G%E2%80%99mic%20%3F/#1-mon-premier-filtre">premier chapitre</a>.
Par exemple, imaginons que vous vouliez assembler <code>B&amp;W pencil</code> suivi de <code>Soft glow</code> (tous deux dans le répertoire <code>Artistic folder</code>). Pour récupérer la ligne de commande, la façon la plus facile est <a href="https://sourceforge.net/p/gmic/wiki/The%20command%20line%20behind%20the%20Gimp%20plug-in">d'exécuter Gimp depuis un terminal et de régler les messages de sortie du greffon sur verbeux</a>. Pour les 2 filtres en questions, vous obtiendriez dans votre console (ou votre fichier log) des lignes intéressantes comme:

    [gmic_gimp]./apply/ -v -99 -gimp_pencilbw 0.3,60,0,0,0
    [gmic_gimp]./apply/ -v -99 -gimp_glow 1,0,0
Votre nouveau filtre peut alors être écrit:

    #@gimp BWpencil et Glow: bwpencil_glow, bwpencil_glow
    bwpencil_glow :
      -gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow 1,0,0
Et cela marche de la même façon avec 3, 4 et plus de filtres.
#### 2.2-Proposer des réglages
Mais vous aurez remarqué (si vous l'avez essayé), il n'y a pas de réglages proposés dans l'assemblage de filtres. Pour en ajouter, vous devez faire comme expliqué <a href="https://sourceforge.net/p/gmic/wiki/Comment%20cr%C3%A9er%20un%20filtre%20dans%20le%20greffon%20G%E2%80%99mic%20%3F/#13-le-filtre-dit-quelque-chose"> ci-dessus</a>. Ainsi, si vous voulez pouvoir régler la taille et l'amplitude pour <code>B&amp;W pencil</code> et l'amplitude pour <code>Soft glow</code>, vous adapterez de cette façon:

    #@gimp BWpencil and Glow: bwpencil_glow, bwpencil_glow
    #@gimp : taillle = float(0.3,0,5)
    #@gimp : Amplitude pour B&amp;W pencil= float(60,0,200)
    #@gimp : Amplitude pour Soft glow = float(1,0,20)
    bwpencil_glow :
      -gimp_pencilbw $1,$2,0,0,0
      -gimp_glow $3,0,0
#### 2.3-Assemblage complexe
Les choses deviennent plus compliquées quand vous gérer plusieurs images pendant la séquence de filtres que vous voulez assembler. Cela arrive, par exemple, si vous conservez l'original en réglant le <code>Mode de sortie</code> sur <code>Nouveau(x) calque(s)</code> (ou <code>Nouveau(x) quoique ce soit</code>) ou si un de vos filtres initiaux créent plusieurs images (comme <code>Layers &gt; Tiles to layers</code> ou <code>Layers &gt; Split tones</code>). Vous pouvez maitrisez cela en apprenant 2 autres petits trucs faciles du langage G'mic.
##### 2.3.1-Conserver l'original
Jusqu'à maintenant, pour appeler une commande G'mic, vous mettiez un tiret (-) suivi du nom de la commande, par exemple:

      -gimp_pencilbw 0.3,60,0,0,0
Et bien, si vous mettez 2 tirets à la place, G'mic procède de la même façon avec les images, mais il conservera aussi l'original. Si vous essayez le filtre ci-dessous, même si vous réglez le <code>Mode de sortie</code> sur <code>Sur place</code>, vous obtenez votre résultats dans un nouveau calque:

    #@gimp Keep BWpencil : keep_bwpencil, keep_bwpencil
    keep_bwpencil :
      --gimp_pencilbw 0.3,60,0,0,0
<h5>2.3.2-Gérer plusieurs images</h5>
Pour gérer plusieurs images, G'mic leur donne des numéros commençant par 0. Donc, dans l'exemple précédent, votre image originale serait la numéro 0 et celle créée par le <code>B&amp;W pencil</code> serait la numéro 1.
Si vous ne spécifiez rien, par défaut, la commande suivante est appliquée à toutes les images. Par exemple, dans le filtre qui suit, <code>Soft glow</code> est appliqué sur l'originale et sur celle provenant de <code>B&amp;W pencil</code>.

    #@gimp Keep BWpencil plus glow : keep_bwpencil_glow, keep_bwpencil_glow
    keep_bwpencil_glow :
      --gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow 1,0,0
Mais, si vous accolez le numéro de l'image entre crochets à votre nom de commande, alors le filtre ne sera appliqué qu'à l'image spécifiée. Ainsi, si vous modifiez le filtre précédent comme ci-dessous, le <code>Soft glow</code> n'est exécuté que sur l'image résultant de <code>B&amp;W pencil</code>, laissant l'originale intacte:

    #@gimp Keep BWpencil plus glow : keep_bwpencil_glow, keep_bwpencil_glow
    keep_bwpencil_glow :
      --gimp_pencilbw 0.3,60,0,0,0
      -gimp_glow[1] 1,0,0
Vous pouvez spécifiquement demander à un filtre de s'exécuter sur plusieurs images en ajoutant d'autres nombres séparés par une virgule. Pour filtrer la première, la troisième et la cinquième, vous accoleriez [0,2,4] au nom de votre commande. Il y en <a href="https://sourceforge.net/p/gmic/wiki/Initiation%20%C3%A0%20la%20ligne%20de%20commande%20G%27mic/#52-restreindre-linstruction-a-seulement-quelques-images">plus</a> à savoir à ce <a href="https://sourceforge.net/p/gmic/wiki/About%20the%20image%20stack">sujet</a>.
<h5>2.3.2-Finissions ce machin</h5>
Au point où on en est, ce filtre me semble non-fini. J'ai l'impression qu'il pourrait être utile à quelqu'un si les 2 calques obtenus étaient recomposés ensemble avec une sorte de <code>Layers Multiply</code> et si quelques possibilités de réglage étaient offertes à l'utilisateur. Et puisque 2 filtres ont été construits pendant ce tutoriel, mettons-les tous les deux dans le fichier <code>.gmic</code> afin qu'ils puissent tous deux être utilisés dans le greffon. En totalité, cela ressemblera à quelque chose comme:

    #@gimp Mon premier filtre: mon_premier_filtre_commande, mon_premier_filtre_commande
    #@gimp : note = note("C'est mon premier filtre, je suis tellement excité!")
    #@gimp : sep = separator()
    #@gimp : Angle = float(45,0,360)
    #@gimp : Remplir l'espace vide = choice("en noir","comme les bords","en répétant l'image")
    mon_premier_filtre_commande :
      -rotate $1,$2

    #@gimp Filtre du tutoriel  : filtre_tuto, filtre_tuto
    #@gimp : Size = float(0.3,0,5)
    #@gimp : Amplitude pour B&amp;W pencil= float(60,0,200)
    #@gimp : Amplitude pour Soft glow = float(1,0,20)
    filtre_tuto :
      --gimp_pencilbw $1,$2,0,0,0
      -gimp_glow[1] $3,0,0
      -compose_multiply
#### 2.4-Pour aller plus loin
Puisque qu'il s'agit de programmation, il est probable que vous rencontriez quelques bugs. Pour debugger, penser à régler les <code>Messages de sortie</code> sur <code>Mode verbeux</code> ou <code>Très verbeux</code>. Et ne restez pas bloqués seuls <a title="one active forum" href="http://www.flickr.com/groups/gmic/">venez trouver inspiration et aide et partager ce que vous avez fait</a>.
Une fois que vous aurez un peu jouer, vous voudrez peut-être apprendre <a title="Making better filtres" href="https://sourceforge.net/p/gmic/wiki/Making%20better%20custom%20filters">quelques trucs en plus</a>.
