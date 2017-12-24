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

```java
	public class PhysicalConstants {
	    public static final double AVOGADROS_NUMBER   = 6.02214199e23;
	}
	...
	double a = PhysicalConstants.AVOGADROS_NUMBER
```
    


