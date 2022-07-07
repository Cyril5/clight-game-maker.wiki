Pour qu'on puisse intéragir avec nos ojets dynamiques de notre scène : nous devons utiliser au moins une FSM sur l'objet.

Une FINITE STATE MACHINE contient un ou plusieurs états mais il peut être que dans un seul à la fois. 

Prenons maintenant cet exemple d'une Machine d'états pour un Zombie qui peut patrouiller,poursuivre ou attaquer le joueur en fonction de la distance.
L'avantage d'une FSM c'est qu'on peut être dans un seul état à la fois et sortir par une seul transition en fonction d'une condition.

![image](https://user-images.githubusercontent.com/73618602/177547655-d9ddfaf8-92e0-456c-b2a6-4685fcbd55b6.png)

Dans l'état "poursuite" notre ennemi compare si la distance avec le joueur est inférieur à 1m afin de pourvoir l'attaquer avec un coup de griffe.
Si la condition est vrai alors notre zombie passera en mode attaque et quittera son état actuel ("Poursuite").
Au moment de la transition vers l'état suivant : le code de l'Etat précédent n'est plus exécuté mais le code de l'état suivant commence ces premières instructions suite à l'appel de l'évenement _**"onStartState() -> Lorsqu'on entre dans l'état"**_.

![image](https://user-images.githubusercontent.com/73618602/177553434-b592cdb6-6877-4477-b903-b50f25471c0b.png)

`this.onEnterState = () => {
  window.alert('Coup de poing !!');
  // Une série d'instructions écrites quand on rajoute des blocks dans l'évenement
}
 `

Ce code stock toutes les instructions qui faudra lancé au moment on entre dans l'état.
Une fois l'appel terminé : notre état boucle sur l'évenement : onUpdateState() -> "Toujours dans l'état" : Tant qu'on ne quitte pas l'état actuel.
Cette boucle est exécuté plusieurs fois par secondes comme la boucle update() de notre FSM.

Notez que vous êtes pas obligé de créer un état pour boucler sur des actions : vous pouvez le faire directement sur le block "Toujours" du FSM en lui même. [Lisez cet article pour en savoir plus](https://github.com/Cyril5/clight-game-maker/wiki/%C3%89v%C3%A9nements-des-Automates-Finis-(FSM))

Justement dans notre schéma du début nous testons dans chaques états si l'ennemi à encore de la vie avant de transiter vers l'état **"Mourir"**.
Nous pouvons éviter cette répétition en comparant la vie de notre zombie dans la boucle **"Toujours"** du FSM.

## Quitter un état vers un autre
Pour sortir de son état actuel pour aller vers un autre il vous faut une conditions pour autoriser la sortie.
La transition se fait avec un ensemble contenant l'action : _**"Sortir vers l'état" dans un If (Si)**_
### Dans l'évenement onStateUpdate
![image](https://user-images.githubusercontent.com/73618602/177558961-efee78fa-7e69-4108-a3f5-d74594e2eb9a.png)

### Avec les conditions de _leaveStateChecks (En cours)
### Créer une transition dans le graph du FSM (Pas encore disponible)

## Ajouter une FSM sur un Objet
Dans la version 0.1.0 de notre editeur, il y a déjà une FSM attaché à notre objet.
A la suite vous pourrez rajouter des FSM sur le même objet est décidé celle que vous voulez activé au moment du démarrage du jeu.

## Ajouter un état sur la FSM de l'objet

Dans la version Alpha 0.1.0 vous pouvez programmer trois FSM States, celui qui est sélectionné est "State A" de l'objet "Player Car".

## Le code de base d'un FSM State

Comme indiqué plus haut vous devez au moins utiliser les évenements et onStartState(), onUpdateState(), onExitState(), pour pouvoir donner des ordres à votre objet.

![image](https://user-images.githubusercontent.com/73618602/177726276-3a548c03-5405-4bb7-abbe-4ab894b25ad1.png)

Ajoutez les trois premier évenements de la catégorie **"FSM State"** dans l'espace de travail des blocks

`this.onEnterState = ()=> {
}

this.onUpdateState = ()=> {
}

this.onExitState = ()=> {
}
`
