# Prototype Alpha

## Évolution du concept 

- Le fragment jeu a été transformé en une activité accessible depuis le fragment menu. Ce choix a été motivé par la simplicité et la facilité de contrôle lors du lancement d'une partie. Cette modification rend également le processus plus compréhensible, notamment pour les personnes peu familières avec les appareils, telles qu'Anne.

- La fonctionnalité photo a subi quelques ajustements. Au lieu d'afficher directement l'appareil photo sur le fragment photo, un bouton redirige désormais vers l'application appareil photo de l'appareil. Cette modification vise à simplifier l'interface, en particulier pour des utilisateurs tels qu'Anne, peu habitués aux technologies. De plus, cela facilitera les prochaines modifications prévues qui nécessiteront alors deux boutons, l'un pour la prise de photo et l'autre pour la modification suivante.

- Dans cette nouvelle version, les joueurs auront la possibilité d'importer des photos directement depuis leurs fichiers. Cette fonctionnalité a été ajoutée pour des utilisateurs comme Jérémy ou Salomon, qui préfèrent jouer pendant leurs trajets. L'importation directe de photos offre une option plus rapide et diversifiée, permettant ainsi d'ajouter de la variété aux cartes et une meilleure gestion du deck de jeu. Le fragment photo aura alors deux boutons : le premier ouvrira l'application appareil photo du téléphone, et le deuxième accédera aux fichiers de l'utilisateur pour télécharger une image dans l'application.

- Suite aux tests d'utilisabilités, la page d'aide dois incorporer des vidéos ou des captures de l'interface de jeu. Les tests ont mis en avant que les utilisateurs avaient beaucoup de mal à comprendre le fonctionnement du jeu, et que même si l'interface de jeu invite intuitivement où cliquer, il est difficile de comprendre ce qui ce déroule en jeu.

## Fonctionnalité

### Activité principale

Dans l'activité principale, la mécanique de jeu a été mise en place. Le joueur se mesure à une intelligence artificielle (IA) qui cherche à maximiser son gain. Les joueurs ont la possibilité d'activer le pouvoir de leur carte à tout moment et peuvent également choisir d'abandonner en cours de partie.

En ce qui concerne les fragments, plusieurs ont été développés pour améliorer l'expérience de jeu. Le fragment photo permet la génération de cartes sans utiliser OpenCV. Actuellement, les cartes sont stockées en tant que fichiers temporaires grâce à la fonctionnalité photo de l'appareil. 

Le fragment Modification a été créé pour permettre aux joueurs de personnaliser leurs decks. Cependant, à ce stade, la fonction de modification du deck n'est pas encore opérationnelle. 

Le fragment menu sert de point de départ pour lancer une nouvelle partie, offrant ainsi une interface centrale pour gérer les différentes fonctionnalités du jeu.

La création du fragment collection constitue une étape vers la possibilité de gérer la collection de cartes. Bien que la page ait été mise en place, la fonctionnalité de gestion de la collection n'est pas encore implémentée.

Enfin, le fragment help offre aux joueurs des informations essentielles, notamment un tableau des scores en fonction du type de carte. Cela permet aux joueurs d'obtenir des conseils et des indications utiles pour améliorer leur stratégie de jeu.

### Activité de jeu

L'activité de jeu est un constraint layout où sont placé les éléments suivants:
- le bouton de power up pour utiliser le bonus d'une carte
- les cartes dans la main du joueur
- 6 textView pour afficher le résultat si le joueur joue la carte
- un frameLayout pour contenir la carte sur le dessus de la pile
- le score dans une textView
- un bouton pour afficher la table des types
- la main de l'adversaire

Cette activité est controlé par le code GameActivity.

### Affichage des cartes



Les cartes sont un constraint layout qui va être dupliquer à de nombreux endroits dans l'application.
