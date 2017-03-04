## Introduction

Un document pseudocode est réprésentable sous la forme d'un arbre n-aire.  

&ensp;&ensp;
![An example of pseudocode.](https://github.com/jerome-9132/VisualStudioCodeTestConnect/blob/master/Documentation/Pictures/ExampleOfPseudoCodeTree01.png?raw=true)&ensp;&ensp;&ensp;
![The previous example of Pseudocode displayed as a tree.](https://github.com/jerome-9132/VisualStudioCodeTestConnect/blob/master/Documentation/Pictures/ExampleOfPseudoCodeTree02.png?raw=true)

Chaque noeud de cet arbre possède un parent (sauf la racine).
Il existe deux principales catégories de noeuds ([GraphicalNode](https://github.com/jerome-9132/VisualStudioCodeTestConnect/wiki/GraphicalNode)): 
* les noeuds qui peuvent posséder des enfants : [InclusiveNode](https://github.com/jerome-9132/VisualStudioCodeTestConnect/wiki/InclusiveNode).  
  Toutes les branches de l'arbre ci-dessus ( While(i<10), If(i<5) ) appartiennent à cette catégorie;
* les noeuds qui ne peuvent pas posséder d'enfants : [FlatNode](https://github.com/jerome-9132/VisualStudioCodeTestConnect/wiki/FlatNode).  
  Les feuilles de l'arbre ci-dessus ( Ecrire(i), i<-i+1, Ecrire("plus petit que 5") ) appartiennent à cette catégorie.

