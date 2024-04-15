## Vous voici dans le manuel de l'utilisateur !

Votre TrackSense peut faire bien des choses ! Vous trouverez ici comment il fonctionne.

## Présentation du boitier

![boitier](./Images/Manuel/Boitier-1.jpg)

![boitier](./Images/Manuel/Boitier-2.jpg)

- Le bouton 1 sert à changer d'affichage et à lancer/arrêter un trajet
- Le bouton 2 sert à changer d'affichage et à mettre en pause/reprendre un trajet
- Le buzzer sert d'avertisseur d'alarme
- L'écran sert à afficher les différentes informations
- Le bouton d'alimentation sert à allumer/éteindre le TrackSense
- Les sangles d'attache servent à maintenir le TrackSense
- Le port USB-C sert au chargement de la batterie et à télécharger le code

## Présentation des différentes pages

L'écran vous affichera divers informations.

- La page d'initialisation

![initialisation](https://github.com/dodo-12-37/TrackSense/assets/97980855/f7dc3331-50f7-420f-9001-b68f1e703622)

- La page d'accueil

![accueil](https://github.com/dodo-12-37/TrackSense/assets/97980855/3e4cce79-9b63-4ad9-8123-a38123c8b674)

- La page du trajet en cours

![trajet en cours](https://github.com/dodo-12-37/TrackSense/assets/97980855/3771425a-94ad-4c07-abc3-8182a9eb2c59)

- La page des statistiques du trajet en cours

![stats trajet en cours](https://github.com/dodo-12-37/TrackSense/assets/97980855/69bc5ac9-1643-4a7c-b09f-c9ac493e877f)

- La page des statistiques en fin de trajet

![stats fin trajet](https://github.com/dodo-12-37/TrackSense/assets/97980855/456b7157-f45d-490f-b5dc-4c3dba9d6fb8)


Une page ne s'affiche que si le TrackSense est dans l'état qui correspond (exemple : la page du trajet en cours ne s'affiche pas s'il n'y a pas de trajet en cours).

## Fonctionnement des boutons

Les boutons intéragissent de manières différentes en fonction de différentes combinaisons :
 - Bouton 1 court : Changement de page vers le haut
 - Bouton 2 court : Changement de page vers le bas
 - Bouton 1 long (2 secondes) : Démarrage d'un trajet - Arrêt d'un trajet
 - Bouton 2 long (2 secondes) : Pause d'un trajet - Reprise d'un trajet
 - Boutons 1 et 2 court : 
 - Boutons 1 et 2 long (2 secondes) : 

Pour confirmer la pression courte d'un bouton, vous entendrez un bip.
Pour confirmer la pression longue d'un bouton, vous entendrez un second bip. 

## Faire un trajet

Voici les étapes à suivre pour démarrer l'enregitrement d'un trajet

### Démarrer un trajet

Lorsqu'il n'y a pas de trajet en cours, il est possible de démarrer un nouveau trajet en effectuant une pression longue sur le bouton 1. 
Le GPS s'active et un fichier pour l'enregistrement des points est créé dans la carte microSD. De plus, la puissance du Bluetooth est réduite pour augmenter l'autonomie de la batterie.

### En cours de trajet

Pendant votre trajet, vous pouvez afficher les pages suivantes en appuyant sur les boutons 1 ou 2 :
- Accueil
- Trajet en cours
- Statistiques du trajet

Pendant votre trajet, les coordonnées GPS sont enregistrées toutes les secondes dans le fichier de la carte microSD. Pour qu'un point soit accepté, il doit être distant d'au moins 10m du précédent.

### Terminer un trajet

Pour terminer un trajet, vous pouvez effectuer à tout moment un appui long sur le bouton 1. Une page récapitulative de votre trajet s'affiche alors temporairement. Vous êtes ensuite rediriger vers la page d'accueil. 
Un second fichier est créé sur la carte microSD comportant les statistiques du trajet. 

### Enregistrer un trajet

Pour qu'un trajet s'enregistre dans votre base de données, vous devez être connecté à l'application mobile. 
Le trajet sera envoyé automatiquement à l'application mobile.
Si vous avez plusieurs trajets dans la carte microSD, ils seront envoyés les uns à la suite des autres.

## Mode veille

Si aucun bouton n'est pressé pendant 5 minutes, le TrackSense entrera en mode veille. L'écran s'éteindra, et le GPS sera désactivé. Le TrackSense restera dans cet état jusqu'à ce qu'un bouton soit pressé.