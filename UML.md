### A.3 Diagramme de classe UML et commentaire explicatif

![diagramme uml du model](https://github.com/amostin/ProjetJava/blob/master/ModelDiagram.png)

Les trois classes (Employe, Gerant et Mecanicien) sont principalement utilisées pour vérifier le mot de passe lors de la connexion donc elle n'ont aucun lien avec les autres classes du modèle.

La classe Rentacar contient le catalogue des voitures et peux créer 0 ou plusieurs instance de voiture pour soit:
* créer le catalogue initial
* trier le catalogue
* ajouter des voitures au catalogue

La classe voiture ne crée pas d'instance de Rentacar, c'est pourquoi les flèches partent de Rentacar et pointent sur Voiture