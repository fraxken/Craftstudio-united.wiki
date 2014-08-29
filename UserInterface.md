#UserInterface 

La class UI ce base avant tout sur la création dynamique d'une caméra orthographic. UI vous permettera de construire votre HUD avec un ensemble d'outil puissant comme stylesheets et l'ensemble de la librairie d'utilitaire UI.

## Dépendances 

* SceneConstructor
* Task
* **Non vitale** : Font, Ascii, Lang

## Première caméra 

Dans votre premier script (souvent index) lié a un gameObject qui serait considérer comme l'index de la caméra vous aller déclarer : 

```lua
function Behavior:Awake()
    UI = United.UserInterface:New(self,true) 
end
```

Voilà votre premier HUD fonctionne ! 

## La class et ces attributs.

## Les functions