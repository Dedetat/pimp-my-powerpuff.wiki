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

## Créer des vues
* View = dérivation d’un état
* Ajout prop birthday avec valeur par défaut
* Vue pour calculer l’age
* On affiche le snapshot => l’age n’est pas là !!!! OMG !!!!
* La valeur de ce champ age est déduite des propriétés du modèle, il n’a donc pas sa place dans le snapshot ! 

## Cycle de vie
// TODO mettre à jour selon exemple choisi
* Il est possible d’intervenir à différents moments du cycle de vie du modèle
* preProcessSnapshot() appliqué avant l’instanciation du modèle
* On donne la valeur “nom” à l’attribut name avant l’application du snapshot
* afterCreate() appliqué après la création du modèle
* On capitalize le nom
* On instancie une powerpuff sans nom et LA !!! ca marche !!!

## Nested models
* On crée un nouveau modèle Store avec une liste de Powerpuff
* Par défaut, la liste est vide et ce grâce au type optional
* On instancie un store
* On veut ajouter une powerpuff
* Il faut passer par une action !!!
* Changer l’état de la powerpuff qu’on vient d’ajouter dans le tableau
* On peut modifier un sous-modèle et CA C’EST COOL

## Identifiers et références
* On va ajouter dans notre objet store une prop edited pour savoir quelle powerpuff est en cours de modif
* Cette propriété référence le modèle powerpuff
* On definit une action pour déterminer quelle powerpuff est éditée
* On appelle cette action sur la première powerpuff de notre liste > CA MARCHE PAS !!!
* Il faut que le modèle qu’on référence ait un identifier !!!
* Type mayBe = comme optional et la valeur par défaut est null
* Dans le snapshot, la prop edited contient seulement l’id !!
* On modifie le mood de la powerpuff en cours d’edition en passant par la prop edited et CA MARCHE !!! wahouuu

## Dev Tools
* onPatch() appelé à chaque modification du store => affiche que ce qui a été modifié !
-> C’est comme un redux dev tools !!!
* onSnapshot() est appelé à chaque modif aussi => affiche tout le state
* On peut le stocker dans le local storage pour le réappliquer quand l’utilisateur quitte l’onglet
-> C’est comme le middleware logger de redux

## Connexion à React
* Utilisation de la lib mobx-react
* On peut injecter plusieurs stores
* Mais redux c’est pas si mal au fond => on choisit de faire un store unique
* Utilisation composant Provider de mobx-react pour injecter store
* N’importe quel composant dans l’arbre a accès au store
* Dans un composant, on injecte le store récupéré via les props
* On connecte notre composant avec la fonction observer de mobx-react pour qu'il soit re-rendu

## Asynchrone

