# Class: Refrigerant

## Introduction 

Cette objet représente l'object : fluide frigorigène, qui est défini par, un
  * Nom du gaz
  * P: Pression correspond à la "Pression Absolue"
  * T: Température
  * H: L'Enthalpie
*Ainsi que définit les caractéristiques retenues pour la modélisation de la courbe Isotherme*
  * isothermCoef
  * isothemrExp
  

Cette classe se base sur les classes liées à la Courbe de Saturation
  * PSat
  * TSat
  * HSat
  * SatCurve

## Méthodes 

### Isobar

* getIsobaricP(P, H)		--> Retourne Pression sur l'Isobar
* getIsobaricState(P, H)	--> Retourne l'état sur l'Isobar

### IsoTherm

La fonction *(courbe)* Isotherme suit l'isotherme, et va renvoyer la pression en fonction de l'enthalpie  
Cette fonction est de la forme

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm01.png)  

```txt
     PIsotherm(H)=  -( (H-Ha)/c )^n + Pa;  
    avec
        c = coefIsotherm
        n = expIsotherm
```     
![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm02.png)  

* getP_IsothermFromH == PIsotherm(H)    --> renvoie la pression en fonction de H en suivant l'isotherme
* getHGasInterIsobarIsotherm(PRef,T)    --> c'est l'intersection entre l'isotherme avec l'isobar 

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm03.png)  

La solution de l'équation **PIsotherm(H) = PRef** étant

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm04.png)  

```txt
    H = c * (Pa-PRef)^(1/n) + Ha

```     

# Class: liées à la Courbe de Saturation

## PSat 
PSat : Object "Pression de la courbe de saturation"

Et définit par 2 points
  * Pression Gaz
  * Pression Liquide

## TSat 
TSat : Object "Température de la courbe de saturation"

Et définit par 2 points
  * Température Gaz
  * Température Liquide

## HSat 
HSat : Object "Enthalpie de la courbe de saturation"

Et définit par 2 points
  * Enthalpie Gaz
  * Enthalpie Liquide

## SatCurve 

### Introduction

SatCurve: Objet "Courbe de saturation"
Cette courbe de saturation est lue à partir d'un fichier .txt

### Méthodes principale

#### Points de saturation

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/SatCurve-01.png)  

* loadRfgGasSaturationData(String fileNameGas) --> Charge les caractéristiques du Gaz à partir d'un fichier texte
* getPSatFromT(T) 		    --> Retourne à partir de la température les 2 points de saturations de Pression 
* getTSatFromP(P) 		    --> Retourne à partir de la pression les 2 points de saturations de Température
* getHSatFromT(T) 		    --> Retourne  à partir de la température les 2 points de saturations d'Enthalpie
* getHSatFromP(P) 		    --> Retourne  à partir de la pression les 2 points de saturations d'Enthalpie

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/SatCurve-02.png)  

* getTSatLiquidFromH(H)    --> Retourne la température à partir de l'Enthalpie


### Fichier Texte de la courbe de saturation:

#### Entête

La format du fichier texte, *(donnant la caractéristique du Gaz)*, doit débuté comme suit:

	# Fields: 
	#	Name:
	#	Unity P:kPa or bar  
	#	--> Must be present !!!
	# Saturation Table
	# http:....
	# Temp.   Press       Press     Density  Density          Enthalpy           Entropy  Entropy
	#  °C      kPa         kPa       kg/m3    kg/m3     kJ/kg   kJ/kg  kJ/kg    kJ/kg K  kJ/kg K
	#        liquid        gas      liquid     gas      Liquid  latent  gas      liquid    gas

#### Création du fichier à partir de .pdf

Règle à respecter lors le la création du fichier .txt
Le principe consiste à récupérer les caractéristiques en .pdf des gaz, puis de convertir les données en fichier Excel

Pour découper fichier .pdf, afin de ne garder que la partie intéressante : http://www.pdfsam.org/

Conversion .pdf en excel : http://pdftoxls.com/ 

#### UTF8

Il faut faire attention de sauvegarder en encodage "UTF-8", et NON en encodage "UTF-8-BOM", BOM (Byte Order Mark), se place en début du fichier à travers les caractères: "ï»¿"

Pour info: *Java assumes the UTF8 don't have a BOM so if the BOM is present it won't be discarded and it will be seen as data.please remove it by enconding in UTF8 wihout BOM*

Signe **(moins) - **:
Lors de la copie, dans beaucoup de cas, le signe - (moins) est remplacé par le signe – *(caractères spécifiques â€“ = x96)*
Il suffit de repasser en mode "ANSI" et de remplacer (– *(qui est un peu plus long en ANSI)*) en (-) puis de revenir en mode "UTF-8"  