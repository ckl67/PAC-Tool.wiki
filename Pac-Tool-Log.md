<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# Détection d'un BUG

Dans le cas ou vous avez découvert un problème, il est important de remonter ce problème à la communauté des développeurs afin de procéder à la correction.  
Rien de bien compliqué à cela

# Reproduire la Problème 

Le plus important, et d'identifier facilement, ou d'arriver à reproduire le problème de façon systématique.
Ensuite de remonter ce problème à travers un ticket.
Un problème peut-être de plusieurs ordre: 
* Comportement du logiciel non conforme
* Fourni un mauvais résultat
* Un problème de syntaxe (orthographe/grammaire)
* ...

Pour remonter un problème procédez comme suit:
* Rendez-vous sur [Issue](https://github.com/ckl67/PAC-Tool/issues)
* Créez un nouvel sujet: "New Issue"
* Donner un titre explicatif
* Au niveau du champ texte
   * Indiquez la version de Pac-Tool **(C'est Important !)**
   * Décrivez le problème que vous avez rencontré. 
   * Selon les cas:
      * Ajoutez des images pour mettre en évidence le problème
      * Ajoutez un fichier Log afin de permettre aux développeurs de comprendre l'origine du Bug. _(L'emplacement du fichier Log se trouve à l'emplacement indiqué dans Pac-Tool Logger)_

# Log 

Méthode à suivre pour lancer des Logs  
![Log](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/logPrinciple01.png)  
Une fois Pac-Tool exécuté:
* Allez sous la partie Log est activer le Logger "File" ou "fichier"
* Laisser le niveau Log à Debbug
* Appliquer la configuration
* Fermer la fenêtre Log
* Exécuter les opérations jusqu'à ce que le problème que vous souhaitez remonter se produise
* Quitter Pac-Tool
* Ajouter le fichier pac-tool.log au ticket

# Ajout Images ou Log

L'ajout de fichier Log, ou images se fait très facilement à travers des glissés - déposés 

Un exemple peut être trouvé: [ici](https://github.com/ckl67/PAC-Tool/issues/3)

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>