# Story du livecoding

## Créer un modèle

* Modèle powerpuff (qui veut dire super nana)
* 1 attribut : son nom de type string
* Instanciation de Belle : create() avec injection d’un snapshot vide
* Affichage du nom de la powerpuff > !!! ca plante !!! car implicitement propriétés obligatoires

* Nouvelle instanciation avec snapshot renseigné
* Autre façon de corriger : type.maybe

* Types plus compliqués : enumération `[aggressive, happy]`
* Ajout de la prop mood
* Instanciation de Belle avec un mood `sad` > !!! ca plante !!!

## Muter un modèle
* On change le nom directement sur l’instance => ça plante !!!
* m-s-t force la mutation via une action afin de pouvoir créer un nouveau snapshot
* On définit une action setMood() qui prend un mood et le modifie dans l’instance
* “self” = instance elle-même
* Appel de l’action sur l’instance => ça marche !! \o/
