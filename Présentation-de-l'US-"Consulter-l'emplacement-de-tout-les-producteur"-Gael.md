# Mise en place
## Présentation
![pws1](uploads/f2efd45e99f6bb36d6e5b7db22ff7160/pws1.PNG)
## Routage
> Le routage est simple un lien sera placé dans un bouton nommé **"Carte"** dans la barre de navigation.
> Le nom de la route est :
```php 
localhost:9999/carte
```
## Explication
### Carte
> Affichage simple de la carte au centre de la page.
> La carte et center sur la rochelle et des point de géolocalisation apparence sur la carte de manier visible.  
> un fois clique dessue les point de géolocalisation afficherons les information du producteur concerner dans une bulle. 
### Récupération dans la base de donnée
> les information relative à la géolocalisation serons prie dans la basse de donné aussi que les information du producteur pour être afficher.    

Voici la table consommateur de la base de donnée :
![Capture](uploads/c9f87d68b6541ae29d3a0b7e4d2c2aa8/Capture.PNG)
### Validation/Retour 
> Chacun des champs du formulaire devrons être rempli s'ils sont nécessaire a l'insertion d'un consommateur dans la base de donnée. 
> Lorsque le traitement d'un consommateur est valide/invalide un message de couleur verte/rouge apparait expliquant si l'inscription a bien fonctionné.