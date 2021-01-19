# Réalisé par Dinh Huu Nhan HO
## Conception
### Itération 1:
Nos user-story de l'itération 1 n'était pas bien, la maquette était assez rudimentaire 
![iteration1](uploads/ade36ee70f00078167bcd81cbb9a3db0/iteration1.PNG)

### Itération 1 bis (après le revue 1 et le rétrospective 1):
Nous avons refait le user-story ainsi que la maquette
#### User-story:
![US_I2](uploads/bc8156ed3624246b8c8681f91b14ee75/US_I2.PNG)
#### Maquette: 
![maquette](uploads/ebff817ff3f776fd3b71d153c2a04cfb/maquette.PNG)
#### Diagramme de classes:
Dans cette US, nous avons seulement besoin de la Class Produit.
L'attribut "type" pour déterminer le type de l'offre, "prix" pour consulter son prix et "photo" pour l'affichage de sa photo.
[bd_produit](uploads/28f391ce8cdacef10192be10fc44f3c6/bd_produit.PNG)
## Code
### Routage
> Le nom de la route est :
```php 
localhost:9999/produit
```
### Contrôleur
Comme la liste des offres est organisée par type du produit, la méthode findBy() cherche les offres avec un type du produit correspondant pour l'affichage de templates/Produit/index.html.twig
src/controller/ProduitController.php
![controller](uploads/586c0082a7da663e208fa9854de1a110/controller.PNG)
Utilisation du contrôleur pour l'affichage des offres dans le fichier index.html.twig 
templates/Produit/index.html.twig
![affichage](uploads/eddfabc201560c02f806cc9840157a0b/affichage.PNG)
### Test: 
Le test est situé tests/unit/testclassProducteur.php, il a but pour tester des fonctions de la classe Produit
![test](uploads/c93851467fbbe77b8d35c424f2fa64c1/test.PNG)
