# Journal des versions

## 1.3.3, 30 décembre 2026

- L'icône du site s'affiche enfin dans l'onglet du navigateur et dans les favoris. Le fichier contenait depuis l'origine une erreur qui le faisait rejeter par les navigateurs.

## 1.3.2, 30 décembre 2026

- Les liens de langue (FR, EN, DE, IT) portent de nouveau le nom qui est affiché, ce dont ont besoin les personnes qui pilotent leur navigateur à la voix. Le nom complet de la langue apparaît en infobulle.
- Sur la page Traduction, les liens vers valaistraductions.ch et LinkedIn sont en gras, comme les autres liens du texte : on voit maintenant qu'ils sont cliquables.

## 1.3.1, 30 décembre 2026

- Les plus petits textes (étiquettes, références des livres, numéros des cartes) passent de 10 à 11 px. Le numéro de chaque carte reste lisible sur les photos claires, dans les deux thèmes.
- En thème clair, la barre de défilement est claire elle aussi, et le fond retrouve le léger grain du thème sombre.
- Si votre appareil est réglé pour réduire les animations, le site n'anime plus rien : ni l'arrivée des éléments, ni le défilement doux, ni les zooms au survol.
- Sur écran tactile, une carte ne reste plus colorée après avoir été touchée.
- En page d'accueil, l'année affichée au-dessus du titre suit le calendrier.
- Ménage : la page de secours à la racine est de nouveau identique à l'accueil anglais, et un fichier vide inutilisé est supprimé.

## 1.3.0, 30 décembre 2026

- Nouvelle page Protection des données, dans les quatre langues, accessible depuis le pied de chaque page. Elle dit ce que le site collecte lors d'une visite, pourquoi, et quels sont vos droits.
- Sur cette page, un bouton permet de refuser la mesure d'audience (Google Analytics) dans son navigateur. Une fois la mesure désactivée, plus rien n'est envoyé à Google.
- Les polices de caractères viennent maintenant du site lui-même, et non plus des serveurs de Google. L'apparence ne change pas.

## 1.2.0, 30 décembre 2026

- Les pages se chargent plus vite : les photos pèsent presque moitié moins, et le navigateur garde les images un mois en mémoire au lieu de les redemander.
- Un lien vers noth.ch partagé dans une messagerie ou sur un réseau social s'affiche avec une image du site.
- Le site a son icône sur l'écran d'accueil d'un iPhone ou d'un iPad, et dans les programmes qui ne lisaient pas l'ancienne.
- En thème clair, la couleur d'accent et les petits textes gris sont un peu plus foncés, donc plus lisibles, surtout sur les fiches des livres.
- Les lecteurs d'écran et le clavier s'y retrouvent mieux : titres dans l'ordre, zone de contenu principal, langues annoncées par leur nom, bouton de thème traduit qui indique son état, un seul lien par carte.
- Sur grand écran, l'infobulle d'une icône s'affiche en entier, par-dessus la carte voisine. Elle apparaît aussi quand on atteint l'icône au clavier.
- La langue active, en haut à droite, s'affiche dans un vrai caractère gras.
- Les moteurs de recherche reçoivent la liste des pages du site et quelques informations sur son auteur.

## 1.1.0, 30 décembre 2026

- Sur téléphone, la page d'accueil et la page Randonnée tiennent dans la largeur de l'écran : elles ne glissent plus de côté, et les deux livres s'affichent l'un sous l'autre.
- Sur grand écran, le texte des pages de détail se lit dans une colonne centrée plus étroite, d'environ 70 caractères par ligne. Les images et les livres gardent toute la largeur.
- Les autres langues, en haut à droite, sont plus espacées et plus faciles à toucher du doigt.
- Le site s'ouvre toujours en connexion chiffrée (https) et sous une seule adresse, noth.ch, sans le préfixe www.
- Chaque page indique aux moteurs de recherche ses versions dans les quatre langues. L'onglet de la page d'accueil affiche maintenant le nom Philippe Noth et les quatre centres d'intérêt, plus seulement noth.ch.
- Les infobulles des icônes (sites et réseaux sociaux) n'apparaissent plus qu'à la souris, sur grand écran : sur téléphone, elles élargissaient la page.

## 1.0.1, 24 décembre 2026

- Le pied de chaque page indique la version du site et son année, à la place de la date de mai 2026.

## 1.0.0, 21 décembre 2026

Première version numérotée du site : c'est la base pour les suivantes.

- Le site présente quatre centres d'intérêt, chacun avec sa page : traduction et langues, voyage et photographie, randonnée et nature, IA, informatique et mathématiques.
- Il existe en anglais, en français, en allemand et en italien. Le serveur ouvre directement la langue du navigateur, et l'anglais par défaut.
- Un bouton dans l'en-tête passe du thème sombre au thème clair. Le choix est gardé d'une visite à l'autre.
- Les liens entre les pages fonctionnent aussi quand on ouvre le site depuis un disque, sans serveur.
- Tout ce qui va sur le serveur est réuni dans le dossier `site`.
