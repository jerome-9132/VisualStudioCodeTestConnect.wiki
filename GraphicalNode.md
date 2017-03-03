## Classe Abstraite GraphicalNode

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

##### &ensp;&ensp; Méthodes héritées:  

