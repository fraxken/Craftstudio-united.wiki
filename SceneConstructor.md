# SceneConstructor 

Cet class va servir à analyser vos objets en scène et les triers en différente catégories. Catégories que vous pouvez d'ailleurs ajouter vous même. 

## Dépendances 
* Aucune 

## Base du système.

Pour pouvoir utiliser cet class vous allez devoir faire un scanroom dans un de fichier de jeu. (Attention la class UserInterface fait un scanroom automatique si il n'est pas encore fait). 

```lua
function Behavior:Awake()
    SceneConstructor:Scanroom()
end
```

## Les différentes commandes possible.

### Get 

### Destroy

### Message

### ObjectDestroy

### Out_Memory (automatic function)