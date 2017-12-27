# Arborescence du dossier

--- js : Regroupe les fichiers .js qui vont animés l'application.
* app.js
* controller.js
* helpers.js
* model.js
* store.js
* template.js
* view.js

--- test : Regroupe les fichiers concernant les tests unitaires.
* ControllerSpec.js
* SpecRunner.html

--- .gitignore : Regroupe les fichiers qu'on souhaite éviter de compiler et qu'on ne veut pas voir dans le git.

--- README.md : Document explicatif du lancement de l'application.

--- index.html : Correspond à la page web qui lance l'application.

--- license.md : Licence du code (Actuellement : Licence MIT).

--- package.json : Package manager node.js qui permet de récupérer automatiquement Jasmin dans le projet.

# Description du dossier _js_
## app.js : Application global
* Fonction _Todo_ : Configure une nouvelle liste en prenant en paramètre son nom. Instancie les fichiers **store**, **model**, **template**, **view** et **controller**.
* Lance le programme en appelant la fonction _Todo_.
* Fonction _setView_ : Appel de la fonction _setView_ du **controller**.
* Charge et initialise avec la fonction _setView_, la vue Windows en fonction de l'ancre de l'URL. 
* Actualise la vue Windows s'il y a une modification de l'ancre de l'URL.
 
## controller.js : 
* Fonction _Controller_ : Prend un **model** et une **view** en paramètre et agit comme le contrôleur entre eux.
* Fonction _setView_ : Charge et initialise la vue en prenant en paramètre l'ancre de l'URL ('','active','completed').
* Fonction _showAll_ : Récupère tous les éléments et les affiche dans la liste des tâches.
* Fonction _showActive_ : Rend toutes les tâches actives.
* Fonction _showCompleted_ : Rend toutes les tâches complètes.
* Fonction _addItem_ : Fonction d'event à déclencher lorsque l'on souhaite ajouter un élément. Il va gérer l'insertion dans le DOM et la sauvegarde du nouvel élément. Prend en paramètre le nom de l'élément.
* Fonction _editItem_ : Déclenche le mode d'édition d'élément en prenant en paramètre l'id.
* Fonction _editItemSave_: Termine le mode d'édition d'élément avec succès en prenant en paramètre l'id et le nom de l'élément.
* Fonction _editItemCancel_: Annule le mode d'édition d'élément en prenant en paramètre l'id.
* Fonction _removeItem_: Supprime l'élément du DOM et du stockage correspondant à l'identifiant fourni en paramètre.
* Fonction _removeCompletedItem_: Supprime tous les éléments complétés du DOM et du stockage.
* Fonction _toggleComplete_: Met à jour l'élément dans le stockage en fonction de l'état de la case à cocher. Prend en paramètre l'id de l'élément à compléter ou incomplet, la case à cocher pour vérifier l'état complet ou non et une valeur booléen ou undefined pour empêcher le re-filtrage des éléments du todo.
* Fonction _toggleAll_: Permet de basculer toutes les cases à cocher en état d'activation ou de désactivation et de les compléter. Prend en paramètre la valeur de l’événement.
* Fonction __updateCount_: Met à jour les parties de la page qui changent en fonction du nombre restant de tâches.
* Fonction __filter _: Re-filtre les éléments en fonction du choix de séletion actif. Prend en paramètre une valeur booléen ou undefined qui force un re-filtrage des éléments.
* Fonction __updateFilterState_: Met simplement à jour les états sélectionnés du filtre nav.
* Exporte le **Controller** vers l'**app**.

## helpers.js : 

## model.js : 

## store.js : 

## template.js : 

## view.js : 

# Description du dossier _test_
## ControllerSpec.js : Contient l'ensemble des tests unitaires exécutés dans le programme.

## SpecRunner.html : Lance les tests unitaires.
