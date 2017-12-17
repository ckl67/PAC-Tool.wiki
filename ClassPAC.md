## La Classe PAC

Aperçu des différents éléments 

![PAC](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/pac-class-01.png)

Cet oject représente tous les éléments de la PAC:

* Evaporator --> Evaporateur
* Condenser --> Condensateur
* Circulator --> Circulateur 
* Compressor --> Compresseur
* Dehydrator --> Déshydrateur
* ExpansionValve --> Valve d'expansion
* HeatSrcDistrCircuit --> Circuit de Captage (Sol Extérieur) et distribution (Maison)

Fluides
* HeatTransferFluid --> Fluide Caloporteur de Captage et de distribution
* [[Réfrigérant|ClassRefrigerant]] -> Gar R22 ou R704 ou autre 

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
