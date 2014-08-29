# United core 

C'est le moteur de la framework en quelque sorte, du moins son index officiel ! La metatable core contient énormément de variable utile au développement de votre jeu. 

**Attention les index et newindex de United sont définie sur United.Core, tout comme _G à pour newindex United.Core**


***

## Comment mettre à jour le core ?

**à savoir :** Le core s'occupe aussi d’exécuter les comportements update des autres metatables.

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

Détruit l'objet de la scène et des autres tableaux courant de la framework (UI et SceneConstructor) 

### Out_Memory 

Détruit tout les newindex non propre à la frameworks.