# I - Préparation individuelle
#### 1 - Pins I2C

| Signal I²C | Pin microcontrôleur | Pin carte           | Pin du connecteur |
| ---------- | ------------------- | ------------------- | ----------------: |
| SCL        | `PB8` (`I2C1_SCL`)  | `CN5`, signal `D15` |                10 |
| SDA        | `PB9` (`I2C1_SDA`)  | `CN5`, signal `D14` |                 9 |

Source :
UM1724 : Chapitre 6.11, Table 12, p39

#### 2 - Chronogramme
![[Pasted image 20261123083742.png]]

#### 3 - Configuration des broches du microcontrôleur et résistances de pull-up
Le manomètre indique que SCL et SDA requièrent des résistances de pull-up externes et recommande une valeur comprise entre $2,2 kΩ$ et $10 kΩ$.

Source :
HMC5883L : I2C COMMUNICATION PROTOCOL, page 17

Il faut ainsi utiliser une résistance de pull-up différente que celle du microcontrôleur.

Il faut donc configurer le GPIO en mode sortie open-drain avec :

| CNF1 | CNF0 | Mode1 | Mode0 |
| ---- | ---- | ----- | ----- |
| 0    | 1    | 1     | 0     |

UM1724 : Chapitre 9.1, Table 20, p161

Registres a configurer GPIOB : 
UM1724 : Chapitre 9.2.1 et 9.2.2, p171-172

|Registre|Bits à configurer|Valeur|Rôle|
|---|---|---|---|
|`RCC_APB2ENR`|`IOPBEN` (bit 3)|`1`|Active l’horloge de GPIOB|
|`RCC_APB2ENR`|`AFIOEN` (bit 0)|`1`|Active l’horloge de l’AFIO|
|`AFIO_MAPR`|`I2C1_REMAP` (bit 1)|`1`|Déplace I2C1 sur PB8/PB9|
|`GPIOB_CRH`|PB8, bits 3:0|`1111`|PB8 en fonction alternative, drain ouvert, 50 MHz|
|`GPIOB_CRH`|PB9, bits 7:4|`1111`|PB9 en fonction alternative, drain ouvert, 50 MHz|
|`RCC_APB1ENR`|`I2C1EN` (bit 21)|`1`|Active l’horloge du périphérique I2C1|


#### 4 - Adresse I²C du HMC5883L et registres de mesure
L'adresse I2C est : 0011110
HMC5883L : page 17

Chaque axe est fourni sur deux registres de 8 bits. Ce qui conne un mot de $16$ bits en complément à $2$.

| Nom  | Adresse | Contenu |
| ---- | ------: | ------- |
| DXRA |  `0x03` | X MSB   |
| DXRB | `90x04` | X LSB   |
| DZRA |  `0x05` | Z MSB   |
| DZRB |  `0x06` | Z LSB   |
| DYRA |  `0x07` | Y MSB   |
| DYRB |  `0x08` | Y LSB   |

HMC5883L : page 15-16 (page 18 pour les adresses)


#### 5 - Précision de mesure et réglage du gain
Le gain est réglé dans le registre **CRB (`0x01`)**, par les bits `GN2:GN0`. Le tableau Honeywell donne les plages nominales et sensibilités suivantes :

| GN2:GN0 | Valeur à écrire dans CRB | Plage nominale indiquée |       Gain | Pas numérique |
| ------- | -----------------------: | ----------------------: | ---------: | ------------: |
| `000`   |                   `0x00` |                 ±0,88 G | 1370 LSb/G |   0,73 mG/LSb |

HMC5883L : Table 9, page 13


#### 6 - Initialisation et calibration
- Initialisation en mode continu : écriture de CRA, CRB, puis du registre Mode avec `0x00` ;
- Initialisation en mode mesure unique : écriture de CRA et CRB, puis écriture de `0x01` dans le registre Mode à chaque demande de mesure.

La procédure proposée dans la section précédente ci-dessus reprend le mode continu, en remplaçant la valeur CRB `0xA0` de l'exemple par `0x00` pour obtenir la sensibilité maximale du tableau de gain.

HMC5883L :  page 18 

# II - Acquisition simple
#### 4.
La configuration s'est faire automatiquement
User manual HAL : Chapter 7.2.2

