# Les Classes 

## Principe

Les différentes classes sont testées dans le package testing.pac  
Chaque classe peut être logger à travers LogManager.getLogger  
La configuration se faisant à travers : log4j2.xml

## PAC

Aperçu des différents éléments 
<img src="https://github.com/ckl67/PAC-Tool/blob/master/blob/img/pac-01.png" width="400" >

Cet oject représente tous les éléments de la PAC:

* Evaporator --> Evaporateur
* Condenser --> Condensateur
* Circulator --> Circulateur 
* Compressor --> Compresseur
* Dehydrator --> Déshydrateur
* ExpansionValve --> Valve d'expansion
* HeatSrcDistrCircuit --> Circuit de Captage (Sol Extérieur) et distribution (Maison)

Fluide
* HeatTransferFluid --> Fluide Caloporteur de Captage et de distribution
* Refrigerant -> Gar R22 ou R704 ou autre 

Avec la classe PAC est en fait une classe qui peut êre constituée de plusieurs éléments

	List<Compressor>
	List<Condenser> 
	List<Dehydrator>
	List<ExpansionValve>
	List<Evaporator>
	List<Circulator> 
	List<HeatSrcDistrCircuit> 
	List<Circulator> 
	List<HeatSrcDistrCircuit> 
	List<HeatTransferFluid> 

