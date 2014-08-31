#Nouvelle index gameObject

La metatable gameObject contient désormais de nouvelle index. Ces index vont servir à raccourcir des commandes de tout les jours, par exemple : 

```lua
-- Avant
self.gameObject.transform:GetPosition()

-- Maintenant
self.gameObject.Pos 
```

## Le tableau de ces nouvelles index : 

Index | Indication
--- | --- 
Pos | retourne transform:GetPosition()
LocalPos | retourne transform:GetLocalPosition()
Angle | retourne transform:GetEulerAngles()