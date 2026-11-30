## 1. Vue d'ensemble

**Ghost Admin** est un jeu 2D en pixel art, en réseau local, dans l'esprit d'Among Us. Quatre joueurs sont dans un service informatique : trois **informaticiens** font des quêtes (des mini-jeux sur des bureaux), un **pirate** caché les sabote et peut lancer une attaque DDoS. Les joueurs peuvent appeler un vote pour éjecter un suspect. Une partie dure environ 5 minutes : briefing de 40 s, 3 minutes de jeu, votes et résultat.

Projet réalisé au CEJEF, Division technique, en 2026. Développeurs : Meïssan, Lucas et Basile. Personnages : planches « Nuclear Leak » de Dani Maccari.

**Ce que fait le code**, en une phrase par bloc :

- **Réseau et salon :** un PC hôte crée la partie et la regarde en spectateur ; 4 PC joueurs la rejoignent par adresse IP, choisissent une couleur et cliquent sur PRÊT.
- **Partie :** le serveur désigne le pirate et les quêtes, déroule les phases (briefing, partie, vote, résultat) et décide de la victoire.
- **Carte :** bureaux à quêtes, bouton rouge de réunion, routeur, évents du pirate, champ de vision.
- **Mini-jeux :** 4 missions (corbeille, robot, câbles, mot de passe), chacune avec sa version sabotage.
- **Interface :** presque tous les écrans sont construits en code (salon, briefing, HUD, vote, minimap, flèches, guide, écran de l'hôte).

Le code compte **46 scripts C#** (environ 11 600 lignes). Les commentaires en tête de chaque fichier disent où mettre le script et ce qu'il fait : c'est la première chose à lire avant de modifier un fichier.

## 2. Technologies et installation

| Élément | Utilisation |
| --- | --- |
| **Unity 6** | Moteur du jeu (2D, uGUI pour l'interface) |
| **C#** | Tous les scripts |
| **Mirror** | Réseau : `NetworkRoomManager` pour le salon, `SyncVar`, `Command`, `TargetRpc`, `ClientRpc` |
| **Input System** | Clavier et souris (`Keyboard.current`, `PlayerInput`, `InputSystemUIInputModule`) |
| **Cinemachine 3** | Caméra qui suit le joueur (`CinemachineCamera`) |
| **TextMeshPro** | Tous les textes |
| **Tilemaps** | Sols et murs de la carte (les murs servent au champ de vision et à la minimap) |

**Reprendre le projet sur un nouveau PC :**

1. Installe la même version d'Unity 6 que celle du projet (indiquée dans Unity Hub à l'ouverture).
2. Ouvre le dossier du projet dans Unity Hub. Les paquets (Mirror, Input System, Cinemachine, TextMeshPro) se réinstallent tout seuls.
3. Vérifie dans **File → Build Profiles** que les 3 scènes sont dans la liste, dans cet ordre : `MainMenu`, `Salon`, `Main`.
4. Vérifie que les ressources sont en place (section 7) : `Assets/Resources/Personnages/` pour les couleurs et `Assets/Resources/Sons/` pour les sons.
5. Lance la scène `MainMenu` et clique sur « Créer un salon » pour tester.

**Tester seul :** mets **Min Players** à 1 sur le NetworkManager, « Durée Briefing » à 5 s, et coche **Hôte Joue Aussi** sur `MainMenuUI` (sinon l'hôte n'a pas de personnage). Avec un seul joueur, il n'y a pas de pirate (mode test). Pour tester à plusieurs sur un seul PC, fais un build et lance-le à côté de l'éditeur, ou utilise un outil de clones de projet comme ParrelSync.

## 3. Architecture

### Les trois scènes

| Scène | Rôle dans Mirror | Ce qu'on y trouve |
| --- | --- | --- |
| `MainMenu` | Offline Scene | L'objet **NetworkManager** (`GhostAdminNetworkManager`), le menu (`MainMenuUI`) : « Créer un salon » ou « Rejoindre » avec une IP |
| `Salon` | Online Scene et Room Scene | `LobbyUI`, qui construit l'écran du salon en code. Un `RoomPlayer` par joueur. |
| `Main` | Gameplay Scene | La carte, l'objet **GameState** (`MatchFlow` + `QuestProgress`), les bureaux (`Interactable`), le bouton rouge, le routeur, les évents, le Canvas avec les panneaux de mission. Un prefab `player1` par joueur. |

Une partie fait : `MainMenu` → `Salon` → `Main` → retour au `Salon` à la fin du résultat, pour rejouer sans se reconnecter.

### Le réseau

```
                 ┌──────────────────────────────────────────┐
                 │ PC HÔTE  (StartHost, sans personnage)    │
                 │  Serveur : décide de tout                │
                 │   GhostAdminNetworkManager, MatchFlow,   │
                 │   QuestProgress                          │
                 │  Client spectateur : ServeurUI           │
                 └──────────────────┬───────────────────────┘
         Command (actions) ↑        │        ↓ SyncVar / Rpc (état, décisions)
          ┌──────────────┬──────────┴───┬──────────────┐
      PC joueur 1    PC joueur 2    PC joueur 3    PC joueur 4

Réseau local (Mirror). Le rôle d'un joueur n'est envoyé qu'à lui (TargetRpc).
```

Le PC hôte lance `StartHost()` avec `autoCreatePlayer = false` : il est serveur **et** client, mais sans personnage. Il voit donc la partie en spectateur sans prendre de place dans le salon. Les 4 PC joueurs lancent `StartClient()` avec l'adresse IP de l'hôte. La règle de base : **le serveur décide, les clients affichent**. Un client ne change jamais l'état du jeu lui-même ; il envoie une `Command`, le serveur vérifie puis met à jour l'état.

### Les prefabs réseau

| Prefab | Scripts | Existe |
| --- | --- | --- |
| `RoomPlayer` | `NetworkIdentity`, `GhostAdminRoomPlayer` | Dans le salon, un par joueur (pseudo, couleur, PRÊT) |
| `player1` | `NetworkIdentity`, `Player`, `PlayerRole`, `PlayerQuests`, `PlayerIdentity`, `PlayerInteraction` (+ `CharacterSkin` et `VentAnimation` ajoutés en code) | Dans `Main`, un par joueur |
| `GameState` (objet de scène) | `NetworkIdentity`, `MatchFlow`, `QuestProgress` | Dans `Main`, un seul |

## 4. Déroulement d'une partie côté code

```
Salon ──(tous PRÊT)──▶ Briefing 40 s ──▶ Partie 3:00 ──▶ Vote final ──▶ Résultat 12 s ──┐
  ▲                                       │   ▲                                         │
  │                          bouton rouge ▼   │ reprise                                 │
  │                              Réunion d'urgence (vote)                               │
  └──────────────────────────── retour au salon pour rejouer ───────────────────────────┘
```

1. **Salon → partie.** Quand tous les `RoomPlayer` sont PRÊT (et Min Players atteint), Mirror appelle `OnRoomServerPlayersReady()` dans `GhostAdminNetworkManager`, qui charge la scène `Main`. Pour chaque joueur, `OnRoomServerSceneLoadedForPlayer()` copie le pseudo, le numéro et la couleur du `RoomPlayer` vers `PlayerIdentity` (`ServerInit`).
2. **Tirage.** Chaque client signale qu'il a chargé la scène (`PlayerRole.CmdLoaded` → `ServerPlayerLoaded`). Quand tous sont là, `TryAssignRoles()` tire **1 pirate** au hasard, envoie à chacun son rôle par `TargetRpc` (qui ouvre le briefing chez lui), puis `AssignQuests()` distribue les quêtes : 3 par informaticien, aucune pour le pirate.
3. **Briefing.** 40 s pendant lesquelles `PlayerRole.matchStarted` est faux : personne ne bouge.
4. **Partie.** `MatchFlow` passe en phase `Partie` avec un chrono de 3:00. Le serveur valide chaque quête (`PlayerQuests.CmdCompleteQuest`), chaque sabotage (`CmdSabotage` → `ServerTrySabotage`), chaque réunion et chaque attaque DDoS.
5. **Réunion d'urgence.** Le bouton rouge met le chrono en pause et lance un vote (15 s de réflexion + 45 s de vote). Après un court résultat, tout le monde est replacé autour du bouton et la partie reprend, sauf si la partie est gagnée.
6. **Fin.** À 0:00, ou dès que toutes les quêtes sont faites, `MatchFlow` lance le vote final, puis le résultat (12 s) qui révèle le pirate, puis `ServerRetourSalon` renvoie tout le monde au salon.

**Conditions de victoire** (calculées dans `MatchFlow`, côté serveur) :

| Gagnant | Condition |
| --- | --- |
| Informaticiens | toutes les quêtes faites (barre pleine), ou le pirate est éjecté |
| Pirate | le chrono arrive à 0:00 sans que les quêtes soient faites, ou 2 innocents éjectés, ou il ne reste qu'un informaticien face à lui |

**Attaque DDoS** (pirate, touche F) : pendant 45 s, pas de quêtes ni de réunion, minimap brouillée. Un informaticien doit redémarrer le routeur (`Routeur` → `PanneauRouteur` → `MatchFlow`). Si personne ne le fait à temps, `ServerReinitialiserQuetes()` remet toutes les quêtes à zéro. Recharge : 20 s après la fin de l'attaque ; première attaque possible 20 s après le début.

## 5. Les scripts, module par module

**Où est le script ?** « Scène » = posé sur un objet de la scène · « Prefab » = sur un prefab réseau · « Code » = créé tout seul par un autre script, rien à poser · « Statique » = classe d'outils, pas un composant.

### Réseau et salon

| Script | Où | Rôle |
| --- | --- | --- |
| `GhostAdminNetworkManager` | Scène `MainMenu` | Le chef d'orchestre serveur (hérite de `NetworkRoomManager`) : lance la partie quand tous sont PRÊT, tire le pirate, distribue les quêtes, valide quêtes et sabotages, recompte la barre. |
| `GhostAdminRoomPlayer` | Prefab `RoomPlayer` | Un joueur dans le salon : pseudo, couleur choisie (`skin`), PRÊT. |
| `MainMenuUI` | Scène `MainMenu` | Boutons « Créer un salon » (hôte spectateur) et « Rejoindre » (IP). Option « Hôte joue aussi ». |
| `LobbyUI` | Scène `Salon` | Crée l'écran du salon. Ne fait rien sur le PC hôte. |
| `LobbyScreenUI` | Code | L'écran du salon : cartes des joueurs, choix de couleur, PRÊT, QUITTER, fond animé. |
| `LobbyPlayersUI`, `CharacterSelectUI` | Code | Ancienne interface du salon (liste et sélecteur), utilisée si « Nouveau Salon » est décoché. |
| `ServeurUI` | Code | L'écran du PC hôte : IP, joueurs, état, vue spectateur de la partie, arrêt du serveur. |

### Le joueur (prefab `player1`)

| Script | Où | Rôle |
| --- | --- | --- |
| `Player` | Prefab | Déplacement (Rigidbody2D, Input System), animation de marche synchronisée, caméra qui suit le joueur local. |
| `PlayerRole` | Prefab | Le rôle : connu du serveur (`ServerRole`) et du seul propriétaire (`MyRole`). Jamais en `SyncVar`. |
| `PlayerIdentity` | Prefab | Pseudo, numéro, couleur, éjecté (fantôme), dans un évent ; nom au-dessus de la tête ; envoi du vote. |
| `PlayerQuests` | Prefab | Les quêtes du joueur, décidées et validées par le serveur ; sabotage du pirate. |
| `PlayerInteraction` | Prefab | Ce qui est à portée et la touche E : mission, sabotage, bouton rouge, évent. (Le E du routeur est lu par `HackReseauUI`.) |
| `CharacterSkin` | Code (ajouté au prefab) | Remplace chaque image de l'animation par la même case dans la planche de la couleur choisie. |
| `VentAnimation` | Code | Animation d'entrée et de sortie d'un évent. |
| `ChampDeVision` | Code | Le noir autour du joueur et derrière les murs. |
| `Skins` | Statique | La liste des 12 couleurs, les planches PNG, les aperçus. |

### La partie

| Script | Où | Rôle |
| --- | --- | --- |
| `MatchFlow` | Scène `Main`, objet GameState | Les phases, le chrono, les votes, les réunions, le DDoS, la victoire. Tous les réglages de durée. |
| `QuestProgress` | Scène `Main`, objet GameState | Totaux de quêtes (barre), quêtes faites (pour le pirate), graine qui mélange les mini-jeux entre les bureaux. |
| `MatchHUD` | Code | Chrono, écran de vote (2 clics, définitif), écran de résultat. |
| `BriefingUI` | Scène `Main` | Ouvre le briefing ; les textes de chaque rôle se règlent dans l'inspecteur. |
| `BriefingEcran` | Code | L'écran de briefing : personnage, rôle, but, étapes, touches, compte à rebours. |

### Les objets de la carte

| Script | Où | Rôle |
| --- | --- | --- |
| `Interactable` | Scène, sur chaque bureau | Un bureau = une quête : numéro, panneau de mission, panneau de sabotage, contour, « E ». |
| `MeetingButton` | Scène, bouton rouge | E → réunion d'urgence. |
| `Routeur` | Scène, routeur | Pendant un DDoS : E ouvre la console du routeur. |
| `Vent` | Scène, chaque évent | Entrée, sortie et passage d'évent en évent pour le pirate ; voisins trouvés tout seuls. |
| `ObjetDeCarte` | Statique | Outils communs : zone d'approche, « E » en pixels, contour d'un sprite. |

### Quêtes et mini-jeux

| Script | Où | Rôle |
| --- | --- | --- |
| `QuestSession` | Statique | Ouvre et ferme un panneau de mission ou de sabotage, uniquement chez le joueur local ; le fige pendant ce temps. |
| `MissionBridge` | Sur chaque panneau de mission | Voit apparaître `TextSucces`, valide la quête auprès du serveur, referme. |
| `SabotageBridge` | Sur chaque panneau de sabotage | `Valider()` envoie le sabotage au serveur. |
| `BoutonFermerMission` | Sur la croix d'un panneau | Referme sans valider, comme Échap. |
| `MissionCorbeille` | Panneau `PanelMissionFichier` | Mini-jeu corbeille : 8 fichiers dont 4 dangereux. Contient aussi la classe `FenetreDemo` (le style de fenêtre). |
| `FichierGlissable`, `CorbeilleZone` | Code | Un fichier qu'on glisse ; la corbeille qui le reçoit. |
| `SabotageCorbeille` | Panneau `PanelMissionFichierSabotage` | Sabotage en un clic : 3 virus ressortent de la corbeille. |
| `MissionRobot` | Panneau `PanelMissionRobot` | Programmer le robot avec des flèches ; case « Mode Sabotage » pour la version pirate. |
| `MissionCables` | Panneau `PanelMissionCables` | Brancher 4 câbles ; en sabotage, les arracher. |
| `MissionMotDePasse` | Panneau `PanelMissionMotDePasse` | Mot de passe qui respecte les règles ; en sabotage, l'affaiblir. |
| `PanneauRouteur` | Code | Console du routeur : éteindre, attendre 3 s, rallumer. |

### Repères, aide et sons

| Script | Où | Rôle |
| --- | --- | --- |
| `QuestArrows` | Code | Contours des bureaux et repères au bord de l'écran (jaunes pour les quêtes, rouges pour le pirate), flèche du routeur pendant un DDoS. |
| `QuestBar` | Code | La barre des quêtes commune, en haut. |
| `Minimap` | Code | Minimap en haut à gauche, grande carte avec TAB. |
| `HackReseauUI` | Code | Bouton « ATTAQUE DDoS » du pirate (et touche F) ; bandeau « RÉSEAU SATURÉ » pour les autres, et E au routeur qui ouvre `PanneauRouteur`. |
| `GuideAide` | Code | Le petit guide qui explique chaque mini-jeu (touche H). |
| `AideQuete` | Sur un panneau (optionnel) | Remplace le texte du guide pour ce panneau. |
| `Sons` | Code | Bruitages et musique, déclenchés en observant la partie. |

**Fichiers obsolètes** à ne pas réutiliser s'ils traînent dans le projet : `DraggableFile`, `TrashDropZone` (remplacés par `FichierGlissable` et `CorbeilleZone`) et `QuestFinish` (remplacé par `MissionBridge`).

## 6. Réseau (Mirror)

### Les quatre outils et quand les utiliser

| Outil | Sens | Utilisé pour | Exemples |
| --- | --- | --- | --- |
| `[SyncVar]` | serveur → tous | un état que tout le monde peut voir | `MatchFlow.phase`, `finPartie`, `PlayerIdentity.nom`, `elimine`, `dansEvent`, `QuestProgress.done` |
| `[Command]` | client → serveur | une action du joueur, que le serveur vérifie | `PlayerQuests.CmdCompleteQuest`, `CmdSabotage`, vote, entrée dans un évent, couleur dans le salon |
| `[TargetRpc]` | serveur → un seul client | une information secrète ou personnelle | le rôle (`PlayerRole.TargetReceiveRole`), la liste de ses quêtes, le résultat d'un sabotage |
| `[ClientRpc]` | serveur → tous | un événement ponctuel | annonces de `MatchFlow` : `RpcReseauRetabli` (routeur redémarré), `RpcQuetesPerdues` (DDoS non réparé) |

### Les règles à respecter

- **Le rôle n'est jamais une `SyncVar`.** Sinon il partirait chez tout le monde et un joueur pourrait le lire. Seul le serveur le connaît (`ServerRole`) et il l'envoie au propriétaire par `TargetRpc`.
- **Les quêtes d'un joueur ne sont connues que de lui.** `QuestProgress` ne publie que des totaux et la liste des bureaux déjà faits (pour le pirate), jamais qui a reçu quoi.
- **Le serveur vérifie tout.** Un sabotage demandé par un non-pirate est refusé, un second vote est refusé, une quête pendant un DDoS est refusée. Garde ces vérifications côté serveur si tu ajoutes une action.
- **Les heures sont en `NetworkTime.time`.** Les fins de phase (`finPartie`, `finVote`, `finDDoS`…) sont des heures réseau partagées ; chaque client calcule le temps restant lui-même. Ne synchronise pas un chrono qui décroît.
- **Les hooks de `SyncVar`** (`hook = nameof(...)`) mettent à jour l'affichage chez les clients (nom, couleur, fantôme, évent). C'est pour ça que l'hôte tourne en `StartHost()` et pas en serveur seul : sans client, les hooks ne s'exécutent pas et la vue spectateur n'aurait ni noms ni animations.

### Connexions et déconnexions

- **Nombre de places :** `MainMenuUI` règle `maxConnections` = joueurs + 1, car la connexion locale de l'hôte compte aussi.
- **Rejoindre en cours de partie :** impossible. `NetworkRoomManager` refuse toute connexion hors du salon.
- **Déconnexion pendant le chargement :** `OnRoomServerDisconnect` retire le joueur de la liste attendue pour ne pas bloquer le tirage des rôles.
- **Un joueur qui part en pleine partie :** ses réalisations sont oubliées au prochain sabotage. Le plus sûr reste d'arrêter le serveur et de relancer une partie.
- **L'hôte qui s'arrête** (bouton « Arrêter le serveur » ou fermeture) : tous les clients sont déconnectés et Mirror les renvoie à la scène `MainMenu`.

## 7. Interface et ressources

### Une interface construite en code

Presque tous les écrans sont créés par script au lancement (« AUCUN OBJET À CRÉER » en tête du fichier). Le schéma est toujours le même :

- une méthode statique `Ensure()` crée l'objet une seule fois (souvent avec `DontDestroyOnLoad`) ;
- un `Canvas` en `ScreenSpaceOverlay` avec un `sortingOrder` pour l'empilement (ex. `MatchHUD` = 50, `ServeurUI` = 900), un `CanvasScaler` en 1920 × 1080 et un `GraphicRaycaster` pour les clics ;
- des petites fonctions d'aide qui créent images, textes TextMeshPro et boutons, avec des positions en pixels de référence ;
- des sprites dessinés en code quand il en faut (`Texture2D` avec `FilterMode.Point` pour garder le style pixel) : flèches, repères, « E », contours, icônes.

**Piège à connaître :** Unity garde la valeur d'un champ `[SerializeField]` enregistrée dans la scène ou le prefab, même si tu changes la valeur par défaut dans le code. Pour qu'une nouvelle valeur par défaut s'applique, change-la dans l'inspecteur, fais « Reset » sur le composant, ou renomme le champ.

### Les panneaux de mission (scène `Main`)

Les panneaux sont des `Panel` du Canvas de la scène, **désactivés au départ** : `PanelMissionFichier`, `PanelMissionFichierSabotage`, `PanelMissionRobot`, `PanelMissionCables`, `PanelMissionMotDePasse`, et leurs versions sabotage. Chaque `Interactable` pointe vers un panneau de mission et un panneau de sabotage. À chaque partie, `QuestProgress.graineMissions` mélange quel mini-jeu va sur quel bureau (`Interactable.MelangerMissions`), de la même façon chez tout le monde.

### Les ressources à placer

| Dossier | Contenu | Si absent |
| --- | --- | --- |
| `Assets/Resources/Personnages/` | Les planches `character_20x20_<couleur>.png` (Filter Mode = Point, Compression = None) | la couleur est ignorée |
| `Assets/Resources/Sons/` | Les 23 `.wav` du pack de sons (`GhostAdmin_Sons.zip`) : `musique`, `pas`, `ouvrir`, `fermer`, `blip`, `erreur`, `quete_ok`, `quete_perdue`, `sabotage`, `branche`, `coffre`, `hack`, `alarme_ddos`, `reseau_ok`, `event`, `bouton_rouge`, `vote_debut`, `vote_clic`, `tic`, `ejection`, `revelation`, `victoire`, `defaite` | le son est simplement ignoré |

Optionnel dans la scène `Main` : un objet **MinimapBounds** avec un `BoxCollider2D` fixe la zone de la carte (minimap et vue d'ensemble de l'hôte). Sans lui, la zone est calculée à partir des tilemaps.

## 8. Réglages

Tout se règle dans l'inspecteur, sans toucher au code. Les valeurs ci-dessous sont celles par défaut.

### NetworkManager (`GhostAdminNetworkManager`, scène `MainMenu`)

| Champ | Défaut | Effet |
| --- | --- | --- |
| Min Players | à régler | Joueurs PRÊT nécessaires pour lancer. 1 pour tester seul. |
| Durée Briefing | 40 s | Durée de l'écran de rôle. 5 pour tester. |
| Quests Per Player | 3 | Quêtes par informaticien |
| Éviter Répétition | oui | Les bureaux de la partie précédente sont tirés en dernier |
| Recharge Sabotage | 0 s | Attente entre deux sabotages |
| Fantômes Font Leurs Quêtes | oui | Un éjecté continue ses quêtes et elles comptent |

### Partie (`MatchFlow`, objet GameState de `Main`)

| Champ | Défaut | Effet |
| --- | --- | --- |
| Durée Partie | 180 s | Chrono de jeu |
| Durée Réflexion / Durée Vote | 15 s / 45 s | Début de chaque vote : discussion, puis vote |
| Durée Résultat / Résultat Réunion | 12 s / 6 s | Affichage du résultat final / d'une réunion |
| Quêtes Terminées | Vote final puis informaticiens | Ce qui se passe quand la barre est pleine (attendre le chrono, vote final, ou victoire immédiate) |
| Voter Pour Soi-Même | non | |
| Vote Au Hasard Si Absent | oui | Un joueur qui n'a pas voté vote au hasard |
| Égalité Au Hasard | non | Égalité : personne n'est éjecté |
| Innocents Éjectés Pour Victoire Pirate | 2 | 0 = jamais |
| Informaticiens Restants Pour Victoire Pirate | 1 | Un contre un = le pirate gagne. 0 = jamais |
| Réunions Par Joueur / Cooldown | 1 / 20 s | Bouton rouge |
| Hack DDoS Actif | oui | |
| Durée Attaque / Recharge / Premier DDoS | 45 s / 20 s / 20 s | |
| Quêtes À Zéro Si Non Réparé | oui | |
| Durée Réparation | 3 s | Attente entre ÉTEINDRE et RALLUMER au routeur |

### Autres réglages utiles

| Où | Champ | Défaut |
| --- | --- | --- |
| `MainMenuUI` | Hôte Joue Aussi / Nombre De Joueurs | non / 4 |
| `LobbyUI` | Nouveau Salon / Nombre De Places | oui / 4 |
| `MissionCorbeille` | Nombre Fichiers Mission / Nombre Corrompus / Style Démo | 8 / 4 / oui |
| `SabotageCorbeille` | Nombre Virus | 3 |
| `MissionRobot` | Chemins / Nombre Cases / Mode Sabotage | 3 chemins / 6 / non |
| `MissionCables`, `MissionMotDePasse` | Mode Sabotage | coché sur le panneau du pirate |
| `Player` | Speed | 3 |
| `ChampDeVision` (constantes dans le code) | `RayonVision` / `RayonVisionPirate` | 7 / 9 unités |

Si tu modifies une durée, pense à mettre à jour l'affiche, la vidéo et les textes du briefing (`BriefingUI`), qui citent ces valeurs.

## 9. Étendre le jeu

### Ajouter un bureau à quête (mini-jeu existant)

1. Pose le sprite du bureau dans la scène `Main`.
2. Ajoute-lui le composant `Interactable`. Laisse **Quest Id** à 0 : un numéro unique est attribué tout seul, le même chez tout le monde.
3. Remplis **Quest Panel** et **Sabotage Panel**, ou laisse-les vides pour reprendre ceux du premier bureau qui en a. Donne un **Quest Title**.
4. C'est tout : la zone d'approche, le « E » et le contour sont créés automatiquement, et le bureau entre dans le tirage des quêtes.

### Ajouter un nouveau mini-jeu

1. Crée un `Panel` dans le Canvas de `Main`, **désactivé**. Construis le mini-jeu dans `OnEnable()` (comme `MissionCables`) : il est rejoué à chaque ouverture.
2. Quand le joueur réussit, appelle `MissionBridge.Reussite()`. Le pont valide la quête auprès du serveur et referme le panneau. Pour abandonner : `MissionBridge.Abandon()` (Échap le fait déjà).
3. Fais la version pirate sur un second panneau, et appelle `SabotageBridge.Reussite()` quand le sabotage est fini. Le plus simple : une case **Mode Sabotage** dans le même script, comme pour les câbles, le robot et le mot de passe.
4. Ajoute `MissionBridge` et `SabotageBridge` sur les panneaux, ou fais-les ajouter par ton script (voir `MissionCables`).
5. Branche les deux panneaux sur des `Interactable`.
6. Pour le guide : ajoute un texte par défaut dans `GuideAide`, ou pose un `AideQuete` sur le panneau.

### Ajouter une action réseau

Toujours le même chemin : le joueur local appelle une `[Command]` sur un de ses composants (`PlayerQuests`, `PlayerIdentity`…) → le serveur vérifie (rôle, phase, recharge) → il change une `SyncVar` ou appelle un `Rpc`. Ne modifie jamais l'état de la partie directement depuis un client.

### Ajouter une touche

Les touches sont lues avec `Keyboard.current[...]` (Input System), souvent dans une constante en haut du script (ex. `HackReseauUI.ToucheHack`, `GuideAide.ToucheMasquer`). Pense à l'ajouter aussi au briefing, à l'affiche et à la vidéo.

### Ajouter une couleur de personnage

Ajoute la planche PNG dans `Assets/Resources/Personnages/` et son nom dans la liste de `Skins`.

## 10. Limites connues et prochaines étapes

### Limites connues

- **Réseau local uniquement.** Les PC doivent être sur le même réseau ; il n'y a pas de serveur en ligne. Au CEJEF, les NUC utilisent le Wi-Fi CEJEF-BYOD-INF (avant : un switch qui les reliait). Un Wi-Fi d'école peut isoler les appareils entre eux : à tester. Au premier lancement, Windows demande d'autoriser le jeu dans le pare-feu de l'hôte.
- **Pas de reconnexion.** Un joueur déconnecté ne peut pas revenir avant la fin de la partie.
- **Au moins 2 joueurs pour avoir un pirate.** Seul, le joueur est informaticien (mode test).
- **L'écran de l'hôte montre toute la partie.** S'il est visible des joueurs, ils peuvent repérer le pirate.
- **Valeurs enregistrées dans les scènes.** Changer une valeur par défaut dans le code ne change pas un composant déjà posé (section 7).
- **Le mode hôte spectateur** (`ServeurUI`, `autoCreatePlayer = false`, `maxConnections` = joueurs + 1) est le dernier ajout : à tester avec les 5 PC avant une présentation.

### Idées pour la suite

- Reconnexion d'un joueur en cours de partie.
- Plus de 4 joueurs, voire 2 pirates (`Nombre De Joueurs`, `Nombre De Places`, tirage dans `TryAssignRoles`).
- Un menu d'options pour régler les durées sans ouvrir Unity.
- De nouveaux mini-jeux (section 9) et de nouvelles cartes.
- Des joueurs robots pour tester seul.

### Documents liés

- [Installer le jeu sur les postes](Installation-des-postes)
- [Mise en place d'une partie](Mise-en-place-d-une-partie)
- [Ce qu'il faut dire sur le stand](Presentation-du-stand)
- Affiche « Comment jouer » (2 pages A4) et vidéo `GhostAdmin_Comment_jouer.mp4` : les règles pour les joueurs.
