## Introduction

Un document pseudocode est réprésentable soit la forme d'un arbre n-aire.  
&ensp;&ensp;
![An example of pseudocode.](https://github.com/jerome-9132/VisualStudioCodeTestConnect/blob/master/Documentation/Pictures/ExampleOfPseudoCodeTree01.png?raw=true)&ensp;&ensp;&ensp;
![The previous example of Pseudocode displayed as a tree.](https://github.com/jerome-9132/VisualStudioCodeTestConnect/blob/master/Documentation/Pictures/ExampleOfPseudoCodeTree02.png?raw=true)

Chaque noeud de cet arbre possède un parent (sauf la racine).
Il existe deux principales catégories de noeuds: 
* les noeuds qui peuvent posséder des enfants : InclusiveNode.  
  Toutes les branches de l'arbre ci-dessus ( While(i<10), If(i<5) ) appartiennent à cette catégorie;
* les noeuds qui ne peuvent pas posséder d'enfants : FlatNode.  
  Les feuilles de l'arbre ci-dessus ( Ecrire(i), i<-i+1, Ecrire("plus petit que 5") ) appartiennent à cette catégorie.


***

## Classe (Abstraite) GraphicalNode

Classes Héritées:  
   &ensp;&ensp;&ensp;**Editor.AllNodes.GraphicalNode**

Interface implémentées:




### Attributs: 
##### &ensp;&ensp; Attributs directs:
|                 attribut                |          description                                    |
| --------------------------------------- | ------------------------------------------------------- |
| (_GraphicalNode_) parentInstance | Référence vers le noeud parent de ce noeud dans l'arbre du document pseudocode. |
| (_String_) elementClassName      | _(À réfléchir)_ Nom du type de noeud - Déterminé par la classe qui implémentera GraphicalNode. |


##### &ensp;&ensp; Attributs hérités:


### Constructeur: 
&ensp;&ensp; **constructor** (&ensp; elementClassName (String) &ensp;)  
&ensp;&ensp; Ce constructeur est exclusivement utilisé par les classes héritant de GraphicalNode.  
&ensp;&ensp; Il n'est pas souhaitable d'instancier la classe GraphicalNode directement, car elle n'est pas utilisable en tant que telle. 


### Méthodes:
##### &ensp;&ensp; Méthodes directs:
|                 méthode                 |          description                                    |
| --------------------------------------- | ------------------------------------------------------- |
| public _GraphicalNode_ getParentNode()  | Retourne le noeud parent du noeud. Si le noeud n'a pas de parent, la valeur "null" sera retournée. |
| public setParentNode( _GtaphicalNode_ parentNode ) | Définit le parent du noeud, remplace l'ancienne valeur si il y en avait déjà une. |
| public _String_ getElementClassName()   | _(À réfléchir)_ Retourne le nom du type de noeud (se référer à l'attribut elementClassName). |
| public _Type_ getSurroundingDiv()       | Retourne la référence jQuery vers la Div principale qui compose le noeud. Dans le document DOM  |