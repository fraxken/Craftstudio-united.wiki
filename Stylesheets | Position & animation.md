#Stylesheets | Position & animation

Ces valeurs vont nous permettre de très vite positionner un menu ou bien même de lui attribuer une animation. Dans cette section nous allons voir quelques bases mais aussi des annexes comme des actions qui vont nous permettre de créer des triggers avec les animations.

### Positionnement 

Clé | Type | Explication 
--- | --- | ---
left | `number` | Positionner à partir de la gauche.
right | `number` | Positionner à partir de la droite.
top | `number` | Positionner à partir du haut.
bottom | `number` | Positionner à partir du bas.
resize | `boolean` | Permet de réattribuer les valeurs de position lors d'un élargissement fenêtre.

N'oubliez pas que le pivot d'un modèle est important lorsque vous souhaitez par exemple faire des gros menus aligner sur la gauche etc. 

### Animation 

Clé | Type | Explication
--- | --- | ---
anim_pos | `table` | valeur de décalage sur **x** et **y** 
anim_scale | `table` | valeur de scale sur **x** et **y**
anim_name | `string` | définie un nom a l'animation (optionnel)
anim_time | `number` | le temps que met l'animation à ce jouer au complet.
anim_reverse | `boolean` | Indique si l'animation peut ce reverse ou non.