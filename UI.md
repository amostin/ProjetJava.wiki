### A.7 Interface graphique : Explication de la structure des écrans de l’application

## Structure du code
* J'ai choisis de ne pas utiliser le window builder car lors de mon premier projet en Java, cela m'avait embrouillé et je ne me sentais pas maître de mon code.
* J'ai utilisé la classe Box pour structurer l'interface graphique car mon application est destinée à avoir un aspect structuré avec des composants qui s'alignent plutôt que des composants placés de façon arbitraire.
  * Pour ce faire, j'ai placé les composants d'une même fonctionnalité dans une Box horizontale puis j'ai empilé toutes ces Box dans une Box verticale.

## Navigation entre les différentes fenêtres
1. L'utilisateur arrive sur l'écran de connexion. Il peut sélectionner son rôle (gérant, employé ou mécanicien) puis entrer sont mot de passe et se connecter.

![connexion](https://github.com/amostin/ProjetJava/blob/master/images/connexion.png)
1. L'employé ou le mécanicien peuvent se connecter avec leur mot de passe respectif mais je n'ai pas eu le temps de créer les vue propre à leur rôle.
1. Le gérant se connecte et arrive sur la page principale à partir de laquelle il peut effectuer toutes les actions utiles à la gestion des véhicules.

![exemple gui](https://github.com/amostin/ProjetJava/blob/master/images/exempleGui.png)
1. Le bouton tri affiche le catalogue trié seulement en console (je n'ai pas encore trouvé pourquoi il ne s'affiche pas sur l'interface graphique)

1. Le bouton filtre permet d'afficher tout le catalogue si toutes les combobox sont sur "tout"
   1. Le filtre ne fonctionne pas pour les combinaisons de filtre (par exemple gps: oui et clim: oui) mais bien pour un filtre à la fois

![filtre clim](https://github.com/amostin/ProjetJava/blob/master/images/filtreClim.png)
1. Les boutons supprimer, réparer et entretien changent l'état du véhicule

![changement etat](https://github.com/amostin/ProjetJava/blob/master/images/chgmtEtat.png)
1. Le bouton modifier formule permet d'accéder au formulaire de changement de formules

![modifform](https://github.com/amostin/ProjetJava/blob/master/images/modifForm.png)
1. En cliquant sur retour, après avoir entré les valeurs et cliqué sur modifier formule, on voit que les formules affichées ont changé

![formodif](https://github.com/amostin/ProjetJava/blob/master/images/formmodif.png)
1. Le bouton ajout voiture permet d'accéder au formulaire d'ajout de voiture

![ajoutvehicule](https://github.com/amostin/ProjetJava/blob/master/images/ajoutvehicule.png)
1. En cliquant sur retour, après avoir entré les valeurs et cliqué sur ajout voiture, on voit qu'il y a une voiture en plus dans le catalogue

![voitureajoutee](https://github.com/amostin/ProjetJava/blob/master/images/voitureajoutee.png)
1. Le bouton modifier mot de passe affiche un ecran qui permet de choisir pour qui changer le mot de passe et d'en entrer un nouveau (j'ai préféré me concentrer sur la finalisation des fonctionnalités du gérant avant de gérer les accès selon le rôle (employé ou mécanicien donc cette partie n'est pas très pertinente pour le moment)

![mdpmodif](https://github.com/amostin/ProjetJava/blob/master/images/mdpmodif.png)
1. Pour réserver, il faut entrer le numéro d'un véhicule du catalogue et cliquer sur réserver et arriver sur le formulaire de réservation (le numéro du véhicule est visible tout en haut de la fenêtre (5 dans ce cas))

![reserv](https://github.com/amostin/ProjetJava/blob/master/images/reserv.png)
1. Si le fichier client n'existe pas, il sera créé et si le client n'existe pas, il sera enregistré

![client](https://github.com/amostin/ProjetJava/blob/master/images/client.png)
1. La réservation sera écrite dans un fichier

![reservFich](https://github.com/amostin/ProjetJava/blob/master/images/reservFich.png)
1. Le véhicule sera marqué réservé

![etatResr](https://github.com/amostin/ProjetJava/blob/master/images/etatResr.png)
1. Pour louer, il faut entrer le numéro d'un véhicule et le nom du client et cliquer sur vérifier pour pouvoir imprimer le bon de location

![loc](https://github.com/amostin/ProjetJava/blob/master/images/loc.png)
1. La location sera écrite dans un fichier

![reservFich](https://github.com/amostin/ProjetJava/blob/master/images/locFich.png)
1. Pour restituer, il faut entrer le numéro d'un véhicule et le nom du client et cliquer sur vérifier pour pouvoir imprimer le bon de restitution

![loc](https://github.com/amostin/ProjetJava/blob/master/images/res.png)
1. La restitution sera écrite dans un fichier

![reservFich](https://github.com/amostin/ProjetJava/blob/master/images/resFich.png)
1. Pour la facture, il faut entrer le numéro d'un véhicule et le nom du client et cliquer sur vérifier pour pouvoir imprimer la facture

![loc](https://github.com/amostin/ProjetJava/blob/master/images/fac.png)
1. La facture sera écrite dans un fichier

![reservFich](https://github.com/amostin/ProjetJava/blob/master/images/facFich.png)
