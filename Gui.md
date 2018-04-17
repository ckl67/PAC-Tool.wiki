<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>

# GUI

Nous donnons ici la démarche pour créer l'Interface utilisateur

# Elements graphiques 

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

Attention les coordonnées sont les coordonnées réelles, c'est à dire la valeur de H,P,T et non les coordonnées x,y en entier !

## EnthalpyElDraw

EnthalpyElDraw correspond à l'objet à dessiner sur la figure enthalpie.   

Pour limiter le choix, nous définissons une classe d'énumération EloEnthalpyElDraw  

L'intérêt de cet objet est de rassembler sous un même objet toutes les caractéristiques de l'élément à dessiner.  

L'objet EnthalpyElDraw est défini par
  * enthElDrawObject            --> Élément à dessiner à choisir parmi EnthalpyElDraw
  * list<ElDraw>                --> L'élément à dessiner, peut être constituer de plusieurs éléments de base : ElDraw
  * movable                     --> Est-ce que l'élément est déplaçable
  * visible                     --> Est-ce que l'élément est visible
  * textDisplay                 --> Texte à afficher
  * textDisplayPositionAbove    --> Texte à afficher au dessus de l'élément 

C'est aussi ici que nous faisons le relationnel entre 
* Le nom de l'élément à dessiner : "enthElDrawObject" choisi parmi la liste "EloEnthalpyElDraw" (P1,P2,P3,...)
et
* Les points de mesures qui sont nécessaires pour déterminer l'élément à dessiner

```txt
Exemple:
Pour l'élément à dessiner: enthElDrawObject = "P1"
nous utilisons l'élément de mesure indexé: EloMeasurePoint.P1.id() 
cad : lMeasurePoints.get(EloMeasurePoint.P1.id());
```

La méthode: getEloMeasurePoint(enthElDrawObject) permet de retourner l'index des points de l'énumération
* EloMeasurePoint 
pour l'élément à dessiner choisi parmi: 
* EloEnthalpyElDraw



## Liste d'EnthalpyElDraw

EnthalpyElDraw défini ***"un"*** seul objet à dessiner au niveau du diagramme Enthalpique
Nous définissions une liste d'objets à dessiner.

# Conception du composant graphique
 
## JPanel

Le composant graphique sera créé par héritage de la classe Swing JPanel.  
La méthode de base pour créer un composant graphique est de s'appuyer sur celui qui s'en rapproche le plus dans la bibliothèque de composants Swing, et de surcharger sa méthode paintComponent().  
L'interaction avec la souris est ajoutée au composant JPanel en ajoutant des listeners: MouseListener, MouseWheelListener et MouseMotionListener

## Conversion coordonnées réelles - coordonnées locales

Toute la conversion est détaillée dans le fichier [Power Point](https://raw.githubusercontent.com/ckl67/PAC-Tool/master/blob/img/GUI/conversion.pptx)  

### Choix d'implémentation

La méthode paintComponent permet une facilité de faire des translations et rotations.  

```java
    g2.translate(getWidth()/2,getHeight()/2);
	g2.scale(zoomx, -zoomy);
```
	
Ces opérations permettent de passer du repère absolu (H,P) au repère relatif (x,y), et donc de travailler directement avec les valeurs H et P sans se soucier des conversions.  
Nous n'utiliserons pas cette méthode pour plusieurs raisons
  * affichage de texte directement en coordonnées (x,y)
  * conversion de (x,y) <--> (H,P) mieux maîtrisée
  * surcharge de conversion liée au transformation affine 
  * P suit un progression en Log, 

En d'autres termes, nous évitons les artefacts qui risquent de complexifier et ralentir l'affichage comme par exemple. 

```java
    Font fontReal = font.deriveFont(AffineTransform.getScaleInstance(1/zoomx, -1/zoomy));
```

### Conversion

Nous travaillons donc directement avec les positions (x,y) = entier
La fonction première de la classe EnthalpyPanel est d'afficher à l'écran 
  * la courbe d'Enthalpie, 
  * les points de mesures, 
  * les repères mesurés.

Pour cela, il est nécessaire de faire une conversion entre les coordonnées réelles  (H,P), vers les coordonnées de la zone d'affichage sur l'écran (ou « locales ») (x,y) , et réciproquement.  
Il faut aussi noter que tout déplacement de la courbe (offset) et zoom, va faire appel à la méthode paintComponent(), et donc de redessiner complètement la figure.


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

<p align="center">
  <a href="https://github.com/ckl67/PAC-Tool/wiki">Sommaire</a> 
</p>