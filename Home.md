# Bienvenue sur le wiki de Lusin(e) Game Maker Alpha 0.1!

## Installation de l'application Web App Desktop
La version StandAlone (Windows, Mac, Linux n'est pas encore disponible mais vous pouvez lancer l'éditeur en exécutant le script npm start
* Dans le dossier ouvrez un terminal sous Visual Studio Code et lancez la commande : `npm install` pour installer toutes les dépendances nécéssaire au fonctionnement de l'application : _**ElectronJS, ThreeJS et Blockly**_.

* Une fois terminée lancer le script `npm run start` pour lancer l'application Web avec ElectronJS.
Pour informations : le script start lance la commande `electron .`


## Comprehension concepts de LGM

### Contrôles de la camera
* Clic gauche enfoncé pour tourner la caméra
* Molette de la souris pour zoomer
* Clic Droit enfoncé pour déplacer la caméra verticalement et horizontalement

### Objets
ALPHA 0.1.0
* Pour sélectionner un autre objet utilisez la commande : `selectObject(GameObject.findById(x)); `

dans la zone au dessus du bouton **"Execute Command"**
remplacer x par l'id de l'objet que vous voulez sélectionner (les id sont idiqués dans la zone de texte en dessous de la vue 3d).
Par défault l'objet sélectionné est l'objet PlayerCar ayant l'id numéro 4. 

### les Machines d'Etats
* [Les Automates Finis (FSM)](https://github.com/Cyril5/clight-game-maker/wiki/Les-Automates-Finis-(FSM))
* [Les États d'Automates Finis (State FSM)](https://github.com/Cyril5/clight-game-maker/wiki/Les-Etats-d'Automates-Finis)
* [Ordres d'executions des évenments des FSM et des States](https://github.com/Cyril5/clight-game-maker/wiki/%C3%89v%C3%A9nements-des-Automates-Finis-(FSM))
* StatesGraph (Pas encore disponible)

## TODO List & Road Map
Vous pouvez suivre l'avancé du projet sur [Trello](https://trello.com/invite/b/pmIEW7yd/bd11b08e4cae7693f1d6b1b1345d55a9/lusine-game-maker-clight-javascirpt-game-maker)


## Version Actuelle (NON STABLE)
Alpha 0.1.0

Pour toutes signalement de problèmes ou bugs je vous invite à créer une issue ici : https://github.com/Cyril5/clight-game-maker/issues