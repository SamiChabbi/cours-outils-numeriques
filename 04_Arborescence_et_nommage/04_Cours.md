# Arborescence et nommage des fichiers

**Ce que ce cours permet de comprendre :** ce qu'est une arborescence, comment la concevoir pour qu'on y retrouve un fichier sans le chercher, comment nommer les fichiers pour qu'ils se classent tout seuls, et comment éviter les doublons.

---

## 1. Le besoin

Dans un projet à plusieurs, chacun range à sa façon. On retrouve le même document à trois endroits, sous trois noms (« Budget », « Budget v2 », « Budget final »), et personne ne sait lequel est le bon. Pour retrouver un fichier, on finit par le redemander par e-mail.

Ranger ne dépend pas de l'outil : c'est une **méthode**. Elle repose sur trois notions : l'**arborescence**, la **convention de nommage** et le **fichier unique**.

---

## 2. L'arborescence

### Définition

Une **arborescence** est l'organisation des dossiers les uns dans les autres. On l'appelle ainsi parce qu'elle a la forme d'un **arbre** :
- tout en haut, un dossier de départ, la **racine** (ici, le dossier du projet) ;
- chaque dossier peut contenir des fichiers et d'autres dossiers, ses **sous-dossiers** ;
- le **chemin** d'un fichier est la suite des dossiers qu'il faut ouvrir pour l'atteindre.

![Une arborescence de projet](images/arbre.png)

Dans Google Drive, le chemin s'affiche en haut de la page, sous la barre de recherche : on peut cliquer sur chaque dossier du chemin pour y remonter.

### Concevoir une arborescence : trois principes

**Principe 1 — La même structure pour tous les projets.** Si chaque projet est organisé de la même façon, on sait où chercher sans réfléchir. Exemple de structure :

| Dossier | Ce qu'on y range |
|:---|:---|
| `00_Pilotage` | ce qui sert à diriger le projet : feuille de route, budget, comptes rendus de réunion |
| `01_Livrables` | ce qui est remis : rapports, présentations finales |
| `02_Travail` | les documents en cours d'écriture |
| `03_Ressources` | ce qu'on consulte : sources, articles, données, modèles |
| `99_Archives` | ce qui n'est plus actif mais qu'on garde |

Ce n'est pas la seule structure possible : l'important est d'en choisir une et de la garder partout.

**Principe 2 — Peu de niveaux.** Au-delà de trois ou quatre niveaux de sous-dossiers, on ne sait plus où on a mis les choses. Une arborescence large et peu profonde se parcourt plus vite qu'une arborescence étroite et profonde.

**Principe 3 — Ranger selon qui doit avoir accès.** Les droits d'un dossier sont **hérités** par tout ce qu'il contient (voir le cours sur les droits d'accès). On regroupe donc dans un même dossier les fichiers qui doivent être vus par les mêmes personnes. Un fichier confidentiel va dans un dossier à part.

### Pourquoi des numéros devant les noms de dossiers ?

Drive classe les dossiers par **ordre alphabétique**. Les chiffres passant avant les lettres, `00_`, `01_`, `02_`… imposent l'ordre qu'on veut, au lieu de l'ordre alphabétique des mots. `99_Archives` se retrouve toujours en dernier.

---

## 3. La convention de nommage

### Définition

Une **convention de nommage** est une règle fixée à l'avance pour écrire le nom des fichiers. Tout le monde l'applique, ce qui permet de savoir ce que contient un fichier sans l'ouvrir, et de le retrouver en tapant son nom.

### Un exemple de convention

`AAAA-MM-JJ_Projet_Objet`, par exemple `2026-02-03_Alpha_Compte-rendu-comite`.

- **La date d'abord, au format année-mois-jour.** C'est le seul format pour lequel l'ordre alphabétique est aussi l'ordre **chronologique** : l'année d'abord, puis le mois, puis le jour.
- **Le projet**, pour reconnaître le fichier même hors de son dossier (dans une pièce jointe, dans les résultats d'une recherche).
- **L'objet** : ce que contient le fichier, en quelques mots.

![Pourquoi la date en AAAA-MM-JJ](images/tri_dates.png)

À gauche, avec des dates au format jour-mois-année, le tri alphabétique mélange les mois et les années. À droite, avec le format année-mois-jour, le tri alphabétique donne l'ordre chronologique.

### Ce qu'on évite dans un nom

- **« final », « v2 », « définitif »** : avec Google Docs, Sheets et Slides, les versions successives sont gardées dans l'**historique des versions** d'un seul fichier (voir le cours sur le travail à plusieurs). On n'a pas besoin d'un nouveau fichier par version.
- **Les noms vagues** (« Document sans titre », « Notes », « Divers ») : on ne sait pas ce qu'ils contiennent.

---

## 4. Le fichier unique : les raccourcis

### Le problème des copies

Quand un même fichier doit apparaître à deux endroits (par exemple un budget utile à deux projets), on est tenté d'en faire une **copie**. On a alors deux fichiers indépendants : on modifie l'un, l'autre n'est plus à jour. C'est ainsi que naissent les doublons.

### Un fichier, un seul emplacement

Dans Google Drive, **un fichier n'a qu'un seul emplacement d'origine**. Google a d'ailleurs supprimé l'ancienne possibilité de placer un fichier dans plusieurs dossiers à la fois : les emplacements en trop ont été remplacés par des raccourcis.

### Définition : le raccourci

Un **raccourci** est, selon l'aide Google, **« un lien qui renvoie vers un fichier ou un dossier »**. Il apparaît dans un dossier comme un fichier, avec une petite flèche sur son icône. L'ouvrir ouvre le fichier d'origine : il n'y a qu'**une seule version**, toujours à jour.

**Créer un raccourci :** clic droit sur le fichier > **Organiser** > **Ajouter un raccourci**. Dans la fenêtre qui s'ouvre (onglets **Suggestions**, **Suivis**, **Tous les emplacements**), choisir le dossier où il doit apparaître, puis valider. Dans Chrome, on peut aussi copier le fichier (Ctrl+C) puis coller un raccourci dans le dossier voulu (Ctrl+Maj+V).

**Ce qu'un raccourci ne fait pas : il ne donne aucun droit.** Les autorisations du fichier d'origine ne changent pas. Une personne qui voit le raccourci dans un dossier mais qui n'a pas accès au fichier d'origine devra demander l'accès.

**Les fichiers des autres :** la section **Partagés avec moi** de Drive contient les fichiers que d'autres nous ont partagés. Ils ne sont rangés nulle part dans notre arborescence. Pour les y retrouver, on leur ajoute un raccourci dans le bon dossier de projet.

---

## 5. Retrouver sans ranger : la recherche

Une bonne arborescence ne remplace pas la recherche, elle la complète. La barre de recherche de Drive accepte des **filtres** (Type, Contact, Modifié) et des **opérateurs** :

| Opérateur | Ce qu'il cherche | Exemple |
|:---|:---|:---|
| `title:` | un mot dans le nom | `title:"compte-rendu"` |
| `type:` | un type de fichier | `type:spreadsheet`, `type:document` |
| `owner:` | le propriétaire | `owner:me` |
| `after:` / `before:` | la date de modification | `after:2026-01-01` |
| `" "` | une expression exacte | `"comité de pilotage"` |
| `-` | exclure un mot | `budget -archive` |

Une convention de nommage rend la recherche efficace : si tous les comptes rendus contiennent « Compte-rendu » dans leur nom, `title:"Compte-rendu"` les retrouve tous.

---

## À retenir

- Une **arborescence** est l'organisation des dossiers en arbre. On garde la **même structure** pour tous les projets, avec **peu de niveaux**, et on range **selon qui doit avoir accès**.
- Une **convention de nommage** fixe la forme des noms. La date au format **AAAA-MM-JJ** classe les fichiers dans l'ordre chronologique.
- Pas de « final » ni de « v2 » : les versions sont dans l'**historique des versions**.
- Un fichier a **un seul emplacement**. Pour le faire apparaître ailleurs, on crée un **raccourci**, pas une copie.

---

*Sources : aide officielle Google Drive (consultée en décembre 2026) — « Découvrir comment les raccourcis remplacent les fichiers et dossiers stockés à plusieurs emplacements », « Rechercher des fichiers et des dossiers grâce aux raccourcis Google Drive », « Rechercher des fichiers dans Google Drive ». La structure de dossiers et la convention de nommage sont des exemples de méthode, pas des règles de Google.*
