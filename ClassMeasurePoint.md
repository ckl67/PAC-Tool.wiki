# Introduction

Le "Point de mesure" **P(.)** représente la mesure effectuée par l'opérateur.  
Dans l'idéal, il devrait être possible de mesurer toutes les caractéristiques de ce point de mesure.  
A savoir: Pression, Température, viscosité, Vitesse, Enthalpie,.. or malheureusement cela n'est pas possible.  
Nous utiliserons donc des astuces pour arriver à notre fin, à savoir, utiliser les mesures des autres points, pour déterminer les caractéristiques qui ne peuvent pas être mesurées.

```text
    Par exemple:
    la température de P5, peut être liée à la pression de P2, et l'Enthalpie de H3` 
```
Nous définissons ce point de Mesure défini par la classe *(objet)* 
* MeasurePoint

La méthode la plus importante sera celle qui affectera une nouvelle valeur, cette valeur pouvant influer tous les autres points de mesures.   

# Classe : MeasurePoint

L'objet "MeasurePoint" représente un point de mesure, est et défini par

* Le "Nom" du point de mesure P(.):     --> à choisir dans l'énumération: "EloMeasurePoint"
* La valeur mesurée par l'opérateur     --> en Double
* Le Satus de Sélection:                --> Si le Point à été sélectionné: manuellement, calculé, déplacé, complété... 
* la conversion de la valeur mesurée en
   * Pression       --> Cette pression peut être différente de P0 ou PK
   * Température    --> 
   * Enthalpie      --> Détermier en fonction de la caractéristique du Gaz
   * P0PK: Indique la pression P0 ou PK    
   * ...

# Enumérations

Afin de limiter et définir explicitement les points de mesures, nous allons définir une énumération.  
Toutes les énumérations utilisées par la Classe: **"MeasurePoint"** commenceront par le préfixe : Elo == Enumeration List of Object.  
Dans les méthodes, nous utiliserons le terme "objet" pour récupérer une information dans une liste d'énumération

```java
	public EloMeasurePoint getMPObject() {
```

## EloMeasurePoint

L'énumération des Points de Mesures est basée sur les différents points de mesure

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints.png)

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

## TMeasureObject

*(Exception à la règle par rapport au préfixe, ici nous utilisons "T" pour "Translation" )*
Afin d'ouvrir le programme "PAC-Tool" à d'autres langues, la traduction ainsi que la description de tous ces points de Mesures, est faite dans le Package **"translation"**, à travers une énumération *(Liste valeur possible pour la traduction)*

# Methode

La méthode la plus importante consiste à déterminer les caractéristiques du point de mesure, ce qui va influencer le calcul du COP.  
On peut considérer que la méthode de PAC-TOOL la plus importante est celle-ci !

[Diagramme ](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/ThermodynamicTeaching/Ressource-Le-Diagramme-Enthalpique.pdf)

