    # Pierre - Papier - Ciseaux

    Jeu **Pierre-Papier-Ciseaux** jouable directement dans le navigateur contre l'ordinateur, réalisé en **HTML, CSS et JavaScript** natif.

    ## Fonctionnalités

    - Trois choix interactifs : **Pierre**, **Papier** et **Ciseaux** (`#btn-pierre`, `#btn-papier`, `#btn-ciseaux`).
    - Choix aléatoire de l'ordinateur à chaque manche via `Math.random()`.
    - Affichage immédiat du coup de l'ordinateur et du verdict (*Égalité !*, *Bravo, vous avez gagné !*, ou *Perdu, l'ordinateur gagne !*).
    - Bouton **Rejouer** (`#btn-rejouer`) pour effacer le résultat et lancer une nouvelle manche.
    - Interface responsive et centrée avec fond dégradé et effets au survol.

    ## Règles du jeu

    - La **pierre** bat les **ciseaux**.
    - Le **papier** bat la **pierre**.
    - Les **ciseaux** battent le **papier**.
    - Deux choix identiques donnent une **égalité**.

    ## Structure du projet

    ```text
    pierre-feuille-ciseaux/
    ├── index.html    # Structure de la page et boutons de jeu
    ├── styled.css    # Mise en page, dégradé et transitions
    ├── sc1.js        # Logique du jeu et gestion des événements
    └── README.md
    ```

    ## Utilisation

    Aucune installation ni dépendance requise :

    1. Cloner le dépôt :
       ```bash
       git clone https://github.com/ctlmr1/pierre-feuille-ciseaux.git
       cd pierre-feuille-ciseaux
       ```
    2. Ouvrir `index.html` dans un navigateur.

    ## Technologies

    - **HTML5**
    - **CSS3** (Flexbox, `linear-gradient`, transitions)
    - **JavaScript** (manipulation du DOM, `addEventListener`)

    ## Contributeurs

    - **Marouan** ([@ctlmr1](https://github.com/ctlmr1)) — Structure HTML (`index.html`) et styles CSS (`styled.css`).
    - **Adam Barkani** ([@adambarkani](https://github.com/adambarkani)) — Logique JavaScript (`sc1.js`).
