# United core 

C'est le moteur du framework. La metatable core contient énormément de variable utile au développement de votre jeu mais aussi toute les variables, metatables et comportement que vous attribuer a votre jeu.

**Attention les index et newindex de United sont définie sur United.Core, tout comme _G à pour newindex United.Core**

```lua
function Behavior:Awake()
    Testvariable = 5
    print(Testvariable) -- Return an error
    print(United.Testvariable) -- Return 5 
end
```

***

## Comment mettre à jour le core ?

**à savoir :** Le core s'occupe aussi d’exécuter les comportements update des autres metatables à mesure du possible.

```lua
function behavior:Update()
    United()
end
```

## Variables à connaitre : 

Variable | Valeur de retour | Indication
--- | --- | ---
Mouse.ToUnit | x,y  | Retourne un nombre
Mouse.Focus | x,y  | Retourne un nombre
Mouse.In | true ou false  | Retourne True si la souris est dans l'écran
Mouse.Move | true ou false | Retourne true si la souris bouge.

**Comment les utiliser dans votre jeu ? :**

```lua
function Behavior:Update()
    if United.Mouse.In then
        print("La souris est à l'intérieur de l'écran")
    end
end
```

## Les functions de la class : 

### DestroyObject(gameObject)

Détruit l'objet de la scène et des autres tableaux courant de la framework (UI et SceneConstructor) 

### Out_Memory 

La function est appelé automatiquement à chaque chargement de scène (loadscene pour être précis). Détruit tout les index non propre à la framework. Pour faire court, toutes les variables globales que vous déclarer après la construction de la framework seront détruits de la RAM et non présente dans la scène suivante.

