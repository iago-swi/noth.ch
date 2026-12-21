# Organisation des fichiers d'un projet de site web

Ce document décrit le rangement de ce projet. Il reprend le modèle commun à mes projets de site en HTML, CSS et JavaScript sans étape de construction, avec les adaptations propres à noth.ch signalées par **noth.ch :**.

## L'arborescence

```
noth.ch/
├── site/                  Le site. Ce dossier, et lui seul, va sur le serveur.
├── assets/                Tout ce que je fournis. Ne va jamais sur le serveur.
│   └── images/            Images et illustrations d'origine (Midjourney, Nanobanana…)
├── archive/               Ce qui ne sert plus : notes, pistes abandonnées, maquettes
├── docs/                  Captures d'écran du README et wireframes (sur GitHub, pas sur le serveur)
├── CHANGELOG.md           Journal des versions, la plus récente en haut
├── PROJECT_STRUCTURE.md   Ce document
├── README.md              Présentation du projet sur GitHub
├── VERSIONING.md          Numérotation et publication des versions
├── design-system.md       Référence visuelle du site (couleurs, typographie, espacements)
├── CLAUDE.md, AGENTS.md   Consignes pour les agents de code (Claude Code, Codex)
├── LICENSE                Licence du code et droits sur le contenu
└── .gitignore             Ce qui ne doit pas être publié sur GitHub : assets/ et les fichiers de test
```

**noth.ch :** par rapport au modèle, la racine garde aussi `docs/`, `VERSIONING.md`, `design-system.md`, `CLAUDE.md`, `AGENTS.md` et `LICENSE`. GitHub et les agents de code cherchent ces fichiers à la racine, et le README a besoin des captures de `docs/`, qui ne peuvent pas aller dans `assets/` puisque ce dossier n'est pas publié sur GitHub. Il n'y a pas de dossier `versions/` (voir plus bas).

## Les règles

### `site/` : ce qui est en ligne

- C'est l'équivalent du dossier `dist` d'une application. Comme il n'y a pas d'étape de construction, on travaille directement dedans.
- Mettre en ligne, c'est copier **le contenu** de `site/` à la racine du domaine. Rien d'autre du projet ne doit être envoyé.
- Tous les liens internes sont relatifs, pour que le site fonctionne aussi dans un sous-dossier ou ouvert depuis le disque.
- **noth.ch :** seule exception, `404.html` garde des liens qui commencent par `/` (`/css/style.css`). Le serveur l'affiche à n'importe quelle profondeur (par exemple pour `/fr/page-inexistante`), et des liens relatifs y casseraient la mise en page.
- Contenu :

```
site/
├── index.html             Page d'entrée (ici, une copie de l'accueil anglais, montrée quand la redirection ne s'applique pas)
├── 404.html               Page des adresses introuvables
├── .htaccess              Réglages du serveur (ici, la redirection selon la langue du navigateur et la page 404)
├── fr/  en/  de/  it/     Un dossier par langue, avec les mêmes pages dans chacun
├── css/                   Feuille de style
├── js/                    Scripts (ici, un fichier vide : les scripts sont dans les pages)
└── images/                Images du site, favicon compris, déjà réduites et sans données personnelles
```

- Un site en une seule langue n'a pas de dossiers de langue : ses pages sont directement dans `site/`.

### `assets/` : ce que je fournis

- Ce dossier n'est jamais publié, ni sur le serveur ni sur GitHub.
- C'est un dépôt. Les fichiers y restent tels que je les ai donnés : on ne les modifie pas et on ne les renomme pas.
- Un sous-dossier par type de source. Si un nouveau type arrive (photos, textes, vidéos, polices), il reçoit son propre sous-dossier.
- Les originaux peuvent contenir des données personnelles (coordonnées GPS des photos, traces qui partent du domicile). Les images du site sont des copies réduites et nettoyées, enregistrées dans `site/images/`.

### Les versions publiées

- À chaque version visible par les visiteurs : une entrée dans `CHANGELOG.md`.
- Numérotation : MAJEUR.MINEUR.CORRECTIF.
- **noth.ch :** le projet est sur GitHub, donc les étiquettes (tags `vX.Y.Z`) et les publications (releases) GitHub jouent le rôle de copies figées : il n'y a pas de dossier `versions/`. Pour revenir à une version, on récupère son étiquette. La façon de publier est décrite dans `VERSIONING.md`.

### `archive/` : ce qui ne sert plus

- Tout ce qu'on garde pour mémoire sans en avoir besoin. Le projet doit fonctionner si on supprime ce dossier.
- Un fichier `LISEZ-MOI.txt` y explique ce que contient chaque sous-dossier ou fichier.

### La racine du projet

- Elle ne contient que les dossiers et les documents ci-dessus. Aucun fichier de travail n'y traîne.
- Les fichiers temporaires (essais, captures de contrôle, scripts jetables) vivent hors du projet ou sont supprimés à la fin de la tâche.

## Pour démarrer un nouveau projet

1. Créer `site/` et `assets/` avec ses sous-dossiers utiles.
2. Copier ce document et créer un `CHANGELOG.md` vide.
3. Déposer les sources dans `assets/`, puis construire le site dans `site/`.
4. À la première mise en ligne : version 1.0, entrée dans le journal, puis copie dans `versions/v1.0`, ou étiquette et publication si le projet est sur GitHub.
