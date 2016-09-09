# Informations générales

### Nom du logiciel: 
_**PyBotWar V4.**_

### Installation
Pour lancer l'application
```
$ ./gradlew run
```

### Membres du groupe :

* **[Abdelkader BENAMEUR.](mailto:benameur.kader@gmail.com)**

* **[Mohamed Rida LAMRIS.](mailto:ridalamris@gmail.com)**

* **[Mouad SALHI.](mailto:mouadsalhi5@gmail.com)**


### Les encadrants: 
* **[Mr. Pablo Arrighi.](http://pageperso.lif.univ-mrs.fr/~pablo.arrighi/)**
  
* **[Mr. Kevin Perrot.](http://pageperso.lif.univ-mrs.fr/~kevin.perrot/)**
  
### Le langage de programmation utilisé: 
* **JAVA.**

### Les logiciels utilisés: 
* **Eclipse.**


***

# Informations techniques

## Résumé du sujet:

  PyBotWar est un jeu éducatif visant à enseigner la programmation en **Python** de façon ludique et il cible surtout des collégiens et des lycéens. Il s’agit de programmer le comportement de tanks, qui combattent ensuite dans une arène.  

## Travail demandé:

L’objectif de ce projet est de récupérer chacune de ces caractéristiques et d’obtenir une version totalement achevée du logiciel:

* Parfaitement utilisable par les collégiens et les lycéens.
* Entièrement testée: 
* En effectuant tous les tests structurels et fonctionnels.
 * Test unitaires - Test d'intégration - Test système - Test d'acceptation.  
* Bien structurée.
* Bien documentée.
* Évolutive: qui est susceptible de transformations progressives.
* Basée sur les sources et les projets qui existent déjà. 
* Dotée d'une jolie interface graphique de jeu bien améliorée.
* Prête au déploiement.

## Les sources utilisées:

Nous avons baser notre travail sur la version faites par :

* **[Motez MOUELHI.](mailto:mouelhi.motez13@gmail.com)**

* **[Zayd HACHCHAM.](mailto:zayd.hach@gmail.com)**

* **[Zakaria CHOUAFIA.](mailto:zakaria.chouafia@gmail.com)**

qui à leurs tours ont basés leurs travaux sur  les trois versions suivantes :

1. L’une où le déplacement des tanks est très fluide[https://github.com/pja35/JavaBotV2].
1. L’autre offrant du syntax-highlighting pour l’édition du code python, et un drag’n drop achevé [https://github.com/kevinperrot/Demacian-tanks].
1. Une troisième où les fenêtres sont redimensionnables et ergonomiques [https://github.com/pja35/TorTank].

***

# L'architecture de l'application :  
## Graphics :

![](https://github.com/BKader44/PyBotWarV4/blob/master/Diag.%20Classe%20Projet/Graphics.png)

## Physics :

![](https://github.com/BKader44/PyBotWarV4/blob/master/Diag.%20Classe%20Projet/Physics.png)

## Intelligence :

![](https://github.com/BKader44/PyBotWarV4/blob/master/Diag.%20Classe%20Projet/Intelligences.png)

# Les packages:

## Graphics:
Le rôle de la partie graphique dans le projet Javabot est d'assurer l'affichage des différents éléments du jeu original Pybotwar. Notre version du jeu Pybotwar se doit d'être plus jolie graphiquement et mieux pensée afin que l'utilisateur puisse s'y retrouver facilement. L'interface est une donnée importante surtout lorsque le produit est destiné au un public non-averti. 
* **MainWindow:** elle se charge d'afficher le jeu. Cette fenêtre représente l'interface que verra l'utilisateur en lançant l'application.  
* **PanneauDessin:** elle dessine les différents éléments qui devront être visible à l’intérieur de la fenêtre principale.  
* **GraphiqueInterface:** 
* **GraphiqueCreateTank:** elle permet d'ajouter et de modifier un tank en lui attribuant une couleur et un nom.  
* **Sprite:** c'est une simple classe qui permet de lire toutes les images qui s'affichent sur l'interface.  
* **SpriteSet:** elle d'initialiser une liste de tanks et de charger le images de ces derniers.  

## Intelligences:
Le but du module d'intelligences artificielles est de charger des scripts utilisateurs et d'en déduire les actions que les tanks effectuerons pour les communiquer au module qui gère la physique du jeu.  

Le cahier des charges spécifiant que les scripts doivent pouvoir être écrit dans le langage python, et comme l'équipe de développement est peu familiarisée avec ce langage, nous avons choisi d'effectuer la majorité de la programmation en langage Java, puis d'interfacer les scripts pythons utilisateurs avec ce langage.  
* **Intelligence:** elle charge les scripts pythons utilisateurs, puis les exécutent sur un thread dédié avec l'interpréteur de python pour java Jypthon.  
* **TankRemote:** elle génère des « télécommandes » permettant aux scripts pythons de piloter leurs tanks respectifs.  
* **Intelligences:** elle génère les Intelligences (classe **Intelligence**), les met dans une liste et les supervises.  
* **Action:** énumération des actions pouvant être choisis par les scripts IA.  
* **Script:** c'est une classe qui contient les instructions et attribue le chemin du fichier script sélectionné. Elle permet aussi de générer des fichiers .py temporaires.  

## Physics:
Le module physique est au cœur du projet car il définit les règles du jeu. En effet, il génère le terrain et tous les objets qui s'y trouvent et coordonne leurs actions. Ce module interagit fortement avec le module d'intelligence artificielle pour les actions des tanks et avec le module graphique auquel il transmet tous les informations nécessaire à l'affichage.  
* **Physique:** elle est chargée des interactions avec les autres modules. Elle contient des méthodes pour interagir avec les classes hors du package et l’énumération des type qui compose le terrain.  
* **Terrain:** contient la matrice d'objet et gère leurs créations et déplacements.  
* **ObjetTT:** elle est implémentée par tous les objets contenu dans la matrices.  
* **Vide:** elle implémente **ObjetTT** et représente une case vide sur le terrain.  
* **Mur:** idem que **Vide** mais pour un mur sur le terrain.  
* **Mobile:** elle contient les attributs et méthodes communes aux objets se déplaçant sur le terrain.  
* **Tank:** elle hérite de **Mobile** et fait la liaison avec l'intelligence artificielle.  
* **Projectile:** la deuxième et dernière classe qui hérite de **Mobile**, qui correspond à objet créé lorsqu'un tank tire.  
* **Arme:** peu utile pour l'instant mais qui facilitera l'ajout de nouveau type de projectile.  
* **Direction:**  permet de donner la direction d'un mobile.  
* **TestPhysics:** elle contient les différent jeu de test.

## Sensors:

Ce package se comporte comme un radar du tank. Il permet de définir l'orientation, la position du tank et calcul la distance qui le sépare d'un obstacle.


# Le manuel de l'utilisation:

## Modes de jeu :

### Mode Dev:
  Pour y accéder, il faut clicker sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Code-50.png).  
  Dans ce mode, l'utilisateur pourra rajouter des tanks en cliquant sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Plus%20Math-50.png). Une fenêtre s'affiche pour permettre l'ajout d'un nouveau tank tout en lui affectant un nom et une couleur qu'on choisi depuis une palette.  
  
  Pour rajouter un script dans un tank, il faudra l'écrire dans l'éditeur de code en dessous de la liste des tanks. Juste en dessous de l'éditeur, il y a une petite page qui contient des instructions qui peuvent aider l'utilisateur pour faire bouger le tank auquel il affecte le code source.  
  Il est possible d'importer un script qui existe déjà sur la machine en appuyant sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Add%20File-50.png). 

### Mode Jeu:  
  Pour y accéder, il faut clicker sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Controller-50'.png).  
  
  Dans ce mode, l'utilisateur peut glisser les tanks programmés pour que ces derniers bougent selon le script qu'on leur a donné. Il pourra aussi modifier un tank en faisant un clic droit dessus, une fenêtre s'affiche pour permettre de changer le nom et la couleur.  
  L'utilisateur peut aussi supprimer un tank en appuyant sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Delete.png), mais il faut d'abord sélectionner le tank en question depuis le panneau et non pas l'arène.  
  Pour ce faire, l'utilisateur doit appuyer sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Sleep%20Mode-50.png) . Et pour arrêter les tanks il faudra appuyer sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Start-50.png)  


### Mode Debug:
  Pour y accéder, il faut clicker sur le bouton ![](https://github.com/zaydhach/ThePyBotWarPro/blob/master/src/ressources/Bug-50.png).  

  Dans ce mode, l'utilisateur pour code et jouer au même temps car il regroupe les deux modes Jeu et Dev. On pourra aussi savoir si on a des erreurs dans le script grâce à la console qui affiche la sortie du code exécuté.

## Fonctionnalités :

### Undo / Redo :

Le bouton ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/undo.png) permet d'annuler une modification sur l'éditeur de code.

Le bouton ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/redo.png) permet de refaire une modification sur l'éditeur de code. 

### Générateur de carte : 

Le bouton ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/genMap.png) permet de générer une nouvelle disposition des mûrs lorsque le terrain de jeu est vide.

### Sauvegarder et revenir sur un état du jeu :

Le bouton ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/Screenshot.png) permet de sauvegarder l'état actuel du jeu, lorsque ce dernier est en pause.

Le bouton ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/Reset.png) permet de revenir sur le dernier état sauvegardé.

### Autre :

* Clic droit sur un tank placé sur le terrain affiche un menu contextuel permettant désormais de l'orienter ou le supprimer.

* Orienter un tank placé sur le terrain à l'aide des flèches directionnelles sur le clavier.

* Les messages de la console sont affichés de la même couleur du tank à qui ils se rattachent.

* Modifier le nom d'un script en effectuant un clic droit sur le script du menu "vos tanks".

* Une icone ![](https://github.com/BKader44/PyBotWarV4/blob/master/Icones%20Nouvelles%20Fonctionnalités/warning.png) est affichée à la droite des tanks dont le script contient des erreurs.

* Modifier un script modifie aussi le comportement des tanks présents sur le terrain du jeu et partageant ce même script.

* Effectuer un double clic sur une des fonctions du menu "Aide" permet de l'ajouter à l'éditeur de code.

#Etude des performances :

 Durant nos tests du jeu, nous sentions quelques lenteurs au niveau de nos ordinateurs à chaque fois qu'on le lançait,
les ventilateurs commençaient aussi à tourner à fond.

Nous avions donc pensé à vérifier les performances du jeu, nous avons commencé par utiliser l'outil eclipse "JVM Monitor" qui permet entre autres d'observer l'usage de la mémoire et du CPU.

Au démarrage du jeu, l'utilisation du CPU de la JVM et de la mémoire semblait correct  jusqu'à ce qu'on ajoute 
des tanks et qu'on appuye le bouton "start", la consommation montait énormément : 100% du CPU de la JVM et 280M de mémoire.

Nous avons alors commencé à utiliser un deuxième outil eclipse "Eclipse Memory Analyzer", cet outil permet d'aider à 
trouver où se situent les fuites mémoires et de détecter les gaspillages et améliorations possibles de l'utilisation de la
mémoire. c'est là le point fort de cet outil.

![](https://github.com/BKader44/PyBotWarV4/blob/master/Performances/PerfMac.png)

Le suspect le plus probable de cette fuite de mémoire s'avère être la bibliothèque "Jython" qui pour l'instant nous est indispensable pour le bon fonctionnement du jeu. Néanmoins, nous avons essayé de remplacer la version actuel de "Jython" par une version antérieur, et les résultats étaient plutôt étonnant, les pertes de mémoire ont été divisé par deux.  

# TODO:

* **Déplacer un tank présent sur l’aire de jeu :** Pouvoir déplacer un tank déjà présent sur le terrain du jeu lorsque le jeu est en pause.  
* **Décalage des déplacements :** Problème de synchronisation des tanks.  
* **Fluidité des animations :** Améliorer les animation du jeu.
* **Editeur de tableaux :** Rajouter un mode où le joueur peut créer son propre terrain de jeu.
* **Performances :** Trouver une solution au problème de performances (Voir partie étude des performances).
* **Rajouter des sons**. 