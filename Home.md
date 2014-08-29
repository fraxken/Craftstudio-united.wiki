Bienvenue sur le wiki de la framework United pour le logiciel CraftStudio. Une framework est un ensemble d'outil qui va vous permettre de développer et gérer votre jeu plus facilement. 

Pour commencez les bases vont être de construire les metatables nécessaire à votre projet dans un fichier en fin de frameworks. Exemple : 

```lua
-- L'utilisateur appelle les class qu'il à envie d'utiliser.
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

Certaines class ont des dépendances à d'autres class, alors faites attention. Ces dépendances sont notifier dans les documents lié à chacune d'entre elle tout en haut.

Découvrons maintenant ensemble les différentes class et modules : 

* [Core de la framework](https://github.com/fraxken/Craftstudio-united/wiki/United-core)
* [Constructeur de scène.](https://github.com/fraxken/Craftstudio-united/wiki/SceneConstructor)
* [Tâche de fond](https://github.com/fraxken/Craftstudio-united/wiki/Gestion-des-t%C3%A2ches)
* [UserInterface](http://google.fr/)