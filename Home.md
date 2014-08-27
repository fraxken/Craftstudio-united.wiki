Bienvenue sur le wiki de la framework United pour le logiciel CraftStudio. Une framework est un ensemble d'outil qui va vous permettre de développer et gérer votre jeu plus facilement. 

Pour commencez les bases vont être de construire dans un fichier en fin de frameworks. Exemple : 

```lua
-- L'utilisateur appelle les class qu'il à envie d'utiliser.
United.Constructor( {
    "Font", -- Une gestion par bibliothèque des fonts présent dans le projet.
    "Lang", -- Une gestion de langue par clé
    "Ascii", -- Une gestion ascii pour les inputs
    "SceneConstructor", -- Un constructeur de scène (il découpe la scène en tableau de catégorie).
    "TaskCron", -- Une class " tâche ". 
    "Stylesheets", -- Un module stylesheets pour l'userInterface 
    "UserInterface" -- UI pour faire vos huds de manière simple
} )
```

Certaines class ont des dépendances à d'autres class, alors faites attention. Ces dépendances sont notifier dans les documents lié à chacune d'entre elle tout en haut.

Découvrons maintenant ensemble les différentes class et modules : 

[Constructeur de scène.](https://github.com/fraxken/Craftstudio-united/wiki/SceneConstructor)