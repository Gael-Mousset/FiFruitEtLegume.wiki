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

Voici la table producteur de la base de donnée :
Dans cette US, nous avons seulement besoin de la Class Producteur et essentiellement des attribut lat et lng pour pouvoir placer le producteur sur la carte. ![image](uploads/f079add5c06c664a44090a02ecebf78b/image.png)
### Validation/Retour 
> Chacun des champs du formulaire devrons être rempli s'ils sont nécessaire a l'insertion d'un consommateur dans la base de donnée. 
> Lorsque le traitement d'un consommateur est valide/invalide un message de couleur verte/rouge apparait expliquant si l'inscription a bien fonctionné.