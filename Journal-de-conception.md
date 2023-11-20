# Prototype Alpha

## Évolution du concept 

- Le fragment jeu est devenu une activité du fragment menu, nous avons fait ce choix par soucis de simplicité et pour pouvoir controler plus facilement le lancement de la partie cela permet d'être également plus compréhensible pour les personne qui sont peu habitué au appareil tel que Anne
- La fonctionnalité photo a été un peu modifié au lieu que l'appareil photo sois directement visible sur le fragment photo un bouton redirige vers l'application appareil photo de l'appareil, pour la même raison qu'avant par soucis de simplicité pour ceux tel que Anne qui n'ont pas l'habitude des technologie et égalemetn pour faciliter la prochaine modification
- Le joueur aura la possibilité d'importer des photo directement depuis ses archives, pour les personne tels que  "insérer un prenom" simplement jouer pendant les trajets, ainsi simplement importer une photo est plus rapide et permet de diversifier les cartes pour plus de diversité parmis les cartes et une meilleur gestion du deck

## Fonctionnalité

Dans l'activité principale, la mécanique de jeu a été mise en place. Le joueur se mesure à une intelligence artificielle (IA) qui cherche à maximiser son gain. Les joueurs ont la possibilité d'activer le pouvoir de leur carte à tout moment et peuvent également choisir d'abandonner en cours de partie.

En ce qui concerne les fragments, plusieurs ont été développés pour améliorer l'expérience de jeu. Le fragment photo permet la génération de cartes sans utiliser OpenCV. Actuellement, les cartes sont stockées en tant que fichiers temporaires grâce à la fonctionnalité photo de l'appareil. 

Le fragment Modification a été créé pour permettre aux joueurs de personnaliser leurs decks. Cependant, à ce stade, la fonction de modification du deck n'est pas encore opérationnelle. 

Le fragment menu sert de point de départ pour lancer une nouvelle partie, offrant ainsi une interface centrale pour gérer les différentes fonctionnalités du jeu.

La création du fragment collection constitue une étape vers la possibilité de gérer la collection de cartes. Bien que la page ait été mise en place, la fonctionnalité de gestion de la collection n'est pas encore implémentée.

Enfin, le fragment help offre aux joueurs des informations essentielles, notamment un tableau des scores en fonction du type de carte. Cela permet aux joueurs d'obtenir des conseils et des indications utiles pour améliorer leur stratégie de jeu.
