# Mise en place
## Présentation
![Capture](uploads/387f51b53e4a5a2664524e4dc8d2b656/Capture.PNG)
## Routage
> Le routage est simple un lien sera placé dans un bouton nommé **"inscription"** dans la barre de navigation.
> Le nom de la route est :
```php 
localhost:9999/inscription
```
## Explication
### Formulaire
> Afin d'afficher simplement chaque champ relatif à la création d'un consommateur j'ai mis en place un formulaire d'inscription.
> Chaque champ devra se référer a la table consommateur.
> Certain champ seront de simple champ de text et d'autre plus précis tel que des champ de mot de passe.
### Insertion dans la base de donnée
> Un bouton d'enregistrement est placé a la fin du formulaire.
> Ce bouton se renverra chaque données situé dans les champs de text et traitera ses informations pour les envoyer a la base de donnée en temps que consommateur.  

Voici la table consommateur de la base de donnée :
![Capture](uploads/c9f87d68b6541ae29d3a0b7e4d2c2aa8/Capture.PNG)
### Validation/Retour 
> Chacun des champs du formulaire devrons être rempli s'ils sont nécessaire a l'insertion d'un consommateur dans la base de donnée. 
> Lorsque le traitement d'un consommateur est valide/invalide un message de couleur verte/rouge apparait expliquant si l'inscription a bien fonctionné.