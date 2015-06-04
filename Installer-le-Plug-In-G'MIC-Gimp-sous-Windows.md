G'MIC Gimp est un plug-in écrit en langage C++ qui utilise une dll spécifique.
Il utilise aussi plusieurs bibliothèques (Libcurl, JPEG, PNG, TIFF, etc.) présentes dans différents fichiers .dll

GMIC et Gimp sont deux programmes qui utilisent des dll ayant les mêmes noms. Il faut veiller à ne pas mélanger ou écraser ces dll lors de l'installation du plug-in. Heureusement Gimp est prévu pour cela, malheureusement peu d'utilisateurs utilisent cette possibilité.

Voici ce qu'il faut faire pour installer une nouvelle version de G'MIC Gimp :
- Retirer l'ancien fichier exécutable "gmic_gimp.exe" si vous utiliser une ancienne version du plug-in.
- Si vous utilisez une version 64 bits de Gimp, télécharger la version "gmic_gimp_win64.zip" sur le site SourceForge. Cette version est plus rapide.
- Si vous utilisez une version 32 bits de Gimp, télécharger la version "gmic_gimp_win32.zip" sur le site SourceForge. Cette version est plus lente.
- Décompresser l'archive téléchargée. Repérer le répertoire où est situé l'exécutable"gmic_gimp.exe". Dans mon cas c'est : C:\Users\samj\Downloads\gmic-gimp-1.6.2.0_prerelease-win64 où "samj" est le nom de l'utilisateur Windows et "gmic-gimp-1.6.2.0_prerelease-win64" la version de G'MIC Gimp lors de la rédaction de cet article.
- Démarrer Gimp.
- Aller dans Édition > Préférences. La fenêtre "Préférences" s'ouvre.
- Dans la fenêtre "Préférences", cliquer sur la petite croix devant l'indication "Dossiers" pour voir l'arborescence. Cliquer sur "greffons". Cliquer sur l'icône qui ressemble à une feuilles avec un coin plié, le curseur clignote. Cliquer sur l'icône qui représente un dossier et avec l'explorateur de fichiers sélectionner le répertoire où se trouve le plug-in :  C:\Users\samj\Downloads\gmic-gimp-1.6.2.0_prerelease-win64
- Cliquer sur le bouton "Valider" de l'explorateur de fichiers.
- Cliquer sur le bouton "Valider" de la fenêtre "Préférences".
- Fermer Gimp.
- Redémarrer Gimp pour la prise en compte de ces nouveaux paramètres.
- Ouvrir une image RVb ou en niveaux de gris (pas d'image en couleurs indexées) et activer G'MIC par : Filtres > G'MIC.

Remarques :
- Avec la version 1.6.2.0 les filtres sont mis à jour automatiquement via la connexion Internet.
- Cette procédure d'installation s'applique aux autres plug-ins lorsqu'il y a possibilité de conflit entre dll.

samj le 20 mars 2015
