#Stylesheets global librairie 

Cette page contient l'ensemble des commandes CSS ainsi qu'une description et de type de valeur supporter. Si vous pensez rencontrer un problème ou que quelque chose est mal expliqué faite le savoir ! 

#### Librairie container

Clé | Type possible | Description 
--- | --- | --- 
switch | `string` | Permet de changer le container actif.
switch_on | `function` | Exécute la function à **l'entrer** du container.
switch_off | `function` | Exécute la function à la **sortie** du container.
escape | `function` | Exécute la function lors de l'action touche "**ECHAP**".
stride | `string` | Permet de changer le stride actif.

***

#### Librairie userinterface

Clé | Type possible | Description
--- | --- | --- 
left, right, top, bottom | `number` | Permet de positionner un objet dans la zone orthographique (**hud**)
resize | `boolean` | Permet de réattribuer les valeurs de position lors d'un élargissement de fenêtre.
zindex | `string` , `number` | Permet de changer la profondeur de l'objet. 

***

#### Librairie bouton 

Clé | Type possible | Description
--- | --- | --- 
scale | `string` , `number` , `table` | Permet de changer le scale de l'objet.
opacity | `string` , `number` | Permet de changer l'opacité de l'objet.
model | `string` | Permet de changer le modèle. 

***

#### Autres

Clé | Type possible | Description
--- | --- | --- 
action | `function`  | Appelle une sous-function en action.
url | `string` | Ouvre un lien web (nouvelle page).
redirect | `string` | Redirige sur une autre page (si navigateur ouvert).
echo | `string` | permet de print un texte.
loadscene | `string` | permet de charger une scène (attention utilise getscene)
destroy | `string` | détruit un gameObject (CS.Destroy)
exit | `boolean` `function` | permet de quitter le programme.

**Plus de commande à venir dans le prochain patch.** 