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

# Présentation d'application similaire

## CLash Royal

Clash Royale est un jeu mobile de stratégie en temps réel développé par Supercell. Il combine des éléments de jeu de cartes à collectionner, de tower defense et de stratégie en temps réel.
### Points forts
- Courtes sessions de jeu, de l'ordre de quelques minutes.
- Graphismes et conception visuelle.
- Événement et tournois fréquents.
### Points faible
- Pay-to-win.
- Équilibrage des cartes.
- Dépendance au temps.

## Pierre Feuille Ciseaux Lézard Spock

Le jeu "Pierre-Papier-Ciseaux-Lézard-Spock" est une variante étendue du jeu classique "Pierre-Papier-Ciseaux". Il a été popularisé par la série télévisée "The Big Bang Theory". 

![PFCLS](https://github.com/ArthurLeo04/PictureToCard/blob/main/Conception/img/pierre-logo_2-300x300.jpg)

Les joueurs choisissent l'un des cinq éléments, et ensuite, la victoire ou la défaite est déterminée en fonction des interactions spécifiques entre les éléments. Le but du jeu est de deviner le choix de l'adversaire et de choisir l'élément qui le bat.

Le jeu est principalement joué en mode duel, où deux joueurs se font face, mais il peut également être adapté pour des jeux de groupe. Il combine l'élément de chance avec une stratégie pour anticiper les choix de l'adversaire.

### Points forts
- Variété des options de jeu.
- Complexité stratégique.

### Points faibles
- Limité en duel.
- Possible seulement en présentiel.

## Pierre Feuille Ciseaux en jeu de carte

Il est à noter qu'il existe des versions de pierre-feuille-ciseau qui utilisent des cartes.

C'est ce petit jeu qui sert d'inspiration pour notre jeu, malgré de notables différences.

### Points forts

- Le jeu passe d'un jeu de hasard à une jeu de stratégie et de gestion de ressources
- Simplicité des règles malgré une bonne profondeur de jeu

### Points faibles

- Besoin d'avoir les cartes

## The Cosmic Wheel Sisterhood

The Cosmic Wheel Sisterhood est un jeu narratif où l'une des mécaniques principales et la création de cartes de tarot.

### Points forts

- Mêler narration avec la création de carte ainsi que l'utilisation de ces cartes dans l'histoire

### Points faible

- Jeu assez peu connu

# Valeur ajoutée

PictureToCard est une application mobile qui répond aux attentes des personas tout en se distinguant des applications/jeux précédemment présentés.
L'aspect ludique qui consiste à prendre des photos différentes répond aux attentes d'Anne, qui souhaite une activité en plein air avec ses petits-enfants, toujours collés devant leur écran à jouer à Clash Royale. Sortir pour prendre des photos pourrait être une bonne excuse. De plus, Jeremy pourrait créer son propre deck en prenant des photos lors de ses trajets en bus, ce qui le divertirait, tout en satisfaisant Salomon, qui ne serait pas frustré par l'aspect stratégique de l'occupation de ses trajets, ce qui n'est pas réalisable avec une version classique de pierre-feuille-ciseaux. La faible complexité du jeu convient parfaitement à Cloé, qui ne recherche pas des jeux trop compliqués, tels que The Cosmic Wheel Sisterhood.