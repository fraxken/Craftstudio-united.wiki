#Nouvelle index gameObject

La metatable gameObject contient désormais de nouvelle index. Ces index vont servir à raccourcir des commandes de tout les jours, par exemple : 

```lua
-- Avant
self.gameObject.transform:GetPosition()

-- Maintenant
self.gameObject.Pos 
```

## Le tableau de ces nouvelles index : 

#### Global

Index | Indication
--- | --- 
Pos | transform:GetPosition()
Localpos | transform:GetLocalPosition()
Scale | transform:GetLocalScale()
Angle | transform:GetEulerAngles()
Localangle | transform:GetLocalEulerAngles()
Orientation | transform:GetOrientation()
Localorientation | transform:GetLocalOrientation()
Name | GetName()
Parent | GetParent()
Children | GetChildren()
Scriptedbehavior | GetComponent("ScriptedBehavior")

#### ModelRenderer 

Index | Indication
--- | --- 
Getmodel | modelRenderer:GetModel()
Animation | modelRenderer:GetAnimation()
Animationtime | modelRenderer:GetAnimationTime()
Startanimation | modelRenderer:StartAnimationPlayback(true)
Stopanimation | modelRenderer:StopAnimationPlayback()
Isplay | modelRenderer:IsAnimationPlaying()
Modelopacity | modelRenderer:GetOpacity()

#### TextRenderer

Index | Indication
--- | --- 
Font | textRenderer:GetFont()
Text | textRenderer:GetText()
Alignment | textRenderer:GetAlignment()
Textwidth | textRenderer:GetTextWidth()
Textopacity | textRenderer:GetOpacity()

#### MapRenderer

Index | Indication
--- | ---
TileSet | mapRenderer:GetTileSet()
Mapopacity | mapRenderer:GetOpacity()
Chunk | mapRenderer:GetChunkRenderDistance()

#### Physics

Index | Indication
--- | ---
LinearVelociy | physics:GetLinearVelocity()
AngularVelocity | physics:GetAngularVelocity()
Mass | physics:GetMass()
Friction | physics:GetFriction()

## GameObject nouvelle function classique

#### gameOject.Get( child_name ) 

Si vous souhaitez par exemple sélectionner l'enfant de nom "test" présent dans le gameObject. Ceci remplace FindChild()

```lua
local enfant = self.gameObject.Get("test")
```