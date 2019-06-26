en cours...
Ceci est une traduction du Wiki original. Je n'ai pas contribué à la conception de PKMN-NTR.
Cherchez les titres en gras des sections auxquels vous êtes intéressés.

Sommaire : 
[PKMN-NTR](https://github.com/drgoku282/PKMN-NTR/wiki/Guide-PKMN-NTR-en-fran%C3%A7ais/_edit#pkmn-ntr)

[7G](https://github.com/drgoku282/PKMN-NTR/wiki/Guide-PKMN-NTR-en-fran%C3%A7ais/_edit#7g)

Filtres

Prise en charge des événements

Bots

Constructeur de scripts

Élevage dans la 6G

Élevage dans la 7G

Échanges miracles dans la 6G

Échanges miracles dans la 7G

Soft-reset dans la 6G

Soft-reset dans la 7G

Compilation
FAQ

***

# **PKMN-NTR**

Bienvenue sur le wiki du PKMN-NTR ! Il s'agit d'une application d'édition de sauvegarde et de bot pour les jeux Pokémon (X, Y, Rubis Oméga, Saphir Alpha, Soleil, Lune, Ultra Soleil et Ultra lune).
Veuillez lire attentivement le wiki avant d'utiliser l'application ! Supprimez également tous les plugins de triche NTR avant d'utiliser cette application, en particulier lorsque vous allez utiliser les Bots.
Pour utiliser ce programme, vous devez être capable de démarrer le NTR-CFW sur votre 3DS, ce wiki ne couvrira pas cette partie, il y a beaucoup de guides sur internet qui peuvent vous aider.

## **Utilisation générale**

Ce guide suppose que vous pouvez utiliser un CFW tout comme Luma3DS et que vous pouvez aussi utiliser NTR-CFW.
1. Lire le wiki
2. Recherchez l'adresse IP de votre 3DS en utilisant FBI ou Homebrew :
    * FBI : Installation à distance (Remote Install) > Recevoir les URL sur le réseau (Receive URLs over the network).
    * Homebrew : Appuyez sur Y dans l'écran Homebrew.
3. Si vous voulez utiliser des bots, installez et lancez InputRedirection (Mode-3 pour les anciens 3DS sur les jeux de la 7G).
4. Lancez NTR-CFW (Utilisez le mode 3 pour les anciens 3DS sur les jeux de la 7G, cela peut prendre quelques essais si vous lancez avec InputRedirection).
5. Pendant le jeu, activez le débogueur NTR en maintenant X et Y ensemble. (Ceci peut être fait automatiquement pour vous, si vous avez une version plus récente de BootNTR Selector)
6. Ouvrez votre jeu, la version commerciale (physique) et la version numérique sont prises en charge.
7. Allez au PSS / Place festival (voir la page [7G](https://github.com/drgoku282/PKMN-NTR/wiki/Generation-7)  pour plus d'options).
8. Connectez-vous à Internet. Alternativement, vous pouvez vous connecter pendant l'animation de l'écran titre / l'écran titre / écran de chargement du jeu ou dans le menu d'accueil lorsque le jeu est ouvert.
9. Dans votre ordinateur, lancez PKMN-NTR.exe.
10. Entrez l'adresse IP de votre Nintendo 3DS.
11. Cliquez sur le bouton "Connecter".
12. Profitez de l'application !


## **7G**
A partir de la version 2.0, PKMN-NTR supporte Pokémon Soleil et Pokémon Lune avec toutes les fonctions disponibles dans les jeux de Génération 6 (Pokémon Ultra Soleil et Pokémon Ultra Lune sont supportés à partir de la version 3.6.). Veuillez lire les instructions avant d'utiliser cette application avec vos jeux.
* Mode-3 NTR/Input Redirection est nécessaire pour utiliser PKMN-NTR dans un ancien 3DS. Activez le débogueur après le démarrage du jeu.
* Compatibilité des mises à jour Soleil/Lune :
    * 1.0 : Aucun support dans une version stable, les versions de prévisualisation de 2.0-alpha1 à 2.0-RC5 peuvent fonctionner. Vous devez les compiler vous-même.
    * 1.1 : Utiliser PKMN-NTR 2.0 jusqu'à 3.3.
    * 1.2 : Utiliser PKMN-NTR 3.4 ou supérieur.
* Compatibilité des mises à jour Ultra Soleil / Ultra Lune :
    * 1.0 : Aucun support dans une version stable, les versions de prévisualisation de 3.6-alpha1 à 3.6-alpha2 peuvent fonctionner. Vous devez les compiler vous-même.
    * 1.0 : Aucun support dans une version stable, les versions de prévisualisation de 3.6-alpha3 à 3.6-beta2 peuvent fonctionner. Vous devez les compiler vous-même.
    * 1.2 : Utiliser PKMN-NTR 3.6 ou supérieur.
* Contrairement aux jeux de la Génération 6, Pokémon Soleil et Lune ne peuvent pas être connectés à Internet pendant le gameplay normal, donc après avoir démarré l'application ou effectué une réinitialisation quelconque, vous devez connecter PKMN-NTR à l'un des points suivants :
    * Écran de titre.
    * Continuer / Cadeau mystère / Écran de compétition en direct.
    * Menu d'accueil pendant que le jeu est ouvert, puis attendez jusqu'à ce que l'écran du haut montre que vous êtes connecté à Internet.
    * Festival Plaza tout en étant connecté à Internet.
* Une fois connecté, PKMN-NTR appliquera un patch mémoire qui empêche le jeu de se déconnecter de votre Wi-Fi. Si le patch échoue, un message d'erreur s'affiche. Après cela, vous pouvez librement connecter et déconnecter le jeu jusqu'à un redémarrage, une mise hors tension ou jusqu'à ce que le jeu soit fermé/redémarré.

Filtres
Le Soft-Reset et les bots d'élevage ont une fonction qui vous permet d'arrêter les bots lorsque le Pokémon ou l'œuf rencontré a certaines caractéristiques ou stats. Ces ensembles de données sont appelés ensembles de filtres et sont stockés dans des fichiers.pftr.

Utilisation
Avant de commencer à utiliser le Soft-Reset bot ou le mode Filtre du bot d'élevage, vous devez créer les conditions qui permettront d'arrêter le robot. Chaque ensemble de filtres est composé d'un ou plusieurs filtres qui sont vérifiés en utilisant la logique OU, les résultats d'un filtre n'affecteront pas les autres filtres, le robot s'arrêtera lorsque le pokémon correspond à l'un des filtres de l'ensemble.
La première étape est la création de l'ensemble, dans l'onglet Outils contient un bouton Filtre, cliquez dessus pour ouvrir la fenêtre Filter Constructor, puis vous pouvez choisir Shininess, Nature, Ability, Type of Hidden Power et Gender. Pour les IV's, vous pouvez sélectionner une valeur et la logique qui sera appliquée à cette valeur, aussi, vous pouvez faire la même chose avec le nombre de IV's réglé à 31. Si vous ne vous souciez pas d'une caractéristique particulière, vous pouvez la laisser en blanc ou sélectionner une caractéristique supérieure ou égale à zéro dans le cas d'une IV. Après avoir entré toutes les informations souhaitées, cliquez sur le bouton "Ajouter un filtre" pour les transférer dans une liste.
Une fois que vous avez entré tous les filtres désirés, vous devez enregistrer l'ensemble dans un fichier externe en cliquant sur le bouton "Enregistrer l'ensemble des filtres", vous serez invité à choisir un emplacement et un nom. Pour récupérer un ensemble enregistré, cliquez sur "Charger l'ensemble de filtres".
Si vous voulez supprimer un filtre de la liste, cliquez sur la première cellule (à gauche de la colonne Brillant ("Shiny")) de la rangée que vous voulez supprimer et appuyez sur le bouton "Supprimer filtre". Si vous cliquez sur le bouton "Lire le filtre" ("Read filter") à la place, les valeurs de la ligne sélectionnée seront affichées dans la fenêtre.

Notes
* Laissez toujours le champ "genre" vide lorsque le Pokémon est sans genre.
* Soyez prudent lorsque vous utilisez la fonction Pouvoir caché et la fonction IV en même temps, par exemple, ne demandez pas toutes les statistiques ayant une IV de 31 et une puissance cachée autre que Dark. Un autre exemple : Demandez le Hidden Power Fighting lorsque le Pokémon a trois IV réglées sur 31. Comme ces conditions sont impossibles à remplir, le robot continuera sans fin jusqu'à ce que vous l'arrêtiez.
* La logique paire et impaire ignore la valeur entrée dans les filtres IV.
* Assurez-vous également que le genre / capacité / etc. soit possible à obtenir.
* Lors de l'utilisation de filtres avec le Soft-Reset bot, faites attention à vos demandes, la plupart des événements pokémon ont leur brillance définie dans la Carte Miracle, ceci s'applique aussi parfois pour tous les autres champs, vérifiez les informations sur les événements avant de commencer.
* Les filtres sont sauvegardés sur un fichier avec l'extension ".pftr ", qui est seulement un fichier CSV avec une extension modifiée.
* Le programme enregistrera et chargera tous les ensembles de filtres par défaut dans un dossier appelé Bot situé au même endroit que le PKMN-NTR lui-même.

Exemple
Supposons que vous élevez des œufs de Tarsals et que vous voulez arrêter quand l'un de ces événements se produit :
* Vous obtenez un Tarsal mâle de nature jovial possédant 31 IV en Attaque et Vitesse.
* Vous obtenez n'importe quel Tarsal de nature assuré possédant le talent Synchro.
*Vous obtenez un oeuf qui vous donnera un Tarsal chromatique/shiny/shiney.
Suivez ces étapes :
1. Dans le champ "Constructeur de filtres" ("Filter Constructor"), entrez "Jovial" ("Jolly") dans le champ "Nature", "Mâle" ("Male") dans le champ "Sexe" ("Gender"), définissez les champs ATK et SPE à 31. Laissez tous les autres champs vides ou supérieurs ou égaux à zéro, respectivement.
2. Cliquez sur le bouton "Ajouter" ("Add"), puis sur le bouton "Réinitialiser le constructeur" ("Reset Constructor").
3. Saisissez "Assuré" ("Bold") dans le champ "Nature", "Synchro" ("Synchronize") dans le champ "Talent" ("Ability"). Laissez tous les autres champs vides et définissez les champs "IV" à zéro ou plus.
4. Cliquez sur le bouton "Ajouter" ("Add"), puis sur le bouton "Réinitialiser le constructeur" ("Reset Constructor").
5. Laissez tous les champs vides et définissez tous les champs "IV"  à plus grand ou égal à zéro. Cochez la case "Shiny".
6. Cliquez sur le bouton "Ajouter" ("Add").
7. Cliquez sur le bouton "Enregistrer le jeu de filtres" ("Save filter set"), donnez un nom au filtre et enregistrez-le.
8. Dans l'onglet "Élevage" ("Breeding"), cliquez sur le bouton "Charger l'ensemble de filtres" ("Load filter set") et sélectionnez le fichier que vous avez créé sur le point précédent.
9. Remplissez toutes les autres options pour le bot d'élevage et commencez.
10. Attendez que le bot trouve votre Pokémon.

PKMN-NTR a des scripts pour effectuer certaines actions dans le jeu sans l'intervention de l'utilisateur. Allez voir les autres pages du wiki pour obtenir des informations sur chaque bot en particulier.

Notes
*Les robots peuvent ne plus fonctionner à tout moment. Faites une sauvegarde de votre jeu avant de les utiliser.
* Ne touchez pas à votre 3DS ou à l'application lorsqu'un bot est en cours d'exécution. Un message "Terminé" ("Finished") apparaîtra à la fin.
* Lisez chaque page wiki de bot avant de les utiliser.
* Pour arrêter un bot immédiatement, vous pouvez fermer l'application depuis la fenêtre principale (une demande de confirmation sera faite), ou appuyer sur le bouton "Home" de votre 3DS, le premier fonctionne mieux.
* Appuyer sur le bouton "Déconnecter" ("Disconnect") ou perdre la connexion avec la 3DS bloquera les instructions sortantes vers la 3DS, mais n'arrêtera pas le bot, cela peut faire planter l'application sans conséquences, pour reprendre, il suffit de relancer l'application.
* Après plusieurs rapports, il semble que les Bots  fonctionnent mal si la batterie de votre 3DS est faible.
* Il est également recommandé de placer votre 3DS et votre PC à proximité de votre routeur pour réduire le délai de communication.
* Après un arrêt du bot, si les boutons de votre 3DS et/ou votre écran tactile ne fonctionnent pas, envoyez n'importe quelle commande à l'aide de l'outil "Télécommande" ("Remote Control") pour les corriger.

Instructions pour tous les bots et télécommandes
1. Téléchargez le CIA d'InputRedirection ici (https://github.com/Stary2001/InputRedirection/releases/tag/v1.3). Le PC client n'est pas nécessaire.
2. Installez le CIA.
3. Lancez NTR-CFW (Utilisez Mode3 si vous utilisez un jeu de la 7G sur une ancienne 3DS).
4. Exécutez le CIA installée pour patcher le module HID.
5. Commencez votre partie.
6. Activer le débogueur ("Debugger").
7. Connectez-vous à Internet et connectez-vous avec PKMN-NTR.
8. Testez l'InputRedirection à l'aide de l'outil "Télécommande" ("Remote Control").

Constructeur de scripts

Introduite dans la version 3.4, cette fonctionnalité est utilisée pour créer vos propres "mini-bots". Actuellement, vous pouvez faire un script composé de boutons, d'écrans tactiles et de joystick, de délais et de blocs de bouclage pour effectuer une série d'actions dans le jeu.

Utilisation
1. Démarrez PKMN-NTR avec InputRedirection comme d'habitude.
2. Ouvrez le "Constructeur de scripts" ("Script Builder").
3. Construire ou charger un script.
4. Cliquez sur le bouton "Démarrer script" ("Start script") pour l'exécuter.

Construction d'un script
Lorsque vous ouvrez cet outil, il affichera une interface similaire à celle de la "Télécommande" ("Remote Controls"), en cliquant dessus, vous insérerez l'action dans la liste. Les commandes disponibles sont :
* Boutons : Chaque bouton représente son équivalent sur la 3DS. Les boutons Home, ZL et ZR ne sont pas pris en charge. Cliquez sur le bouton désiré pour ajouter la commande.
* Écran tactile : L'emplacement de la touche est représenté par une série de coordonnées X,Y. Le point de référence se trouve en haut à gauche de l'écran. Cliquez sur le bouton tactile pour ajouter la commande.
* Joystick : Il est manipulé en pourcentage de son mouvement complet, il va de -100% (vers le bas ou vers la gauche) à 100% (vers le haut ou vers la droite). Le C-stick n'est pas supporté. Cliquez sur le bouton "Contrôle du joystick" ("Control Stick") pour ajouter la commande.
* Si vous maintenez certaines touches en cliquant sur la commande, vous pouvez modifier leur comportement :
    * Aucune touche n'est enfoncée :
        * Boutons : Appuyez sur le bouton et relâchez-le.
        * Écran tactile : Touchez l'écran et relâchez.
        * Contrôle : Déplacer et relâcher.
    * Touche Shift :
        * Boutons : Appuie sur le bouton pendant un certain temps et le relâche.
        * Écran tactile : Touche l'écran, le maintien enfoncé pendant un certain temps et le relâche.
        * Joystick : Déplace le joystick, le maintien enfoncé pendant un certain temps et le relâche.
        * Le temps est réglé en utilisant le champ "Option" ("Option"), les unités sont en millisecondes.
    * Touche Ctrl :
        * Boutons : Appuie sur le bouton et le maintien enfoncé.
        * Écran tactile : Touche l'écran, puis le maintien enfoncé.
        * Joystick : Déplacez et maintenez le bâton.
        * Pour relâcher le bouton/écran tactile/joystick, envoyez n'importe quel autre commande, ou envoyez la commande de relâchement de chaque type.
* Délai : Ne fait rien pendant un certain temps défini en utilisant le champ "Option" ("Option"), les unités sont en millisecondes.
* Boucle : Cette commande ajoutera deux instructions à la liste et tout ce qui se trouve entre les deux sera répété un certain nombre de fois. De plus, afin d'avoir des boucles imbriquées, tous les blocs de boucles ont un numéro d'identification qui est utilisé pour les garder en mémoire. Le nombre de fois que les actions seront répétées est défini par le champ "Boucles" ('Loops"), et le numéro d'identification est défini par le champ 'Option" ("Option"). Le programme est assez intelligent pour vérifier si vous avez une autre boucle avec le même ID.
Vous pouvez également organiser les instructions en utilisant les commandes suivantes :
* Toute nouvelle instruction sera ajoutée à la fin de la liste, sauf si vous avez sélectionné une action dans la liste (surligné en bleu), dans ce cas la nouvelle commande sera insérée sous celle qui est sélectionnée.
* Pour déplacer une action, sélectionnez-la et utilisez les boutons "Déplacer vers le haut" ("Move Up") et "Déplacer vers le bas" ("move Down").
* Pour supprimer une action de la liste, sélectionnez-la et appuyez sur le bouton "Supprimer" ("Remove").
* Pour supprimer toutes les actions de la liste, cliquez sur le bouton "Effacer tout" ("Clear all").
* Pour enregistrer le script sélectionné, appuyez sur le bouton "Enregistrer le script" ("Save Script") , l'emplacement par défaut est dans un dossier appelé "Scripts" situé dans le même dossier que l'application.
* Pour charger un script précédemment créé, utilisez le bouton "Charger script" ("Load Script").

Notes
* Le timing n'est pas très précis, donc ne l'utilisez pas pour des utilisations sensibles au temps (la pêche, par exemple).
* Les commandes peuvent être manquées si elles sont envoyées en succession rapide.
* Si vous supprimez les instructions de début ou de fin d'un bloc de boucle, cela peut provoquer un comportement inattendu. Créez-les toujours ou supprimez-les toujours par paires.
* Si le programme ne trouve pas l'instruction de début ou de fin d'un bloc de boucle, il termine le script.
* Si vous n'êtes pas sûr si un bloc de boucle est complet ou si vous ne trouvez pas une de ses instructions, essayez de créer une nouvelle boucle en utilisant le même ID, le programme les cherchera pour vous.
* Les scripts sont sauvegardés au format .pkscript, qui n'est qu'une série de valeurs séparées par des virgules.

Bot d'élevage (6G)
Ce script va commencer à produire des œufs à partir de la garderie et à les déposer dans le PC, en s'arrêtant selon certaines règles en fonction du mode sélectionné.

Utilisation
1. Démarrez PKMN-NTR avec InputRedirection comme d'habitude.
2. Déposez les Pokémon parents à la pension.
3. Assurez-vous d'avoir un seul Pokémon dans votre équipe.
4. Mettez-vous devant l'homme de la garderie. Voir les photos ci-dessous comme référence.
5. Dans l'onglet "Outils" ("Tools"), cliquez sur le bouton "Bot d'élevage" ("Breeding Bot").
6. Sélectionnez un mode et saisissez les informations nécessaires.
7. Si vous élevez dans ROSA (Rubis Oméga ou Saphir Alpha), et que vous avez changé la position des cases "Ranger Boîtes" ("Organize Boxes") avec Annette, changez-la dans le programme (Assurez-vous que "Top" est coché). Sélectionnez également la pension appropriée qui sera utilisée.
8. Appuyez sur le bouton "Exécuter" ("Run").
9. Attendez jusqu'à que le bot ait terminé.

![XY Daycare](http://i.imgur.com/eXhb3ez.png) ![ORAS Daycare 1](http://i.imgur.com/JcbKlsu.png) ![ORAS Daycare 2](http://i.imgur.com/4txXHyO.png)

