# SceneConstructor 

Cet class va servir à analyser vos objets en scène et les triers en différente catégories. Catégories que vous pouvez d'ailleurs ajouter vous même en modifiant la variable Regex qui ressemble par défault à celà : 

```lua
SC.Regex = {
    ["input_"] = "input",
    ["lang_"] = "lang",
    ["container_"] = "container"
}
```

**Le système ne prend pas en compte la casse, alors pas la peine de mettre de majuscule !**

## Dépendances 
* Aucune 

## Base du système.

Pour pouvoir utiliser cet class vous allez devoir faire un scanroom dans un de fichier de jeu. (**Attention la class UserInterface fait un scanroom automatique si il n'est pas encore fait**). 

```lua
function Behavior:Awake()
    SceneConstructor:Scanroom()
end
```

## Les différentes commandes possible.

### Get(tag)
Permet de retourner un tableau avec tout les gameObjets contenant le tag argument, exemple : 

![](http://lib.antarka.com/wiki/objetscene.jpg)

```lua
function Behavior:Awake()
    SceneConstructor:Scanroom()
    local R = SceneConstructor:Get("input")
    for k,v in pairs(R) do
        print(k,v:GetName())
    end
end
```

Si dans votre scène vous aviez ajouter par exemple deux gameObjets avec des noms de type : Input_ alors le get vous les retournera. Dans notre cas voiçi ce que la console affiche.

```lua
-- Rapport d'éxecution.
1	Input_mdr
2	Input_xd
3	Input_test2
```

### Echo(tag)

Le même résultat que précédemment sauf que vous n'avez pas besoin de print les objets, là class s'en charge lui-même. 

```lua
function Behavior:Awake()
    SceneConstructor:Scanroom()
    SceneConstructor:Echo("input")
end
```

### Destroy(tag)

Supprime tout les objets de type " tag ".
```lua
SceneConstructor:Destroy("input")
```

### Message(tag,fonction,behavior)

Envoie un message à tout les objets de type "tag"

```lua
SceneConstructor:Message("input","Function",{test="lol"})
```

### ObjectDestroy

Vous permet de détruire un objet du tableau courant.

### Out_Memory (automatic function)

Cet function est automatiquement appeler au changement de scène afin de supprimer toutes les variables et le tableau storage.