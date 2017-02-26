## Classe (Abstraite) GraphicalNode
Classes Héritées:  
   &ensp;&ensp;&ensp;**Editor.AllNodes.GraphicalNode**

Interface implémentées:

***

### Attributs: 
##### &ensp;&ensp; Attributs directs:
|                 attribut                |          description                                    |
| --------------------------------------- | ------------------------------------------------------- |
| (_GraphicalNode_) parentInstance | Référence vers le noeud parent de ce noeud dans l'arbre du document pseudocode. |
| (_String_) elementClassName      | _(À réfléchir)_ Nom du type de noeud - Déterminé par la classe qui implémentera GraphicalNode. |

* parentInstance &ensp; (_GraphicalNode_)  
    &ensp;Référence vers le noeud parent de ce noeud dans l'arbre du document pseudocode. 
* elementClassName &ensp; (_String_)  
    &ensp;_(À réfléchir)_ Nom du type de noeud - Déterminé par la classe qui implémentera GraphicalNode.

##### &ensp;&ensp; Attributs hérités:


### Constructeur: 
&ensp;&ensp; constructor(&ensp; elementClassName (String) &ensp;)  
&ensp;&ensp; Ce constructeur est exclusivement utilisé par les classes héritant de GraphicalNode. Il n'est pas souhaitable d'instancier GraphicalNode directement (Inutilisable en tant que tel). 


***

***
