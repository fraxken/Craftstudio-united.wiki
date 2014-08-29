# Font 

Font est une metatable assez simple. Par défaut Font contiennent deux polices par défaut : russo et Titilium-web

## Comment ajouter une autre police ?

**Je vous conseillerais très fortement de les ajouter dans un fichier en tête de projet (après le constructeur par exemple).**

```lua
United.Font.NouvellePolice = CS.FindAsset( "Police path" , "Font" )
United.Font.Test = CS.FindAsset( "Other font" , "Font" )
```

## Police par défault et call

Par défault la police est Titilium Web, alors lors des call il retourna cet police. 

```lua
self.gameObject.textRenderer:SetFont( United.Font() ) -- Est égal a police par défault.
United.Font.Default = United.Font.NouvellePolice
-- etc...
```