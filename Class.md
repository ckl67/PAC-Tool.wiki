# Aide Mémoire

## Variable final
La variable ne peut plus être modifiée après son initialisation, et doit obligatoirement être initialisée une fois (et une seule fois).
Utile pour déclarer un Constante

	private final int id_Density_Liquid = 3;


## Variable static
Les variables d'instance sont des variables propres à un objet. 
Il est possible de définir une variable de classe qui est partagée entre toutes les instances d'une même classe : **elle n'existe donc qu'une seule fois en mémoire.** 
Une telle variable permet de stocker **une constante** ou **une valeur modifiée tour à tour** par 
les instances de la classe. 
Elle se définit avec le mot clé static.
En plus elle est accessible à travers <classe>.var

	public class PhysicalConstants {
	    public static final double AVOGADROS_NUMBER   = 6.02214199e23;
	}
	...
	double a = PhysicalConstants.AVOGADROS_NUMBER
   
    

# Les Classes 

## Principe

Les différentes classes sont testées dans le package testing.pac  
Chaque classe peut être logger à travers LogManager.getLogger  
La configuration se faisant à travers : log4j2.xml

## PAC

Aperçu des différents éléments 

![Help Builder Web Site](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/pac-01.png)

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

