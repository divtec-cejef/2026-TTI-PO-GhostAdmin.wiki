## En bref

Ce document explique comment **installer** Ghost Admin sur les ordinateurs, à faire une fois avant l'événement. Pour **lancer une partie** une fois le jeu installé, voir [Mise en place d'une partie](Mise-en-place-d-une-partie).

**Il faut :**

- 5 PC Windows (les NUC) : 1 PC hôte et 4 PC joueurs, avec clavier et souris ;
- le Wi-Fi **CEJEF-BYOD-INF** : les 5 PC doivent y être connectés ;
- les mots de passe des ordinateurs et du Wi-Fi : **à demander à l'enseignant responsable** (ils ne sont pas publiés ici) ;
- le projet Unity de Ghost Admin (sur le PC de développement) ;
- une clé USB ou un dossier partagé pour copier le jeu.

**Durée :** environ 30 minutes pour les 5 PC, test compris.

## Étape 1 — Créer la version jouable (une seule fois)

Sur le PC où se trouve le projet Unity :

1. Ouvre le projet dans Unity.
2. Va dans **File → Build Profiles**.
3. Vérifie que les 3 scènes sont dans la liste, dans cet ordre : `MainMenu`, `Salon`, `Main`.
4. Choisis la plateforme **Windows**, puis clique sur **Build**.
5. Choisis un dossier vide, par exemple `GhostAdmin_Build`. Unity y crée le jeu.

Le dossier contient le fichier `.exe` du jeu et plusieurs dossiers et fichiers à côté (par exemple `..._Data` et `UnityPlayer.dll`). **Le jeu a besoin de tout le dossier** : ne copie jamais le `.exe` tout seul.

**Avant le build**, vérifie dans les réglages : **Min Players** sur le NetworkManager et **Hôte Joue Aussi** décoché sur `MainMenuUI` (le PC hôte ne joue pas). Si tu changes un réglage plus tard, il faut refaire le build et le recopier sur les 5 PC.

## Étape 2 — Copier le jeu sur les 5 PC

Sur **chacun des 5 PC** (l'hôte et les 4 joueurs) :

1. Ouvre la session.
2. Copie **tout le dossier** du jeu depuis la clé USB ou le dossier partagé vers `C:\GhostAdmin`. Ce dossier ne doit pas être sur la clé : le jeu doit tourner depuis le disque du PC.
3. Dans ce dossier, clic droit sur le fichier `.exe` du jeu → **Afficher d'autres options** → **Envoyer vers** → **Bureau (créer un raccourci)**.
4. Renomme le raccourci du bureau en **Ghost Admin**.

Tous les PC doivent avoir **exactement la même version** du jeu. Après chaque nouveau build, recopie-le sur les 5 PC, sinon les joueurs risquent de ne pas pouvoir rejoindre.

**Pour la vidéo du grand écran :** copie aussi `GhostAdmin_Comment_jouer.mp4` sur le bureau du PC relié au grand écran.

## Étape 3 — Régler Windows

Ces réglages se font sur **chacun des 5 PC**. Ceux marqués « hôte » sont indispensables sur le PC hôte.

### 1. Se connecter au Wi-Fi et le mettre en « Privé »

1. Clique sur l'icône **Wi-Fi** en bas à droite de l'écran, choisis **CEJEF-BYOD-INF**, coche **Se connecter automatiquement**, puis **Se connecter**.
2. Tape le mot de passe du Wi-Fi (à demander à l'enseignant).
3. Mets le réseau en privé : **Paramètres → Réseau et Internet → Wi-Fi → CEJEF-BYOD-INF** (propriétés) **→ Type de profil réseau → Privé**.
4. Si un câble réseau est encore branché sur le NUC (ancien switch), débranche-le : tous les PC doivent passer par le même Wi-Fi.

En « Public », Windows bloque les connexions entre les PC et les joueurs ne peuvent pas rejoindre l'hôte. Si le choix « Privé » n'est pas proposé (PC gérés par l'école), passe directement au pare-feu et fais le test de l'étape 4.

### 2. Autoriser le jeu dans le pare-feu (hôte)

1. Lance Ghost Admin une première fois et clique sur **Créer un salon**.
2. Windows affiche « Le Pare-feu Windows Defender a bloqué certaines fonctionnalités » : coche **Réseaux privés**, puis clique sur **Autoriser l'accès**. Le mot de passe administrateur peut être demandé.
3. Ferme le jeu.

Fais-le aussi sur les 4 PC joueurs (en cliquant sur **Rejoindre**) si Windows affiche la même fenêtre.

**Si tu as cliqué sur Annuler par erreur :** Panneau de configuration → **Pare-feu Windows Defender** → **Autoriser une application via le Pare-feu** → **Modifier les paramètres** → coche la case **Privé** sur la ligne du jeu. S'il n'est pas dans la liste : **Autoriser une autre application** → **Parcourir** → le `.exe` dans `C:\GhostAdmin`.

### 3. Empêcher la mise en veille (hôte surtout)

**Paramètres → Système → Alimentation** (ou **Alimentation et batterie**) **→ Écran et veille** : mets tout sur **Jamais**. Un PC hôte en veille arrête la partie pour tout le monde.

### 4. Éviter les mises à jour le jour J

**Paramètres → Windows Update → Suspendre les mises à jour** pendant 1 semaine. Sinon, Windows peut redémarrer un PC en pleine journée.

### 5. Le son

Règle le volume à un niveau raisonnable sur les 4 PC joueurs. Le jeu a des bruitages et une musique.

## Étape 4 — Tester avant le jour J

Fais ce test une fois que les 5 PC sont installés, de préférence dans la salle de l'événement et sur son réseau.

1. Sur le PC hôte : lance Ghost Admin → **Créer un salon**. Note l'adresse IP affichée.
2. Sur un PC joueur : lance Ghost Admin, tape l'adresse IP → **Rejoindre**. Le joueur doit apparaître sur l'écran de l'hôte.
3. Recommence avec les 3 autres PC joueurs. Les 4 joueurs doivent apparaître.
4. Les 4 cliquent sur **PRÊT** : la partie doit démarrer toute seule. Joue une partie complète jusqu'au retour au salon.
5. Sur l'hôte, vérifie la vue de la partie (flèches gauche et droite, Espace, Tab).

**Coche ici quand c'est bon :**

- [ ] Les 5 PC lancent le jeu depuis le raccourci du bureau
- [ ] Les 4 PC joueurs rejoignent l'hôte
- [ ] Une partie complète se joue sans problème
- [ ] Le son fonctionne sur les PC joueurs
- [ ] La vidéo s'affiche sur le grand écran (Windows + K) et tourne en boucle

Si un des points ne marche pas, voir la section suivante.

## Problèmes d'installation

| Problème | Solution |
| --- | --- |
| Le jeu ne se lance pas, ou une erreur parle d'un fichier manquant | Le dossier n'a pas été copié en entier. Recopie **tout** le dossier du build dans `C:\GhostAdmin`. |
| Windows affiche « Windows a protégé votre ordinateur » | Clique sur **Informations complémentaires**, puis **Exécuter quand même**. |
| Un PC ne se connecte pas au Wi-Fi | Vérifie le nom (**CEJEF-BYOD-INF**) et le mot de passe (attention aux majuscules). |
| Les joueurs ne trouvent pas l'hôte | Vérifie : les 5 PC sur **CEJEF-BYOD-INF** (et pas sur un autre Wi-Fi), réseau en **Privé** (étape 3.1), jeu autorisé dans le pare-feu de l'hôte (étape 3.2), adresse IP bien tapée. |
| Ça ne marche toujours pas | Certains Wi-Fi d'école empêchent les appareils de communiquer entre eux (« isolation des clients »). Demande au service informatique du CEJEF si c'est le cas sur CEJEF-BYOD-INF et s'il peut autoriser le jeu (Mirror utilise par défaut le port **UDP 7777**, à vérifier sur le Transport du NetworkManager). Solution de secours : revenir au switch qui reliait les NUC. |
| Le jeu saccade ou des joueurs se déconnectent | Le Wi-Fi est peut-être chargé. Rapproche les PC de la borne Wi-Fi, ou branche au moins le PC hôte par câble s'il est sur le même réseau. |
| Un joueur est refusé alors qu'il reste de la place | Tous les PC n'ont pas la même version du jeu. Recopie le dernier build partout. |
| Le jeu ne s'affiche pas en plein écran | Appuie sur **Alt + Entrée**. |
| Le grand écran n'apparaît pas avec Windows + K | Le grand écran doit être allumé, sur la bonne source, et accepter la diffusion sans fil. Sinon, relie le PC avec un câble HDMI. |
