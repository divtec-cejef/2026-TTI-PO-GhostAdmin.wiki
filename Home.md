Bienvenue sur le wiki de **Ghost Admin**, un jeu 2D en pixel art en réseau local, dans l'esprit d'Among Us : trois **informaticiens** font des quêtes (des mini-jeux sur des bureaux), un **pirate** caché les sabote et peut lancer une attaque DDoS, et les joueurs votent pour l'éjecter. Une partie dure environ 5 minutes.

Projet réalisé au CEJEF, Division technique, en 2026. Développeurs : Meïssan, Lucas et Basile. Personnages : planches « Nuclear Leak » de Dani Maccari.

## Les pages du wiki

| Page | Pour qui | Contenu |
| --- | --- | --- |
| [Documentation technique](Documentation-technique) | Développeurs qui reprennent le projet | Architecture, réseau Mirror, rôle de chaque script, réglages, comment étendre le jeu |
| [Installation des postes](Installation-des-postes) | La personne qui prépare les PC | Build Unity, copie sur les 5 PC, réglages Windows, test |
| [Mise en place d'une partie](Mise-en-place-d-une-partie) | Le jour J | Lancer l'hôte et les 4 joueurs, vidéo sur le grand écran, régler les bugs |
| [Présentation du stand](Presentation-du-stand) | Le gérant du stand | Accueil, règles en 1 minute, questions fréquentes |

## En 30 secondes

- **Technologies :** Unity 6, C#, Mirror (réseau), Input System, Cinemachine, TextMeshPro.
- **Matériel :** 5 PC (NUC) sur le Wi-Fi CEJEF-BYOD-INF : 1 PC hôte qui fait tourner la partie sans jouer, 4 PC joueurs.
- **Scènes :** `MainMenu` → `Salon` → `Main`.
- **Mots de passe** des ordinateurs et du Wi-Fi : à demander à l'enseignant responsable (non publiés ici).
