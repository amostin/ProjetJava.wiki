### A.5 Architecture MVC : Explication de l’implémentation du pattern MVC dans votre projet

* La classe `RentacarMVC` permet de lier les trois parties MVC ainsi qu'à lancer le programme. Elle instancie le modèle, le contrôleur et la vue puis ajoute la vue au contrôleur.
* Les classes de la vue vont appeler les méthodes du contrôleur pour pouvoir changer l'état du modèle.
* Les classes du modèle vont notifier la vue lors de changement.

*\* pour que les caractères soient plus lisible, je vous invite à visiter [cette page](https://github.com/amostin/ProjetJava/blob/master/RentacarDiagram.png)*

![diagramme uml complet](https://github.com/amostin/ProjetJava/blob/master/RentacarDiagram.png)