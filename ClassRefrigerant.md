<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# Class: Refrigerant

## Introduction 

Cette objet représente l'object : fluide frigorigène, qui est défini par, un
  * Nom du gaz
  * P: Pression correspond à la "Pression Absolue"
  * T: Température
  * H: L'Enthalpie  

Cette classe est construite autour d'une interface qui contient toutes les méthodes que doit respecter la classe réfrigérant.  
Cette approche permet d'évoluer vers une autre approche de traitement tout en gardant le lien aux méthodes obligatoires
La classe réfrigérant se base sur les classes liées à la Courbe de Saturation, Courbe Isotherme, Isobare.
  * PSat
  * TSat
  * HSat
  * SatCurve
  * IsoTherm
  * IsoBarir

## Méthodes 

### Isobar

La fonction: get..Isobaric suit l'isobar en fonction de l'enthalpie  

* getIsobaricP(P, H)		--> Retourne la Pression sur l'Isobar en fonction de H *(En fait toujours P !)*
* getIsobaricT(P,H)         --> Retourne la Température de l'Isobar en fonction de H
* getIsobaricState(P, H)	--> Retourne l'état sur l'Isobar en fonction de H 
   * soit : Liquid , Liquid + Gas , Gas 

### IsoTherm

#### getPIsotherm

La fonction: get..Isotherm suit l'isotherme en fonction de l'enthalpie  

* getHIsotherm(H,T)     --> renvoie l'enthalpie en fonction de H en suivant l'isotherme de T
* getPIsotherm(H,T)     --> renvoie la pression en fonction de H en suivant l'isotherme de T
* getPIsotherm(H,T,P)   --> renvoie la pression en fonction de H en suivant l'isotherme de T
                            dans le cas ou H < HSatliquide, la valeur de P prendra P !

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm05.png)  

Cette fonction pour **H> HSatGaz** est de la forme

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm01.png)  

Pour une question de simplification, nous pendrons n = ISOTHERM_POWER (2,3,4) et nous déterminerons c en fonction des caractéristiques du gaz !

```txt
     fct =  -( 1/c * (H-Ha) )^4 + Pa;  
    avec
        c = fct(Pa,Ha,P0,H0)
        Pa et Ha : fct(Tisoth = température de l'Isotherme)
        P0 = référence généralement pris à 0,5 bar 
        H0 = fct(T) abscisse 
```     

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm06.png)  

```txt
     c =  (H0-Ha)/ (Pa-P0 )^(1/4);  
    avec
        Pa et Ha : fct(Tiosth = température de l'Isotherme)
        P0, H0 seront déduit des valeurs lus dans le tableau contenant les caractéristiques du Gaz (fichier texte)
```     
Principe de Calcul de P0 et H0;
![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm07.png)  

```txt
    H0(T) = H0_Delta * (T-T0_Ref)/T0_Delta + H0_Ref
```     
C'est information seront récupérées dans le fichier .txt de référence au Gaz !

	#   IsoTherm_P0_Ref
	#   IsoTherm_T0_Ref
	#   IsoTherm_T0_Delta
	#   IsoTherm_H0_Ref
	#   IsoTherm_H0_Delta

#### getHGasInterIsobarIsotherm

Intersection entre l'isotherme avec l'isobar 

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm02.png)  

* getHGasInterIsobarIsotherm(PRef,T)    --> c'est l'intersection entre l'isotherme avec l'isobar 

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm03.png)  

La solution de l'équation **PIsotherm(H) = PRef** étant

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Funct_Isotherm04.png)  

```txt
    H = c * (Pa-PRef)^(1/n) + Ha

```     

* getTGasInterIsobarIsotherm(PRef,H)    --> c'est l'intersection entre l'isotherme avec l'isobar 

Pour cette fonction, il n'est pas possible de déduire la Température, car PA(T), TA(T), H0(T) dépendent déjà de la température.
La seule solution, et de procéder par approximation, en fonction de getHGasInterIsobarIsotherm(PRef,T) 
Nous allons balayer les températures de TA à Tmax par pas de 0,5 et trouver la température la plus proche correspondant à H courant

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

* getT_SatCurve_FromH(H,P)    --> Retourne la température à partir de l'Enthalpie
* getP_SatCurve_FromH(H,P)    --> Retourne la pression à partir de l'Enthalpie


### Fichier Texte de la courbe de saturation:

#### Entête

La format du fichier texte, *(donnant la caractéristique du Gaz)*, doit débuté comme suit:

	# Fields: 
	#	Name:
	#	Unity P:kPa or bar  
	#   IsoTherm_P0_Ref
	#   IsoTherm_T0_Ref
	#   IsoTherm_T0_Delta
	#   IsoTherm_H0_Ref
	#   IsoTherm_H0_Delta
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

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>
