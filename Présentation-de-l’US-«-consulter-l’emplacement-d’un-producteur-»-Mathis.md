# Réalisé par Mathis HAMELOTTE

## Présentation de l’US
En tant qu’utilisateur, je veux pouvoir consulter la position d’un producteur afin de...

voir exemple mapping de  l'US:![image](uploads/690d5df2b525951b8207517eb1cf201d/image.png)

## Diagramme de classes de conception
Dans cette US, nous avons seulement besoin de la Class Producteur et essentiellement des attribut lat et lng pour pouvoir placer le producteur sur la carte. ![image](uploads/f079add5c06c664a44090a02ecebf78b/image.png)

## Maquette 
![image](uploads/67777406911659f722e233214154c598/image.png)

## Mise en place du contrôleur/Routage
 Dans cette parti, on veut avoir accès au entité du producteur pour avoir son nom, prénom, adresse, téléphone et sa position en lng et lat.

La route de la page doit être: ```php localhost:9999/carteproducteur ```

Parti du code correspondant :
![image](uploads/54010537438de651ce924d3c94856ccc/image.png)

## Mise en place du Template 

### Parti HTML/CSS
Dans cette parti on veut juste un bouton retour pour revenir à la page producteur.
![image](uploads/4ceff9101f3f3303d1827cb6a189ca82/image.png)

Savoir quel producteur, nous sommes entrain de regarder la localisation.
![image](uploads/965fa6052bbae343c133802a332a8836/image.png)

Ainsi qu’afficher la carte 
![image](uploads/b4c458b9b3182a3633af6e2735c5fa2f/image.png)

### Parti JavaScript (Création et animation d’une carte LeafLet)
Création de la carte et sélection d’un Template 
![image](uploads/e51f1d056360f392513da7fce577a9a7/image.png)

Création d’un marker qui correspond à la position du producteur 
![image](uploads/50b3e9200cee7a7908820c0e26d1ab03/image.png)

Création d’un marker qui correspond à notre position actuelle 
![image](uploads/cbd28fede0420e585587b298ebee2aba/image.png)

## Test 
Dans cette US les seuls tests utile sont le test de routage  ![image](uploads/aca8b8b691769d5b7de7ef9e1bdf4ca4/image.png)

et les tests sur la table producteur

exemple d'une partie du code:
 ![image](uploads/8ac249cffb8e7f6954ce73a1c5973b9f/image.png)

## Comment avoir accès à la page ?
Il y a deux moyens d’avoir accès à la page: 
- par le biais de la page producteur en cliquant sur ``` Situer sur la carte ```  ![image](uploads/a51b160e1cc6b39c749086bbde8cfe94/image.png)

- De même pour la page détailProducteur 
![image](uploads/ab40d37f7ecd505b8ae428db8cdebd13/image.png) 

## Rendu final de la page 
![image](uploads/36320f86df6f26227d844b078841a259/image.png)