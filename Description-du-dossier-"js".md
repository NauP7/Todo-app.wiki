## app.js : Application global
* Fonction _Todo_ : Configure une nouvelle liste de tâches. Prend en paramètre le nom de la nouvelle liste. Instancie le **store**, le **model**, le **template**, le **view** et le **controller**.
* Lance la nouvelle liste de tâches en appelant la fonction _Todo_.
* Fonction _setView_ : Appel de la fonction _setView_ du **controller**.
* Charge et initialise avec la fonction _setView_, la vue Windows en fonction de l'ancre de l'URL. 
* Actualise la vue Windows s'il y a une modification de l'ancre de l'URL.
 
## controller.js : Reçoit les informations des actions à effectuer, dialogue avec le model puis envoie au view ce qu'il faut pour mettre à jour la vue.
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
* Fonction _toggleAll_: Permet de basculer toutes les cases à cocher en état d'activation ou de désactivation et de les compléter.
* Fonction __updateCount_: Met à jour les parties de la page qui changent en fonction du nombre restant de tâches.
* Fonction __filter _: Re-filtre les éléments en fonction du choix de sélection actif. Prend en paramètre une valeur booléen ou undefined qui force un re-filtrage des éléments.
* Fonction __updateFilterState_: Met simplement à jour les états sélectionnés du filtre nav.
* Exporte le **Controller** vers l'**app**.

## helpers.js : Constitué de fonctions génériques sur la fenêtre windows.
* Fonction _qs_ et _qsa_ : Permet d'obtenir un ou des éléments grâce aux sélecteurs CSS. (qs : querySelector(); qsa : querySelectorAll())
* Fonction _on_: Evénement target.
* Fonction _delegate_ : Associe un gestionnaire d'événement pour tous les éléments qui correspondent au sélecteur, maintenant ou dans le futur, en fonction d'un élément racine.
* Fonction _parent_ : Trouve le parent de l'élément avec le nom de balise donné.

## model.js : Gère les données le tant que l'application se lance.
* Fonction _Model_ : Crée une nouvelle instance de modèle et raccorde le stockage fourni en paramètre.
* Fonction _create_ : Crée un nouveau modèle de tâches. Prend en paramètre le nom de la tâche et la fonction à déclencher après la création du modèle.
* Fonction _read_ : Trouve et renvoie un modèle du stockage. Si aucune requête n'est donnée en paramètre, il retournera simplement tout. Si une chaîne ou un nombre est passé en paramètre, cela ressemblera à l'ID du modèle à trouver. Enfin, il est possible de lui passer un objet à comparer.
* Fonction _update_ : Met à jour un modèle en lui attribuant un ID, des données à mettre à jour et une fonction à déclencher lorsque la mise à jour est terminée.
* Fonction _remove_ : Supprime un modèle du stockage. Prend en paramètre l'id de l'élément à supprimer et la fonction à déclencher lorsque la suppression est effectuée.
* Fonction _removeAll_ : Supprime toutes les données du stockage. Prend en paramètre la fonction à déclencher lorsque la suppression est effectuée.
* Fonction _getCount_ : Renvoie le nombre de tâches actives, complètes et total.
* Exporte le **Model** vers l'**app**.

## store.js : Transforme les données du model en données persistantes côté client.
* Fonction _Store_ : Crée un nouvel objet de stockage côté client et créera une collection vide si aucune collection n'existe déjà. Prend en paramètre le nom de la base de données qu'on souhaite utiliser.
* Fonction _find_ : Trouve les éléments basés sur une requête donnée en tant qu'objet JS.
* Fonction _findAll_ : Récupère toutes les données de la collection.
* Fonction _save_ : Sauvegarde les données dans la base de données. Si aucun élément n'existe, il créera un nouvel élément, sinon il mettra simplement à jour les propriétés d'un élément existant.
* Fonction _remove_ : Retire un élément du stockage en fonction de son identifiant.
* Fonction _drop_ : Abandonne tout le stockage et commence vide.
* Exporte le **Store** vers l'**app**.

## template.js : Mettre en forme les éléments qui vont être mis à jour dans le view.
* Fonction _Template_ : Définit les valeurs par défaut pour toutes les méthodes du **Template**.
* Fonction _show_ : Crée une chaîne HTML <li> et la renvoie pour l'insérer dans l'application.
* Fonction _itemCounter_ : Affiche un compteur du nombre de tâches à terminer.
* Fonction _clearCompletedButton_ : Met à jour le texte dans le bouton "Clear Completed".
* Exporte le **Template** vers l'**app**.

## view.js : Mettre à jour et modifier la vue.
* Fonction _View_ : Prend en paramètre le **Template** et effectue le lien avec les éléments HTML.
* Fonction __removeItem_ : Supprimer un élément sur la vue en fonction de son ID.
* Fonction __clearCompletedButton_ : Affiche ou non le bouton "ClearCompleted".
* Fonction __setFilter_ : Filtre les éléments en fonction de l'ancre URL de la page.
* Fonction __elementComplete_ : Actualise la class de l'élément cochée (completed).
* Fonction __editItem_ : Actualise la class et la case de l'élément en cours de modification (éditing).
* Fonction __editItemDone_ : Actualise l'élément modifiée.
* Fonction _render_ : Renvoie la commande donnée avec les options.
* Fonction __itemId_ : Récupère et renvoie l'ID de l'élément.
* Fonction __bindItemEditDone_ : Gère les événements lors de la validation d'une modification.
* Fonction __bindItemEditCancel_ : Gère les événements lors de l'annulation d'une modification.
* Fonction _bind_ : Prend un événement de l'application et modifie le gestionnaire.
* Exporte le **View** vers l'**app**.