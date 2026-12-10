# I - Travail préparatoire
#### Question 1

# II - Pratique
#### 2.1 - Virgule flotante
$$7 \mu s$$
#### 2.2 - Entier
Aucune différence au niveau de la réponse fréquentielle.
Par contre le temps de l'interruption est plus court.

#### 2.3 - Compilation, optimisation et code assembleur
Le compilateur, fait un shift logic à droite pour récupérer le bit de signe, et l'aditionne avec l'input. Si le nombre est positif, le shift a droite de $1$ est bien une division par $2$, si il est négatif le shift arithmétique n'est pas exactement une division par deux, il faut alors réalligner le chiffre négatif en lui ajoutant $1$ et ainsi pouvoir appliquer le shift arithmétique.

### 3 - RII virgule fixe
#### 3.1 - RII float
Interruption : $11 \mu s$


#### 3.2 - RII virgule fixe
Il suffit de multiplier la valeur du nombre floatant par le nombre de bits de la représentation décimale : $2^{15} \times coefs$

Interruption : $2 \mu s$


## 4 - RIF à virgule fixe
#### 4.1
Interruption $13\mu s$ (sans buffer circulaire)
Interruption $12\mu s$ (avec buffer circulaire)

#### 4.2
Interruption $7\mu s$ (sans buffer circulaire)
Interruption $6\mu s$ (avec buffer circulaire)

# Bonus

| Nombre de cycles | Sans buffer circulaire | Avec buffer circulaire |
| ---------------- | ---------------------- | ---------------------- |
| Virgule flotante | $14$                   | $19$                   |
| Virgule fixe     | $25$                   | $32$                   |
