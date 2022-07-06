## Evenements
### **onEnterState** ("Lorsqu'on entre dans l'état").

### **onUpdateState** ("Toujours dans cet état").

### **onExitState** ("Lorsqu'on quitte cet état").

### **_leaveStateChecks** : 
Est appelée avant onUpdateState, teste tous les conditions pour savoir si la FSM peut quitter l'état

**/!\ ATTENTION : Le code est modifié lors d'une création de transition vers un autre état.**
**Vous pouvez seulement modifier les tests de conditions dans les blocks If**
**Ne supprimer pas ce bloc si il est présent

## Variables
**fsm** : (lecture seul) FiniteStateMachine :
_La Machine d'états attaché à cet état_

**gameObject** : (lecture seul) GameObject:
_L' Objet attaché à cet état_