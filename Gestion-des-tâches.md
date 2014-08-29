# Task 

Le système de tâche est une metatable qui s’exécute automatiquement dans la boucle update et qui va utiliser celle-ci pour réaliser des calcules ou des opérations dans un temps définie. Par exemple pour animer un menu qui bouge d'un point A à B ou bien même encore une génération de terrain ou un calcule lourd qu'elle va allonger sur un temps plus long pour éviter que le programme ne ce bloque.

## Dépendances 
* Aucune 

## Un exemple simple 

Dans l'exemple ci-dessous, la tâche va écrire dans la console i+1 pendant 60 millisecondes. (une boucle update). Donc cet tâche sera charger d'afficher 0->60.

```lua
TASK:New("BoucleTest",60,function(T)
    print(T.loop)
end)
```

## Connaître l'architecture du tableau qui contient les tâches 

```lua
OpenTask[i] = {
    name = name or "",
    loop = 0,
    max_loop = loop or 1,
    callback = callback or Nil
}
```

## Les functions disponibles 

### New(name,loop,callback)

Permet de définir une nouvelle tâche. La function callback peut prendre l'argument T (ou autres noms). C'est le tableau courant de la tâche. 

### Reverse(name)

Inverse l’exécution d'une tâche. (Très utile dans le cas d'une action qui peut faire des allers retours entre une state A/B).

### Update()

Commande vitale a mettre dans un behavior:update (elle s'éxecute d'elle même si vous précisez United() ou United.Core() ) 