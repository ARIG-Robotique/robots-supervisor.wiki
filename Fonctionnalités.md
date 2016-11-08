# Général
* liste des robots (ip) : réel ou simu
* ajout et configuration des robots (ip + nom)
* choix d'un robot
  * online => Live
  * offline => Historique
  * changement de mode possible
* mise à jour en temps réels des statuts

# Live

## Infos 

### Home
* stats système (load, ram, etc)

### Visu
* position sur la map
  - robot
  - objets
  - obstacles
* nom équipe
* stratégie et action en cours
* détails du mouvement en cours
* total points théorique
* listes de stratégies dispos
* graph ram, load
* état des capteurs ~~et des actionneurs~~
  - oui/non
  - analogiques (déjà qualibré)
* log

### Graphs
liste à définir

### Réglages / tests
* carte
* aller a / chemin vers / avancer / tourner / aligner avant / aligner arrière / aligner sur repère (clic sur la carte ou form)
* commander servos (slider min/max + texte)

* liste des stratégies
* lancer une stratégie

# Historique

* liste des matchs disponibles (date et heure)
* choix d'un match
* replay vitesse réelle ou ralentit (cf [Live](#live))