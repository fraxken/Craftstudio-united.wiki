# Lang 

Cet metatable va vous permettre de développer des bibliothéques de mots clés. 

## Dépendances 

* SceneConstructor 

## Variable à connaitre : 

```United.Lang.ActiveLang = "EN"```

## Les functions de la metatable : 

#### New(lang)

Change instantanément tout les clés grâce au nouveau registre. 

```lua
function Behavior:Update()
    if CS.KeyReleased("A") then
        United.Lang:New("FR")
    end
end
```

## Crée un fichier de langue 

