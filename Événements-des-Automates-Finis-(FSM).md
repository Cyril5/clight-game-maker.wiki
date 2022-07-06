Vous pouvez utiliser les Automates fini (Finite State Machine ou encore FSM) comme simple script.
Egalement ils permettent d'executer des instructions tans que ce dernier est actif.

Vous pourrez retrouver tous ces évenements dans la rubrique FSM de la boite à outils de blocks.

Evènements:
* **_ " (start) Quand le jeu commence"_** : Toutes les instructions de ce block seront exécuté au moment du démarrage du jeu.
* _** " (init) A l'initialisation"**_ : est appelé avant que le jeu commence, un peu comme un équivalent de [MonoBehaviour.Awake](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Awake.html) du moteur Unity.
* _** " (update)Toujours"**_ : C'est la boucle de votre Automate Fini, elle est exécuté à chaques frames tant que ce dernier est activé.

