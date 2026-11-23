Capteurs / actionneurs -> Paserelle -> Cloud

#### Cloud computing
IaaS - Infrastructure as a service : Machines vituelles
PaaS - Platmform as a Service : Environnement d'execution et services managés
SaaS - Software as a Service : 

##### Edge Computing
Rapprocher le traitement informatique des equippements qui produisent des donnés

### Besoins
- 1 - Performance et latence
- 2 - Scalability (modifier la structure ($+$ de capteurs, cients, messages) / Scale up : augmentation ressources / Scale out : Ajouter plusieurs machines)
- 3 - Disponibilité et tolérances aux pannes
- 4 - Interopérabilité
- 5 - Sécurité
- 6 - Maintenabilité et évolutivité



# COUPLAGE FAIBLE / COHÉSION FORTE


# Architecture Logicielle
#### Définition
L'architecture logicielle décrit l'organisation fondamentale d'un système logiciel. 


## Modélisations
Vue logique : Quelles sont les responsabilité des composants. 
Vue dynamique : Comments les composants interragissent-ils dans le temps.
Vue physique : ou les composants sont-ils déployés. 

### Vue logique
Quels sont les éléments logiciels et leur résponsabilités. 

Problèmes : 
![[Pasted image 20261120145210.png]]
Port non utilisé / Goulot d'étranglement


#### Formalisme
Component :
![[Pasted image 20261120145509.png]]

Connector :
![[Pasted image 20261120145153.png]]

### Vue dynamique
Schéma temporel



### Vue physique
Emplacement des composants logiciels. 
La vue physique représente le mapping des éléments structurels vers les ressources materielles et le middleware. 

Schéma : 
![[Pasted image 20261120152907.png]]


## Patron architectural
Un patron architectural est une organisation générale qui répond à un problème récurrent de conception. 

#### Architecture en couche
Modèle OSI

#### Architecture client-serveur
Requête-réponse

#### Architecture événementielle
Producteur consomateur. 
![[Pasted image 20261120154950.png]]

#### Communications synchrone / asynchrone
