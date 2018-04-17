<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# Java

Quelques références de litérature pour une Introduction au Java

* [Java User Guide ](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Java_Books/JavaUserGuide.pdf)
* [Thinking in Java ](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/Java_Books/ThinkingInJava.pdf)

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

## List

List est une interface. ArrayList est une classe qui implémente l'interface List.
Il faut mieux toujours utiliser des objets de types List à la place de ArrayList 
Cela permet de passer très facilement de ArrayList à LinkedList ou à une autre implémentation.

Même remarque pour Map vs HashMap, Queue vs LinkedList, InputStream vs une de ses sous-classes, etc. 
Quand on peut se limiter au dénominateur commun, c'est toujours mieux.

# .jar est créé par Eclipse
Un fichier JAR (Java archive) est un fichier ZIP utilisé pour distribuer un ensemble de classes Java. 
Ce format est utilisé pour stocker les définitions des classes, ainsi que des métadonnées, constituant l'ensemble d'un programme.
Attention à la notion de ressource.
 A resource in a jar file is not a File, so you can't treat it as one.

Un jar a besoin d'une JVM
Trouvé à travers les variables d'environnement de Windows
Attention par contre, le fichier .jar à besoin du répertoire ressources, qui dans le programme java a été spécifié en relative
		this.fileNameTP = "./ressources/R22/P2T_R22.txt";

		
# Launch4j
Launch4j est un logiciel qui permet de créer des lanceurs .exe pour vos applications Java.
Il va permettre de dire à .java ou se trouve le jre.
Mais comme pour le .jar il faut spécifier les répertoires
\jrex86
\jrex64
\ressources
\log
PAC-Toolx64.exe
PAC-Toolx86exe

# Installation 
Nous allons en fait utiliser inno pour packager tout cela de telle sorte qu'au final, on se retrouve avec executable qui
va installer tous les répertoires

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>
