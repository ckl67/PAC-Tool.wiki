# PAC-TOOL

## Icones

[Icones ](http://icones.pro/avance-parametres-avances-reglages-configuration-image-png.html)

## Log

Le niveau des "logs", ou journalisation, se configure dans le fichier: /pac-tool/src/log4j2.xml  
Dans ce fichier nous allons uniquement définir les Logs qui font références à la sortie "console"  
Les Logs vers un fichier seront réalisés à travers la programmation, en Java.  
La raison principale, est que cela va nous permettre de définir plus facilement l'endroit ou le fichier Log sera stocké.  
D'autres part, une des premières fonctions consistera à effacer tous les Logs qui vont vers la sortie "console"  
Le logger est basé sur Log4j2.  
La programmation est un peu délicate, et je donne toutes les explications au niveau du code sois
* LoggerWin.java
* JUnitLog.java

### Régle de codage en Java

Afin de pouvoir tracer facilement les BUGs, la règle à appliquer est la suivante.  
Le Logger, fera référence à la fonction dans laquelle nous loguons  
Exemple:  

``` Java
logger.error("(getTSatFromHLiquid):: Out of range ");
```

### Principe

L'approche est la suivante:  
Nous utilisons le fichier .xml, pour configurer le niveau de Log qui sera envoyé à la console.  
Ceci afin de permettre le debug de l'application lors du Développement.
En mode utilisation de Pac-Tool, les Logs ne devront pas être envoyés vers la console mais dans un fichier.  
Pour se faire, nous ne tenons pas compte ***(du moins pas dans un premier temps)*** de la granularité des Logs au niveau des Packages.  
Ce qui signifie, que lors de l'exécution de Pac-Tool, tous les Logs vers la console seront désactivés.  
Puis nous créons au niveau du code Java, un FileAppender()  
Le Logger (root) par défaut ne servira que pour envoyer les logs vers un fichier.  
En d'autres termes 
Pendant la phase de codage nous travaillons uniquement avec: "log4j2.xml"
```xml
	<Loggers>
		<Root level="ALL">
			<AppenderRef ref="Console" level="DEBUG" />
		</Root>

		<Logger name="coolant" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="DEBUG" />
		</Logger>

		<Logger name="gui" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="DEBUG" />
		</Logger>

		<Logger name="mpoints" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="DEBUG" />
		</Logger>

		<Logger name="pac" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="DEBUG" />
		</Logger>

		<Logger name="refrigerant" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="DEBUG" />
		</Logger>

	</Loggers>
```

Pendant l'exécution du programme nous aurons, après modification java.
```xml
	<Loggers>
		<Root level="ALL">
			<AppenderRef ref="Console" level="OFF" />
			<AppenderRef ref="File" level="DEBUG" />
		</Root>
	</Loggers>
```


### Configuration des Appender

Un appender est configuré soit en utilisant le nom du plugin appender "Exemple: Console" spécifique ou avec un élément appender et le type attibute contenant le nom du plugin appender.  
En outre, chaque appender doit avoir un attribut de nom spécifié avec une valeur unique dans l'ensemble des appenders. Le nom sera utilisé par les enregistreurs pour référencer l'appender.

```xml
	<Appenders>
		<Console name="Console" target="SYSTEM_OUT">
			<PatternLayout
				pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n" />
		</Console>
	</Appenders>
```


### Configuration des Logger 

Un Logger est configuré à l'aide de l'élément logger dans le fichier .xml  
L'élément logger doit avoir un attribut de nom spécifié (package) ou éventuelement (package/classe) et un niveau de Log.  
Le niveau peut être choisi entre 
* OFF (most specific, no logging)
* FATAL (most specific, little data)
* ERROR
* WARN
* INFO
* DEBUG
* TRACE (least specific, a lot of data)
* ALL (least specific, all data)

Le niveau TRACE, est vraiment le plus fin, et sera utilisé de façon parcimonieuse  

Attention, le logger fonctionne en hiérarchie.
C'est à dire que dans le cas suivant, en considérant que nous souhaitons logger le package "refrigerant", seul console sera activé avec  le niveau "INFO"

```xml
	<Loggers>

 		<Root level="ALL">
			<AppenderRef ref="Console" level="DEBUG" />
			<AppenderRef ref="File" level="DEBUG" />
		</Root>

		<Logger name="refrigerant" level="ALL" additivity="false">
			<AppenderRef ref="Console" level="INFO" />
		</Logger>
	</Loggers>

```

### Important 1

Au niveau de pac-tool, les Logs seront générés soit sur la base du fichier .xml (c'est le mode console) ou vers un fichier
* Console --> Configuration récupérée à travers fichier .xml
* File  --> Création à partir de la programmation

### Important 2

La partie deuxième importante à retenir est la suivante.

```txt
The approach is quite difficult because we have to consider following structure
		(see below)
		and also that in "LoggerConfig" : 
			Appender and AppenderRefs must be linked !
			loggerConfig.getAppenders() --> Will return the Appenders in "Config". For me this is a BUG

			---"Config"---
					Appenders
							Appender(0)
								Console
							Appender(1)
								File
						LoggerConfigs
							-- LoggerConfig(0) 
							-- LoggerConfig(1)
							-- LoggerConfig(2)

			----"LoggerConfig(n)"----
					- AppenderRefs
						-- AppenderRef(0)
							-- Name Console
							-- Level : DEBUG
					- Appenders
						-- Appender(0)
							-- Name Console
							-- Level : DEBUG
					- Level -- ALL
```

