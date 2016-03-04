## Environnement

Plateau de 16 sur 9 cases pour un total de 144 cases.
Le plateau dispose de 2 couches :
- Première couche qui représente les cases vides, villes ou rivières
- Deuxième couche qui représente les cases dont une forêt est présente 
 
Initialement, il y aura environ 20 cases de ville, 30 cases de rivière et 100 cases vides.  
Schéma du plateau de départ :  
![Aperçu du plateau de départ](http://s9.postimg.org/b4331ni3j/starting_board2_1080p.png)

On dispose d'un montant d'argent au début du jeu : 1 000 000 €.  
La plantation d'une forêt d'arbre a un coût défini selon le type d'arbre (variant de 7 000 à 10 000 €).

L'oxygène est exprimé en g/jour.
L'eau est exprimé en L/jour.

### --- Caractéristiques des cases ---

Case vide
- Taille : 1x1
- Oxygène requis
- Eau fournie

Case rivière
- Taille : 1x1
- Eau fournie bonus (aux 8 cases alentours)

Case ville
- Taille : 1x1, 2x1, 1x2, 2x2
- Population
- Oxygène Requis : Population * 700

Case forêt d'arbre
- Taille : 1x1
- Type : Chêne, Pin, Hêtre, Épicéa
- Facteur d'oxygène : 20, 18, 16, 22 (respectivement pour chaque type)
- Coût de plantation (selon Type) : 9 000, 8 000, 7000, 10 000
- Eau requise (selon Type) : 200, 180, 160, 220
- Oxygène produite (aux 8 cases alentours) : 
    - si eau fournie < eau requis :: Eau fournie/Eau requis * Facteur d'oxygène
    - si eau fournie = eau requis :: Facteur d'oxygène
    - si eau fournie > eau requis :: Eau requis/Eau fournie * Facteur d'oxygène

### --- Définition du score ---

Le score dépend des facteurs suivants : Argent dépensé, Surplus d'oxygène, Manque d'oxygène, Oxygène efficace

Formule : Argent total - Argent dépensé - Surplus d'oxygène - Manque d'oxygène + Oxygène efficace

Exemple :  
Argent total = 1 000 000  
Argent dépensé = 700 000  
Oxygène à fournir = 10 000  
Oxygène en trop = 1 500  
Oxygène en manque = 1 000  
Oxygène efficace = 9 000

Score final : 1 000 000 - 700 000 - 1500 - 1000 + 9000 = 306 500

Dans notre cas, l'argent a trop d'importance. L'idée sera d'équilibrer le poids de l'argent et de l'oxygène en appliquant des facteurs, nous pourrions ainsi appliquer un facteur 0.1 sur l'argent afin de réduire son importance.

Score final après application du facteur : 10 000 - 7 000 - 1500 - 1000 + 9000 = 9500

Il faudra donc essayer de produire l'oxygène optimal (ni trop ni pas assez) tout en dépensant le moins possible d'argent.