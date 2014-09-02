# Positionnement

Nous allons apprendre à positionner des modèles et menus dans notre scène avec une function très simple qui est : 
`UI:Pos(Objectname,x,y,resize)` 

Exemple, vous avez par exemple une scène avec un menu que vous souhaitez positionner en haut au centre de votre écran : 

```lua
function Behavior:Awake()
     UI:Pos("MenuName",{},{"top",2},true)
end
```

## Explication 

Variable | Explication 
--- | ---
ObjectName | le nom de votre gameObject (en type string)
x | Position de l'objet sur x
y | position de l'objet sur y
resize | true ou false

## Variable x et y

Ce sont des variables tableau qui vont contenir deux valeurs, en premier la position et en deuxième l