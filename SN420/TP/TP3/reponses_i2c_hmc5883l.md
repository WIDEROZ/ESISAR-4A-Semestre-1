# Réponses – Bus I²C et magnétomètre SEN12753P / HMC5883L

## Périmètre documentaire

Cette réponse utilise **uniquement les deux documents joints** :

1. **STMicroelectronics, UM1724 Rev. 14**, *STM32 Nucleo-64 boards (MB1136)*, août 2020, 68 pages.
2. **Honeywell, HMC5883L**, *3-Axis Digital Compass IC – Advanced Information*, 20 pages.

Le capteur étudié est le **HMC5883L**, indiqué comme composant interne du module **SEN12753P**. Le nom `SEN12753P` n'apparaît pas dans les deux PDF : les informations ci-dessous décrivent donc le circuit intégré HMC5883L, et non nécessairement tous les composants présents sur la carte module SEN12753P.

Les références de page ci-dessous sont les numéros imprimés dans les PDF. Pour UM1724, le chapitre et les tableaux sont également indiqués.

---

## 1. Broches I²C disponibles sur la carte Nucleo-64 et le microcontrôleur

Dans les tableaux de brochage Arduino® des différentes Nucleo-64 MB1136, le bus **I2C1** est associé aux mêmes broches du STM32 :

| Signal I²C | Broche STM32       | Connecteur Arduino de la Nucleo | Broche du connecteur |
| ---------- | ------------------ | ------------------------------- | -------------------: |
| SCL        | `PB8` (`I2C1_SCL`) | `CN5`, signal `D15`             |                   10 |
| SDA        | `PB9` (`I2C1_SDA`) | `CN5`, signal `D14`             |                    9 |

Cette affectation est donnée dans les tableaux 11 à 23 d'UM1724 pour les modèles Nucleo-64 répertoriés dans le manuel : NUCLEO-F030R8, F070RB, F072RB, F091RC, F103RB, F302R8, F303RE, F334R8, F401RE, F411RE, F446RE, F410RB, L010RB, L053R8, L073RZ, L152RE, L452RE et L476RG.

**Référence :** UM1724, § 6.11 « ARDUINO® connectors », tableaux 11 à 23, pages 37 à 53. Les lignes PB8 / I2C1_SCL / D15 et PB9 / I2C1_SDA / D14 sont visibles dès le tableau 11, page 37, puis reprises dans les tableaux des autres modèles.

### Utilisation des broches A4 et A5

Les signaux I²C peuvent également être routés vers les broches analogiques Arduino `A4` et `A5` du connecteur `CN8`, mais **ce routage nécessite de modifier les ponts de soudure** :

- `A4` (`CN8`, broche 5) peut être reliée à `PB9 / I2C1_SDA` ;
- `A5` (`CN8`, broche 6) peut être reliée à `PB8 / I2C1_SCL` ;
- mettre `SB46` et `SB52` à **ON** ;
- mettre `SB56` et `SB51` à **OFF**.

Dans la configuration par défaut décrite dans le tableau, `A4` et `A5` sont reliées à `PC1` et `PC0` (entrées analogiques), et les lignes PB9/PB8 ne sont pas reliées à A4/A5.

**Référence :** UM1724, § 6.9 « Solder bridges », tableau 10, page 26 ; § 6.11, page 37.

---

## 2. Fonctionnement du bus I²C

Le HMC5883L est un **esclave I²C**. Le maître (le STM32) démarre les échanges et fournit l'horloge sur `SCL`. Les deux lignes `SCL` et `SDA` sont partagées entre les appareils du bus. Sur le circuit intégré HMC5883L, `SCL` correspond à la broche 1 et `SDA` à la broche 16 ; la broche `DRDY` (broche 15) est une sortie optionnelle de données prêtes. Le composant prend en charge les modes I²C standard et rapide, 100 kHz et 400 kHz ; il ne prend pas en charge le mode High-Speed 3,4 MHz.

Les sorties I²C sont de type collecteur/drain ouvert : les appareils peuvent imposer un niveau bas, mais le niveau haut est obtenu par des résistances de pull-up reliées à la tension logique du bus (`VDDIO`). Au repos, les deux lignes sont donc à l'état haut. Les changements de `SDA` se font lorsque `SCL` est bas, sauf pour les conditions particulières de début et de fin :

- **START** : le maître fait passer SDA de haut à bas alors que SCL est haut ;
- **STOP** : SDA passe de bas à haut alors que SCL est haut ;
- après chaque octet de 8 bits, un neuvième coup d'horloge sert à l'acquittement : le récepteur place SDA à 0 pour un ACK, ou la laisse à 1 pour un NACK.

L'adresse transmise comprend les 7 bits de l'adresse de l'esclave, puis le bit R/W : `0` pour une écriture et `1` pour une lecture. Les octets de données sont transmis par groupes de 8 bits, accompagnés de leur bit d'acquittement.

### Séquence textuelle d'une lecture du HMC5883L

Conformément à la consigne de ne pas réaliser de schéma, aucun schéma électrique ni chronogramme graphique n'est reproduit ici. Pour lire les six octets de mesure à partir du registre `0x03`, la séquence est la suivante :

1. Le maître émet START.
2. Il envoie l'adresse du HMC5883L en écriture (`0x3C` dans la notation 8 bits du fabricant) et reçoit l'ACK de l'esclave.
3. Il envoie le pointeur de registre `0x03` et reçoit l'ACK.
4. Il émet un START répété, puis envoie l'adresse en lecture (`0x3D`) ; l'esclave acquitte.
5. L'esclave fournit successivement les six octets des registres `0x03` à `0x08`. Le maître acquitte les octets qu'il souhaite poursuivre, puis termine la lecture du dernier octet par un NACK.
6. Le maître émet STOP.

Le pointeur de registre s'incrémente automatiquement après chaque lecture réussie. Le fabricant précise qu'il faut lire les six registres de données pour permettre le chargement de la mesure suivante dans l'ensemble des registres de sortie.

**Références :** HMC5883L, « I²C Communication Protocol », page 17 ; description START/STOP et échanges, page 18 ; « Register Access », page 11 ; « Data Output Register Operation », page 16.

---

## 3. Configuration des broches du microcontrôleur et résistances de pull-up

Pour utiliser le périphérique I2C1 sur la Nucleo, les broches identifiées par UM1724 sont :

- `PB8` : `I2C1_SCL` ;
- `PB9` : `I2C1_SDA`.

Il faut configurer ces broches pour la fonction périphérique I²C, avec une sortie **open-drain**. Lorsque des résistances de pull-up externes sont présentes, le réglage de pull interne des GPIO peut rester désactivé (`No Pull`). Le numéro exact de fonction alternative (AF) et la configuration détaillée des registres GPIO dépendent du STM32 monté sur la référence Nucleo choisie ; ils ne sont pas précisés par UM1724.

La documentation HMC5883L indique que les lignes SCL et SDA **requièrent des résistances de pull-up externes** et recommande une valeur comprise entre **2,2 kΩ et 10 kΩ**, reliée à `VDDIO`. Le schéma de référence de la page 6 illustre deux résistances de 2,2 kΩ.

La résistance de pull-up interne du STM32, annoncée dans l'énoncé comme étant d'environ **40 kΩ**, n'est donc **pas adaptée comme pull-up du bus** : elle est nettement supérieure à la plage recommandée par Honeywell. Il faut prévoir une résistance externe sur chacune des lignes, sauf si le module SEN12753P en possède déjà. Le document du module n'étant pas fourni, la présence éventuelle de résistances intégrées n'est pas vérifiable ici.

**Références :** UM1724, § 6.11, page 37 (E/S STM32 compatibles 3,3 V, et non 5 V) ; HMC5883L, « Internal Schematic Diagram », page 6 ; « I²C Communication Protocol », page 17. La valeur de 40 kΩ provient de l'énoncé, pas des deux PDF.

---

## 4. Adresse I²C du HMC5883L et registres de mesure

### Adresse de l'esclave

Le HMC5883L possède une adresse I²C sur 7 bits de **`0x1E`**. Le document Honeywell présente aussi les octets d'adresse sur 8 bits, bit R/W inclus :

- **écriture : `0x3C`** ;
- **lecture : `0x3D`**.

Il ne s'agit pas de deux adresses d'esclave différentes : c'est la même adresse 7 bits `0x1E`, combinée au bit écriture/lecture.

**Références :** HMC5883L, « Register Access », page 11 ; « I²C Communication Protocol », page 17 ; tableau de spécifications, page 2.

### Registres contenant les mesures

Chaque axe est fourni sur deux registres de 8 bits. Ce qui conne un mot de $16$ bits en complément à $2$.

| Adresse du registre | Contenu | Accès   |
| ------------------: | ------- | ------- |
|              `0x03` | X MSB   | Lecture |
|              `0x04` | X LSB   | Lecture |
|              `0x05` | Z MSB   | Lecture |
|              `0x06` | Z LSB   | Lecture |
|              `0x07` | Y MSB   | Lecture |
|              `0x08` | Y LSB   | Lecture |

Les deux octets d'un axe forment un nombre signé sur 16 bits en complément à deux. La plage décrite est `0xF800` à `0x07FF`, soit -2048 à +2047.

Autres registres utiles : `0x00` Configuration A (CRA), `0x01` Configuration B (CRB), `0x02` Mode, `0x09` Status, `0x0A` à `0x0C` Identification A à C.

**Référence :** HMC5883L, « Registers » / « Register List », page 11 ; « Data Output X/Y/Z Registers », pages 15 et 16.

---

## 5. Précision de mesure et réglage du gain

Le gain est réglé dans le registre **CRB (`0x01`)**, par les bits `GN2:GN0`. Le tableau Honeywell donne les plages nominales et sensibilités suivantes :

| GN2:GN0 | Valeur à écrire dans CRB | Plage nominale indiquée |       Gain | Pas numérique |
| ------- | -----------------------: | ----------------------: | ---------: | ------------: |
| `000`   |                   `0x00` |                 ±0,88 G | 1370 LSb/G |   0,73 mG/LSb |


Pour obtenir le **meilleur pas numérique**, choisir `GN2:GN0 = 000`, donc écrire `0x00` dans CRB. La sensibilité est alors de 1370 LSb/G, soit :

`Champ (G) = valeur_brute_signée / 1370`

Le pas numérique correspondant est d'environ **0,00073 G/LSb**. Cette configuration réduit toutefois la plage de mesure à environ **±0,88 G** : si le champ appliqué dépasse cette plage, il faut choisir un gain inférieur (plage plus grande, sensibilité plus faible) afin d'éviter la saturation.

Il faut distinguer ce pas numérique du bruit réel : la spécification donne un bruit de fond typique de **2 mG**, soit **0,002 G**, à GN=0 sans moyenne de mesures. Le graphique « Typical Noise Floor » de la page 8 montre que l'augmentation du nombre d'échantillons moyennés réduit l'écart-type ; la courbe de moyenne sur 8 mesures est la plus basse. La valeur lue sur ce graphique est approximative et n'est pas fournie sous forme de tableau numérique. Le réglage `MA1:MA0 = 11` (moyenne de 8 échantillons) est donc à privilégier pour réduire le bruit, en plus du gain GN=000 si le champ reste dans la plage ±0,88 G.

**Conclusion sur la précision :** la meilleure résolution numérique spécifiée est **0,00073 G/LSb** (GN=000). Sans moyenne, le bruit de fond spécifié est d'environ **0,002 G**. La moyenne sur 8 mesures améliore la répétabilité d'après le graphique, mais le document ne fournit pas de valeur garantie exacte. Le document ne donne pas de spécification d'exactitude absolue en Gauss ; il ne faut donc pas confondre résolution et exactitude.

**Références :** HMC5883L, tableau de spécifications, page 2 ; « Configuration Register A », tableaux 3 à 6, page 12 ; « Configuration Register B », tableaux 7 à 9, page 13 ; graphique « Typical Noise Floor (Field Resolution) », page 8.

---

## 6. Le capteur est-il utilisable immédiatement après alimentation ?

Le HMC5883L démarre par défaut en **Single-Measurement Mode**. Il réalise une mesure, place les résultats dans les registres de sortie, puis retourne en mode Idle. Le document Honeywell indique qu'une première mesure valide est disponible après environ **56 ms** à partir de la mise sous tension. La spécification indique aussi un temps d'environ 200 µs avant que le composant soit prêt à recevoir des commandes I²C et d'environ 50 ms avant que le circuit analogique soit prêt.

Le capteur peut donc être lu après son temps de stabilisation sans initialisation obligatoire, mais le mode par défaut ne produit pas une suite de mesures en continu. Pour obtenir des mesures répétées en continu et choisir la moyenne/le gain, il faut écrire les registres de configuration.

Au niveau du circuit intégré, la documentation demande également une alimentation `VDD` de 2,16 à 3,6 V et une alimentation d'interface `VDDIO` de 1,71 V à `VDD`. La broche 4 (`S1`) doit être reliée à `VDDIO`. Les condensateurs externes recommandés sont un condensateur réservoir `C1` de 4,7 µF entre la broche 10 (`C1`) et la masse, et un condensateur Set/Reset `C2` de 0,22 µF entre les broches 8 (`SETP`) et 12 (`SETC`). Le module SEN12753P peut déjà intégrer ces composants, mais les PDF fournis ne permettent pas de le vérifier.

### Initialisation proposée pour la meilleure résolution numérique

Pour une mesure continue, avec moyenne de 8 échantillons, fréquence de sortie réglée à 15 Hz et gain maximal GN=000 :

| Registre | Adresse | Donnée à écrire | Effet recherché |
|---|---:|---:|---|
| Configuration A (CRA) | `0x00` | `0x70` | 8 échantillons moyennés (`MA=11`), 15 Hz (`DO=100`), mesure normale (`MS=00`) |
| Configuration B (CRB) | `0x01` | `0x00` | Gain GN=000, sensibilité 1370 LSb/G |
| Mode (MR) | `0x02` | `0x00` | Continuous-Measurement Mode |

Les transactions d'écriture indiquées par le fabricant utilisent l'adresse d'écriture 8 bits `0x3C` :

- `0x3C 0x00 0x70` : écriture de CRA ;
- `0x3C 0x01 0x00` : écriture de CRB pour le gain GN=000 ;
- `0x3C 0x02 0x00` : passage en mode continu.

Le document Honeywell donne comme exemple courant `0xA0` pour CRB (gain 5). Cette valeur ne donne pas la meilleure résolution numérique ; `0x00` est retenu ici à partir du tableau de gain de la page 13 pour maximiser la sensibilité, sous réserve que le champ mesuré reste dans ±0,88 G.

Après toute modification du gain, la première mesure conserve l'ancien réglage de gain ; le nouveau gain s'applique à partir de la mesure suivante. Il faut donc tenir compte de ce point après une écriture dans CRB.

Pour fonctionner en mesure unique répétée plutôt qu'en continu, le registre Mode (`0x02`) est écrit avec `0x01` à chaque demande de nouvelle mesure (`0x3C 0x02 0x01`). Le mode mesure unique est également le mode de démarrage par défaut.

Pour la lecture, lire les six octets `0x03` à `0x08`, puis reconstruire les trois valeurs signées 16 bits dans l'ordre X, Z, Y. Convertir ensuite chaque axe en Gauss en divisant la valeur brute par la sensibilité choisie (1370 LSb/G pour GN=000).

**Attention au délai de disponibilité :** l'exemple d'initialisation de la page 18 parle d'attendre 6 ms ou de surveiller RDY/DRDY, puis d'attendre environ 67 ms entre les mesures à 15 Hz. La description des modes de la page 14 précise toutefois que la première mesure après mise sous tension ou écriture dans les registres de mode/configuration est disponible après `2/fDO` ; à 15 Hz, cela correspond à environ 133 ms. Ces indications ne concordent pas exactement. Pour ne pas lire une donnée avant qu'elle soit prête, privilégier la surveillance du bit RDY du registre Status `0x09` ou de la broche DRDY plutôt que de s'appuyer uniquement sur un délai fixe.

**Références :** HMC5883L, spécifications « Turn-on Time », page 2 ; « I²C Interface » et « Self Test », page 9 ; « Single-Measurement Mode », page 10 ; « Mode Register », page 14 ; « Status Register », page 16 ; « Operational Examples », page 18.

---

## 7. Initialisation et calibration

### Mot « Initialization »

Le mot **« initialization »** apparaît dans les exemples d'initialisation à la mise sous tension de la page 18. Le document donne deux procédures :

- initialisation en mode continu : écriture de CRA, CRB, puis du registre Mode avec `0x00` ;
- initialisation en mode mesure unique : écriture de CRA et CRB, puis écriture de `0x01` dans le registre Mode à chaque demande de mesure.

La procédure proposée à la section 6 ci-dessus reprend le mode continu, en remplaçant la valeur CRB `0xA0` de l'exemple Honeywell par `0x00` pour obtenir la sensibilité maximale du tableau de gain.

**Référence :** HMC5883L, « Operational Examples », page 18.

### Mot « Calibration »

Le terme **« Auto Calibration »** est cité parmi les bibliothèques logicielles d'aide à la mesure de cap, à la compensation hard-iron et soft-iron, dans la liste des caractéristiques de la page 1. Le PDF ne décrit toutefois pas l'algorithme complet de calibration hard-iron/soft-iron.

Le document décrit trois fonctions pertinentes :

1. **Compensation interne set/reset automatique :** à chaque mesure, le circuit applique une impulsion Set, effectue une mesure, applique une impulsion Reset, effectue une seconde mesure, puis calcule `(Mset - Mreset) / 2`. Le fabricant indique que cela élimine/compense l'offset interne et sa dépendance à la température. Cette opération est automatique ; aucun registre de calibration utilisateur n'est à écrire pour ce mécanisme.
   **Référence :** HMC5883L, « H-Bridge for Set/Reset Strap Drive », page 10.

2. **Self-test intégré :** le registre CRA (`0x00`) permet d'activer un biais positif (`MS1:MS0 = 01`) ou négatif (`10`). Pour un self-test positif, l'exemple Honeywell écrit `0x71` dans CRA, `0xA0` dans CRB (gain 5), puis `0x00` dans le registre Mode pour démarrer les mesures en continu. À la fin du test, revenir à `0x70` dans CRA pour revenir à la mesure normale (`MS1:MS0 = 00`). Pour le gain 5, les limites indiquées pour les trois axes sont de 243 à 575 LSb.
   **Référence :** HMC5883L, « Self Test Operation », page 19 ; spécifications, page 2.

3. **Compensation du facteur d'échelle en température :** la page 20 propose de comparer les valeurs de self-test obtenues à la température de calibration avec celles obtenues à la température actuelle, de calculer un facteur par axe (par exemple `X_STP_ref / X_STP_actuel`), puis de multiplier les nouvelles mesures de l'axe correspondant par ce facteur. Cette opération est à réaliser périodiquement ou après une variation de température choisie.
   **Référence :** HMC5883L, « Scale Factor Temperature Compensation », page 20.

Le self-test est un contrôle/une aide à la compensation de sensibilité ; il ne remplace pas à lui seul une calibration magnétique hard-iron/soft-iron complète. La documentation fournie ne donne pas la procédure complète de cette calibration logicielle.
