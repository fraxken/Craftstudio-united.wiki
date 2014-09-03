#Stylesheets commande d'action

Ici vous allez trouver toutes les commandes d'action du mode stylesheets pour user interface. 

Action | Indication
--- | ---
onclick | lorsque l'utilisateur clic sur l'objet
outclick | lorsque l'utilisateur outhover avec un clic actif
ondoubleclick | lorsque l'utilisateur effectue un double clic
onhover | lorsque la souris rentre dans le rendue de l'objet
outhover | lorsque la souris quitte le rendue de l'objet
next | lors de la prochaine boucle de l'objet

Une commande d'action peut avoir comme attribut une function direct ou bien un ensemble de sous-commandes CSS.

**Exemple**: 

```lua
-- avec une function direct
CSS.Menu = {
    onclick = function()
        print("on clic sur l'objet menu")
    end
}

-- avec des commandes
CSS.Menu = {
    onclick = {
        echo = "on clic sur l'objet menu";
        action = function()
            print("une sous function :D")
        end;
        model = "UI/MenuHover"
    }
}
```