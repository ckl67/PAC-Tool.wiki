<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# Introduction

Le Résultat de mesure, une combinaison mathématique des différents points de mesure 
Il est défini par l'object (1 seul)
* MeasureResult

# Classe : MeasureResult

L'objet "MeasureResult" représente un point de mesure, est et défini par

* Le "Nom" du résultat de mesure :     --> à choisir dans l'énumération: "EloMeasureResult"
* La valeur Calculée                   --> en Double

# Métodes

```java
	public MeasureResult (EloMeasureResult vmRObject, List<MeasurePoint> vmeasurePointL, Pac vPac) {
```

Cette méthode va mettre à jour le résultat d'une mesure, en fonction des mesures effectuées

```java
    MeasureResult mrT2_T1 = new MeasureResult(T2_T1,lMeasurePoints,pac);
	double vmrT2_T1 =  mrT2_T1.getValue();
```

# Enumérations

Afin de limiter et définir explicitement les Résultats de mesures, nous allons définir une énumération.  
Toutes les énumérations utilisées par la Classe: **"MeasureResult"** commenceront par le préfixe : Elo == Enumeration List of Object.  
Dans les méthodes, nous utiliserons le terme "objet" pour récupérer une information dans une liste d'énumération

```java
	public EloMeasureResult getMRObject() {
```

## EloMeasureResult

L'énumération des Points de Mesures est basée sur les différents points de mesure

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/MeasurePoints01.png)

* T1-T8 --> Surchauffe Interne (Données Compresseur)
* T2-T1 --> Compression
* T3-T2 --> Désurchauffe
* T3=T4 --> Point de saturation au niveau de la condensation
* T4-T5 --> Sous Refroidissement
* T5-T6 --> Détente
* T7    --> Point de Saturation Evaporation
* T8-T7 --> Surchauffe
* H2-H1 --> Travail du Compresseur H2-H1
* H2-H5 --> Puissance Calorifique
* COP COLD   --> COP froid
* COP HOT   --> COP CHaud
* COP   --> COP
* 


## TMeasureObject

*(Exception à la règle par rapport au préfixe, ici nous utilisons "T" pour "Translation" )*
Afin d'ouvrir le programme "PAC-Tool" à d'autres langues, la traduction ainsi que la description de tous ces points de Mesures, est faite dans le Package **"translation"**, à travers une énumération *(Liste valeur possible pour la traduction)*

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>
