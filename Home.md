### English note 

A english version is incomming soon.

***
# French GUIDE

Bienvenue sur le wiki du framework **United** pour le logiciel **CraftStudio**. Un framework est un ensemble d'outil qui va vous **permettre de développer et gérer votre jeu plus facilement**. 

### Comment le framework fonctionne ? 

Chaque metatable du framework est stocké dans une function ce qui leur empêche de s’exécuter au lancement direct du programme comme par défaut sur CraftStudio (Sauf pour le constructeur et quelques metatables de base vitale au fonctionnement du framework).

Le constructeur va construire chaque metatable en exécutant simplement les fonctions **Core** de chaque tableau préexistant, si à la fin il reste des tableaux non utiliser alors le constructeur les supprime de la mémoire RAM du programme. 

### Premier pas : 

Pour commencer les bases vont être de construire les metatables nécessaires à votre projet dans un fichier en fin du framework. Exemple : 

![](http://lib.antarka.com/wiki/bootposition.jpg)

```lua
-- L'utilisateur appelle les Class qu'il a envie d'utiliser.
United.Constructor( {
    "Font", 
    "Lang", 
    "Ascii", 
    "SceneConstructor",
    "TaskCron", 
    "Stylesheets", 
    "UserInterface" 
} )
```

**Certaines class ont des dépendances à d'autres classes**, alors **faites attention**. Ces dépendances sont notifiées dans les documents liés à chacune d'entre elles.

Découvrons ensemble les différentes class et modules, pas d'inquiétude vous n'êtes pas obligé à apprendre quoi ce soit pour le moment : 

## Reference

* [Core de la framework](https://github.com/fraxken/Craftstudio-united/wiki/United-core)
* [Constructeur de scène.](https://github.com/fraxken/Craftstudio-united/wiki/SceneConstructor)
* [Tâche de fond](https://github.com/fraxken/Craftstudio-united/wiki/Gestion-des-t%C3%A2ches)
* [UserInterface](https://github.com/fraxken/Craftstudio-united/wiki/UserInterface)
* [Stylesheets](https://github.com/fraxken/Craftstudio-united/wiki/Stylesheets)

**Des class plus simple mais très pratique :** 

* [Timer](https://github.com/fraxken/Craftstudio-united/wiki/Timer)
* [Font](https://github.com/fraxken/Craftstudio-united/wiki/Font)
* [Ascii](https://github.com/fraxken/Craftstudio-united/wiki/ASCII)
* [Lang](https://github.com/fraxken/Craftstudio-united/wiki/Language)
* [Ray](https://github.com/fraxken/Craftstudio-united/wiki/Ray)

**Annexes :** 

* [Nouvelle function craftstudio](https://github.com/fraxken/Craftstudio-united/wiki/Craftstudio-function)
* [Nouvelle index gameObject](https://github.com/fraxken/Craftstudio-united/wiki/gameObject)
* [Storage](https://github.com/fraxken/Craftstudio-united/wiki/Storage)

***

## UserInterface (pratique et tutoriel)

Dans cette partie nous allons voir en pratique la réalisation d'un HUD avec la framework United, mais aussi les Class qui constitue UserInterface comme Scroll, Fade etc.

**Novice function**
* [Switch et container](https://github.com/fraxken/Craftstudio-united/wiki/Switch-et-container)
* [Stride et sous-container]()
* [Redimension de l'écran]()
* [Positionnement]()

***

**Animation function [Prochain patch]**
* [Ajouter une animation]()
* [Animation par action]()

***

**Stylesheets**
* [Commandes d'animation et position](https://github.com/fraxken/Craftstudio-united/wiki/Stylesheets-%7C-Position-&-animation)
* [Commandes uniques]()
* [Sous commandes]()
* [Commandes d'action]()

***

**Input [en développement pour plus tard]**
* [Vue global]()
* [Submit et Reset]()
* [Type texte et déclinaison]()
* [Traitement de données]()

***

**Librairie [prochain patch]**
* [Scroll]()
* [Fade]()
* [Popup]()
* [Particules 2D]()
* [Console]()

## SceneAction (en pratique) 

En cours de développement. Une class encore très hypothétique. 

***

## FAQ

### Ordre des fichiers du framework ? 
* _Constructor[important] tout en haut. (le reste n'a pas de réelle importance).  
* Le fichier boot avant les fichiers script de jeu. 
* Les fichiers de jeux tout en bas.

### Quel licence ?
* MIT

### Version actuelle de la framework
* 1.0 beta