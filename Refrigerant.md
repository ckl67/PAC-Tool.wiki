# Class: Refrigerant

Cette objet représente l'object : fluide frigorigène, qui est défini par, un
  * Nom 
  * P: Pression == Pression Absolue
  * T: Température
  * H: L'Enthalpie

  
Cette classe se base sur les classes liées à la Courbe de Saturation
  * PSat
  * TSat
  * HSat
  * SatCurve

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
SatCurve: Objet "Courbe de saturation"

Qui contient le tableau, ainsi que les différentes méthodes de conversion
  * loadGasSaturationData(String fileNameGas) --> Charge les caractéristiques du Gaz à partir d'un fichier texte
  * getPSatFromT(T) --> Retourne à partir de la température les 2 points de saturations de Pression 
  * getTSatFromP(P) --> Retourne à partir de la pression les 2 points de saturations de Température
  * getHSatFromT(T) --> Retourne  à partir de la température les 2 points de saturations d'Enthalpie
  * getHSatFromP(P) --> Retourne  à partir de la pression les 2 points de saturations d'Enthalpie
  * getIsobarP(P, H)
  
 <img src="https://github.com/ckl67/PAC-Tool/blob/master/blob/img/pac-tool-01.png" width="400" >
 
  
  