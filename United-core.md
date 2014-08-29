# United core 

C'est le moteur de la frameworks en quelques sortes, du moins sont index officielle ! La metatable core contient énormément de variable utile au développement de votre jeu. Il n'y aura pas grand chose à retenir mais cet présentation était nécessaire !! 

**Attention les index et newindex de United sont définie sur United.Core, tout comme _G à pour newindex United.Core**


***

## Comment mettre à jour le core ?

**à savoir :** Le core s'occupe aussi d’exécuter les comportements updates des autres class.

```lua
function behavior:Update()
    United()
end
```

## Variables à connaitre : 

```lua
United.Mouse.ToUnit -- (x,y)
United.Mouse.Focus -- Mouse Unit - ScreenCenter (x,y)
United.Mouse.In -- true / false (if the mouse is in the screen)
United.Mouse.Move -- true / false (if the mouse is moving)
```

## Les functions de la class : 

### DestroyObject(gameObject)

Détruit l'objet de la scène et des autres tableau courant de la frameworks (UI et SceneConstructor) 

### Out_Memory 

Détruit tout les newindex non propre à la frameworks.