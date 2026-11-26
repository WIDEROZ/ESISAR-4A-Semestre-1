# I - Travail préparatoire
#### Question 1
$$V_{s} + V_{R} = V_{e}$$
$$V_{s} + Ri = V_{e}$$
Ainsi, 
$$\boxed{V_{s} + RC \frac{dV_{s}}{dt} = V_{e} }$$

#### Question 2
$$V_{s}(1+j \omega RC) = V_{e}$$
Ainsi, 
$$\boxed{H(p) = \frac{1}{1+RC p}}$$



#### Question 3
$$\boxed{\omega_{c} = \frac{1}{RC}}$$
C'est un passe bas

#### Question 4
NON

#### Question 5
$$h(t) = \frac{1}{RC}e^{ -\frac{t}{RC} }$$

#### Question 6
$$T_{e} = 20.83 \, \mu s$$

$$H(z) = \frac{T_{e}}{RC} \sum_{k = 0}^{+ \infty} \left( ze^{ \frac{T_{e}}{RC} } \right)^{-k} = \frac{T_{e}}{RC} \times \frac{1}{1-z^{-1} e^{ -\frac{T_{e}}{RC} }}$$

#### Question 7
$$\left( 1-z^{-1}e^{ -\frac{T_{e}}{RC} } \right)y(z) = \frac{T_{e}}{RC}x(z)$$
En discretisant :
$$\boxed{y(n) = e^{ -\frac{T_{e}}{RC} }y(n-1) + \frac{T_{e}}{RC} x(n)}$$
Ainsi : 
$$\boxed{y(n) = 0.8119y(n-1) + 0.2083 x(n)}$$

## 2.1  - Caractérisation d'un filtre RC
Dans le cadre du TP : $f_{c} = 1,591 \, kHz$

## 2.2  - Caractérisation de filtre mystère
C'est un échantilloneur qui divise par $2$ et échantillonne toute les $20 \, \mu s$

Le temps d'execution de l'interruption dure $7 \, \mu s$.

## 2.3 - Implémentation du filtre RC discretisé
Le temps d'execution de l'interruption dure $7,5 \, \mu s$.

