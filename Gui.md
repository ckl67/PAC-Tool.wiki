# GUI

Nous donnons la démarche pour créer l'Interface utilisateur

# Panel Draw 

## ElDraw

ElDraw correspond à l'objet basique à dessiner.  
Cet objet sera dessiné dans le panel:  
** Cet objet est nécessaire, car dans le cas de ligne horizontal ou vertical, les coordonnées "min" et "max" seront déterminées au niveau du panel.**  

Pour limiter le choix, nous définissons une classe d'énumération: EloElDraw, qui peut être:  
  * un point, 
  * une ligne horizontal, 
  * une ligne verticale,
  * une ligne continue, 
  * une ligne pointillée,
  * ...

L'objet ElDraw est défini par  
  * Le type d'objet à dessiner, choisi parmi : EloElDraw
  * La couleur
  * Les coordonnées

## EnthalpyElDraw

EnthalpyElDraw correspond à l'objet à dessiner sur la figure enthalpie.   

Pour limiter le choix, nous définissons une classe d'énumération EloEnthalpyElDraw  

L'intérêt de cet objet est de rassembler sous un même objet toutes les caractéristiques de l'élément à dessiner.  
Attention, nous faisons ici que de préparer l'objet à dessiner  
Au niveau du panel, une fonction qui sera appeler en boucle décortiquera toutes ces informations, et appeler  

```java
g2.draw
```

L'objet EnthalpyElDraw est défini par
  * enthElDrawObject            --> Élément à dessiner à choisir parmi EnthalpyElDraw
  * list<ElDraw>                --> L'élément à dessiner peut être constituer de plusieurs éléments de base : ElDraw
  * movable                     --> Est-ce que l'élément est déplaçable
  * textDisplay                 --> Texte à afficher
  * textDisplayPositionAbove    --> Texte à afficher au dessus de l'élément 


## Liste d'EnthalpyElDraw

EnthalpyElDraw défini ***"un"*** seul objet à dessiner au niveau du diagramme Enthalpique
Nous définissions une liste d'objets à dessiner.

# Autres

## GUI About
La génération du fichier .html se fera avec 
Attention lors du développement, .HTML doit être en utf8
Par contre, il est important que le content soit en : "text/html"

```html
<meta http-equiv="content-type" content="text/html">
```
Sinon cela ne marche pas

D'autres part, il est important de rafraîchir le projet sous éclipse, afin que les modifications apportés au fichier .htlm soit bien pris en compte au niveau du test !