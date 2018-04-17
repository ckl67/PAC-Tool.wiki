<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# Introduction

Le "Point de mesure" **P(.)** représente la mesure effectuée par l'opérateur.  
Dans l'idéal, il devrait être possible de mesurer toutes les caractéristiques de ce point de mesure.  
A savoir: Pression, Température, viscosité, Vitesse, Enthalpie,.. or malheureusement cela n'est pas possible.  
Nous utiliserons donc des astuces pour arriver à notre fin, à savoir, utiliser les mesures des autres points, pour déterminer les caractéristiques qui ne peuvent pas être mesurées.

```text
    Par exemple:
    la température de Pi, peut être liée à la pression de Pj, et l'Enthalpie de Pk` 
```
Nous définissons ce point de Mesure à travers la classe *(objet)* 
* MeasurePoint

# Classe : MeasurePoint

L'objet "MeasurePoint" représente un point de mesure, est et défini par

* Le "Nom" du point de mesure P(.):     --> à choisir dans l'énumération: "EloMeasurePoint"
* La valeur mesurée par l'opérateur     --> en Double
* Le status de Sélection:               --> Fait référence à la figure de sélection *(voir si dessous)* et permet de savoir si le Point a été sélectionné ou non. Cela permet de savoir si pour la détermination des caractéristiques des autres points, ce point peut être considéré. *("Sélectionner veut aussi dire qu'un valeur a été entrée")* 
    * non sélectionné 
    * sélectionné
* Pression       --> Pression du fluide, Cette pression peut être différente de P0 ou PK
* Température    --> Température
* Enthalpie      --> Déterminer en fonction de la caractéristique du Gaz

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints01.png)

***Attention: Il ne faut pas confondre les points de mesure, avec les Pressions P0 et PH ***
**Dans le code, on utilisera PR0 et PRK, pour PRession ou Pression Référence **

# Enumérations

Afin de limiter et définir explicitement les points de mesures, nous allons définir une énumération.  
Toutes les énumérations utilisées par la Classe: **"MeasurePoint"** commenceront par le préfixe : Elo == Enumeration List of Object.  
Dans les méthodes, nous utiliserons le terme "objet" pour récupérer une information dans une liste d'énumération

```java
	public EloMeasurePoint getMPObject() {
```

## EloMeasurePoint

L'énumération des Points de Mesures est basée sur les différents points de mesure

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints01.png)

* P1 --> Température du gaz BP après surchauffe interne et avant compression
* P2 --> Température du gaz HP en fin de compression *(Cloche du compresseur)*
* P3 --> Pression du début de condensation *(Mesure HP Manifod)*
* P4 --> Pression de fin de condensation *(Mesure HP Manifod)*
* P5 --> Température du gaz HP après sous refroidissement
* P6 --> Température sortie Détendeur - Capillaire
* P7 --> Pression évaporation *(Mesure BP Manifold)*
* P8 --> Température du gaz après surchauffe externe
* P9 --> Température de **Départ** du <u>Circuit de Distribution</u> de Chaleur
* P10 --> Température de **Retour** du <u>Circuit de Distribution</u> de Chaleur
* P11 --> Température de **Départ** du <u>Circuit Source</u> de Chaleur 
* P12 --> Température de **Retour** du <u>Circuit Source</u> de Chaleur 

Elle est définie par un certain nombre de paramètres définis à travers :

```java
	private int xm;                             --> Coordonnée x du point P(i) dans l'image ci-dessus,  
	private int ym;                             --> Coordonnée y du point P(i) Dans l'image ci-dessus
	private TMeasurePoint definition;           --> Traduction de la définition du point de mesure 
	private String typeMeasure;                 --> Type de mesure Température, Pression
	private String unity;                       --> Unité du point de mesure
	private String group;                       --> Groupe de mesure
```
## EloMeasurePointSelection

Fait référence à la figure de sélection (voir si dessous ) savoir si le Point a été: 

    * non sélectionné 
    * sélectionné


## TMeasureObject

*(Exception à la règle par rapport au préfixe, ici nous utilisons "T" pour "Translation" )*
Afin d'ouvrir le programme "PAC-Tool" à d'autres langues, la traduction ainsi que la description de tous ces points de Mesures, est faite dans le Package **"translation"**, à travers une énumération *(Liste valeur possible pour la traduction)*

# Methodes

## Astuces PR0 et PRK
Petite astuce.
Pour récupérer un point de mesure à partir de la liste nous utilisons l'index de l'énumération
```java
     // Exemple pour le point de mesure P1
        MeasurePoint mp1 = lMeasurePoints.get(EloMeasurePoint.P1.id());
```

Pour rester dans la même optique, pour récupérer le point de mesure PR0 ou PRK, nous utilisons un index fabriqué qui est _PR0id ou _PRKid
```java
     // Exemple pour le point de mesure PR0
        MeasurePoint mpPR0 = lMeasurePoints.get(EloMeasurePoint._PR0id);
```

## Méthode

* getMP_P0PK ( List<MeasurePoint> lMeasurePoints) : Renvoie PR0 ou PRK en fonction de n'importe quel point !
   * Les informations seront lues à partir du groupe d'EloMeasurePoint
     Exemple:   
     P1 appartient à GROUP_BP  
     Donc la fonction retournera PR0, mais seulement si PR0 a été calculé  
     sinon -1;


La méthode la plus importante consiste à déterminer les caractéristiques du point de mesure, ce qui va influencer le calcul du COP.  
On peut considérer que c'est la méthode de PAC-TOOL la plus importante !

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints01.png)

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints02.jpg)

[Principe sur le diagramme Enthalpique](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/ThermodynamicTeaching/Ressource-Le-Diagramme-Enthalpique.pdf)

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>
