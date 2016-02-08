# Introduction

Bienvenue sur le Wiki de notre projet du second semestre de première année de Master INFO à Lille 1.  
Étudiants : Nicolas Vasseur et Valentin Ramecourt  
Encadrant : [M. Bilasco](http://www.lifl.fr/~bilasco/)

# Règles du jeu

## ---------- Environnement ----------

Plateau de 16 sur 9 cases pour un total de 144 cases.
Le plateau dispose de 2 couches :
- Première couche qui représente les cases vides, villes ou rivières
- Deuxième couche qui représente les cases dont une forêt est présente 
 
Initialement, il y aura environ 20 cases de ville, 30 cases de rivière et 100 cases vides.

On dispose d'un montant d'argent au début du jeu : 1 000 000 €.  
La plantation d'une forêt d'arbre a un coût défini selon le type d'arbre (variant de 7 000 à 10 000 €).

L'oxygène est exprimé en g/jour.
L'eau est exprimé en L/jour.

### ----- Caractéristiques des cases -----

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
- Type/Facteur d'oxygène : Chêne, Pin, Hêtre, Épicéa
- Facteur d'oxygène : 20, 18, 16, 22 (respectivement pour chaque type)
- Coût de plantation (selon Type) : 9 000, 8 000, 7000, 10 000
- Eau requis (selon Type) : 200, 180, 160, 220
- Oxygène produite (aux 8 cases alentours) : 
    - si eau fournie < eau requis :: Eau fournie/Eau requis * Facteur d'oxygène
    - si eau fournie = eau requis :: Facteur d'oxygène
    - si eau fournie > eau requis :: Eau requis/Eau fournie * Facteur d'oxygène

### ----- Définition du score -----

Le score dépend des facteurs suivants : Argent dépensé, Surplus d'oxygène, Manque d'oxygène, Oxygène efficace

Formule provisoire : Argent total - Argent dépensé - Surplus d'oxygène - Manque d'oxygène + Oxygène efficace

Plus de détails à venir...