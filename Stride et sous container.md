#Stride et sous-container

Qu'est qu'un stride ? C'est tout simplement un sous container. Les strides vont vous servir dans plusieurs situations bien plus délicates à l'intérieur des containers. Par exemple vous avez un container option, mais vous avez beaucoup d'option (éditions de clavier, sonore, et j'en passe).

À partir de cette problématique vous allez créer deux gameobjets enfant à **Container_Option** qui seront par exemple : **Keyboard** et **Sound**.

Et vous allez dans votre script **index** : 

```lua
function Behavior:Awake()
    UI = United.UserInterface:New(self,true,"Accueil") 

    United.Stylesheets("Test")
end
```