## ControllerSpec.js : Contient l'ensemble des tests unitaires exécutés dans le programme.
### Partie 'controller' : 
* TEST 1 : devrait montrer les entrées au démarrage.
* TEST 6 : devrait montrer le bloc de contenu quand une tâche existe.
* TEST 7 : devrait cacher le bloc de contenu quand il n'y a pas de tâches.
* TEST 8 : devrait checker le bouton "toggle all", si toutes les tâches sont terminés.
* TEST 9 : devrait mettre en place le bouton "clear completed".
* TEST 10 : devrait mettre en évidence le filtre "Tous" par défaut.
* TEST 11 : devrait mettre en évidence le filtre "Actif" quand on commute en vue active.

#### Partie 'routing' : 
* TEST 2 : devrait montrer toutes les entrées sans itinéraire ('').
* TEST 3 : devrait montrer toutes les entrées sans "tout" itinéraire ('#/').
* TEST 4 : devrait montrer les entrées actives.
* TEST 5 : devrait montrer les entrées complétées.

#### Partie 'toggle all' :
* TEST 12 : devrait basculer toutes les tâches terminées.
* TEST 13 : devrait mettre à jour la vue.

#### Partie 'nouvelle tâche' :
* TEST 14 : devrait ajouter une nouvelle tâche au modèle.
* TEST 15 : devrait ajouter une nouvelle tâche à la vue.
* TEST 16 : devrait effacer le champ d'entrée quand une nouvelle tâche est ajoutée.

#### Partie 'suppression d'élément' :
* TEST 17 : devrait supprimer une entrée du modèle.
* TEST 18 : devrait supprimer une entrée de la vue.
* TEST 19 : devrait mettre à jour le nombre d'éléments.

#### Partie 'remove completed' :
* TEST 20 : devrait supprimer une entrée complétée du modèle.
* TEST 21 : devrait supprimer une entrée complétée de la vue.

#### Partie 'element complete toggle' :
* TEST 22 : devrait mettre à jour le model.
* TEST 23 : devrait mettre à jour la vue.

#### Partie 'Modifier élément' :
* TEST 24 : devrait passer en mode édition.
* TEST 25 : devrait quitter le mode d'édition quand on valide.
* TEST 26 : devrait garder les changements quand on valide.
* TEST 27 : devrait supprimer l'élément du modèle lors de la persistance d'un titre vide.
* TEST 28 : devrait supprimer l'élément de la vue lors de la persistance d'un titre vide.
* TEST 29 : devrait quitter le mode d'édition quand on annule.
* TEST 30 : ne devrait pas garder les changements quand on annule.

## SpecRunner.html : Lance les tests unitaires.
Pour que le fichier fonctionne, il faut : 
1. installer Node.js. 
2. à partir de la console Node.js, se placer dans le dossier du projet et utiliser la commande _npm install jasmine-core_ pour installer tous les fichiers Jasmine nécessaire.