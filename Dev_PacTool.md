# Logging

## Introduction

Le logging consiste à ajouter des traitements dans les applications pour permettre l'émission et le stockage de messages suite à des événements.  
Pour se faire nous utilisons : Log4j du groupe Apache Jakarta qui est sûrement l'API la plus répandue et la plus populaire.

## Niveau Log4j

Log4j définit plusieurs niveaux de gravité en standard et possédant un ordre hiérarchique :

* TRACE : correspond à des messages de traces d'exécution
* DEBUG : correspond à des messages de débogage
* INFO : correspond à des messages d'information
* WARN : correspond à des messages d'avertissement
* ERROR : correspond à des messages d'erreur
* FATAL : correspond à des messages liés à un arrêt imprévu de l'application