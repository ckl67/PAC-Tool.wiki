# PAC-TOOL


## Icones

[Icones ](http://icones.pro/avance-parametres-avances-reglages-configuration-image-png.html)

## Log

Le niveau de journalisation doit être configuré dans le fichier: /pac-tool/src/log4j2.xml
### Régle 

``` Java
logger.error("(getTSatFromHLiquid):: Out of range ");
```
### Configuration des Logger 
Un LoggerConfig est configuré à l'aide de l'élément logger.
L'élément logger doit avoir un attribut de nom spécifié, aura généralement un attribut de niveau spécifié
et peut également avoir un attribut d'additivité spécifié.
Le niveau peut être configuré avec TRACE, DEBUG, INFO, WARN, ERROR, FATAL, ALL ou OFF.
L'attribut additivity peut avoir une valeur true ou false. Si l'attribut est omis
la valeur par défaut de false sera utilisée.

Chaque configuration doit avoir un enregistreur racine.

### Configuration des Appender
Un appender est configuré soit en utilisant le nom du plugin appender spécifique ou avec un élément appender et le type
attibute contenant le nom du plugin appender. En outre, chaque appender doit avoir un attribut de nom spécifié avec
une valeur unique dans l'ensemble des appenders. Le nom sera utilisé par les enregistreurs pour référencer l'appender
comme décrit dans la section précédente.

````
Éviter
e.printStackTrace ();
Remplacer
logger.error ("Ops!", e);
````

### Ddynamic Logger
Nous utilisons seulement un enregistreur dynamique !!
Lire [Log4jInit.java](http://stackoverflow.com/questions/34904304/how-to-properly-create-a-rollingfileappender-with-appendercomponentbuilder-in-lo)
