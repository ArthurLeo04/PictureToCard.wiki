# Principe

## Choix de contraintes

Pour notre projet, nous devions choisir 2 contraintes parmi les trois suivantes :
- utilisation d'une base de données
- envoie de notification
- utilisation d'une fonctionnalité telle que la localisation, la caméra ou autre

Nous avons décidé de nous baser sur l'usage d'une base de données et de la caméra.

## Idée générale

L'objectif était de faire un petit jeu correspondant à ces contraintes.
Nous avons choisi de créer un jeu de carte aux règles assez simple avec des cartes générées à partir de photos prises par le joueur.
Nous utiliserons un traitement d'image simple grâce à opencv pour donner un effet (sous forme de symbole) à chaque image.

Une fois que le joueur possède 6 cartes ou plus dans sa collection, il peut lancer une partie.

# Règles du jeu

Dans ce jeu, chaque joueur commence la partie avec **6 cartes**.
Le but du jeu est de faire pencher une **balance** en sa faveur.
Chaque carte possède un **élément** (par exemple eau, feu, nature, roche, ...).
Les joueurs vont jouer à tour de rôle une carte après l'autre sur un tas, en fonction de l'élément de la carte joué et de la carte au sommet du tas la balance penche dans un sens.
Une **table des types** indique le résultat de chaque combinaison (par exemple joué eau sur feu fais pencher de 2 la balance dans un sens).

Nous pensons de plus que le jeu serait très intéressant si les joueurs devaient jouer plusieurs parties pour désigner un gagnant. Les joueurs ne changeant pas leurs cartes, le jeu perd son aspect aléatoire et gagne une composante stratégie.


# Intérêt de l'application

L'application a pour but principal d'être joué durant de courtes sessions. Le jeu en lui-même n'est pas très complexe, mais demande suffisamment de stratégie pour le rendre intéressant à jouer. Le principe de prise de photo invite le joueur à prendre des photos de temps en temps pour trouver de nouveaux effets qui s'ajouteront à sa collection.