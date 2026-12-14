# Arborescence et nommage — Exercices et corrections

Dans ces exercices, **vous dirigez le projet** et fixez les règles de rangement de l'équipe.

Chaque exercice a trois blocs : 📝 **Énoncé**, ✅ **Résolution**, 💡 **Explication**.

---

## Exercice 1 — Le tri des dates

📝 **Énoncé**

Voici quatre noms de fichiers :
- `15-01-2026 Comité`
- `02-03-2026 Comité`
- `20-12-2025 Comité`
- `05-02-2026 Comité`

1. Dans quel ordre Drive les affiche-t-il, trié par nom ?
2. Renommer ces fichiers pour que le tri par nom donne l'ordre chronologique.

✅ **Résolution**

1. Ordre alphabétique : `02-03-2026`, `05-02-2026`, `15-01-2026`, `20-12-2025`. Ce n'est pas l'ordre chronologique.
2. `2025-12-20_Comité`, `2026-01-15_Comité`, `2026-02-05_Comité`, `2026-03-02_Comité`.

💡 **Explication**

Le tri alphabétique compare d'abord le premier caractère, puis le deuxième, etc. Avec la date au format jour-mois-année, il compare d'abord les jours. Avec le format année-mois-jour, il compare d'abord les années, puis les mois, puis les jours : c'est exactement l'ordre chronologique.

---

## Exercice 2 — Où ranger ?

📝 **Énoncé**

Avec la structure `00_Pilotage / 01_Livrables / 02_Travail / 03_Ressources / 99_Archives`, où ranger :
1. le compte rendu de la réunion d'équipe de lundi ;
2. un article de presse utile pour le projet ;
3. la présentation remise au client la semaine dernière ;
4. le brouillon du prochain rapport ;
5. les documents d'une phase du projet terminée il y a un an.

✅ **Résolution**

1. `00_Pilotage`.
2. `03_Ressources`.
3. `01_Livrables`.
4. `02_Travail`.
5. `99_Archives`.

💡 **Explication**

Chaque dossier répond à une question simple : est-ce que ça sert à **piloter**, est-ce que c'est **remis**, est-ce que c'est **en cours**, est-ce que c'est **consulté**, est-ce que c'est **terminé** ? Si un fichier ne rentre dans aucune case, c'est souvent que la structure doit être ajustée pour ce projet.

---

## Exercice 3 — Copie ou raccourci ?

📝 **Énoncé**

Le fichier « Tarifs 2026 » est rangé dans le projet Alpha. Il doit aussi apparaître dans le dossier du projet Beta. Un membre de l'équipe propose d'en faire une copie dans Beta.

1. Quel problème cela va-t-il poser ?
2. Que faire à la place ?
3. Les membres du projet Beta qui n'ont pas accès au projet Alpha pourront-ils ouvrir le fichier ?

✅ **Résolution**

1. Il y aura **deux fichiers indépendants** : une mise à jour des tarifs dans l'un ne sera pas faite dans l'autre.
2. Créer un **raccourci** dans Beta : clic droit > **Organiser** > **Ajouter un raccourci**, choisir Beta dans **Tous les emplacements**, puis valider.
3. **Pas forcément** : un raccourci ne donne aucun droit. Il faut leur partager le fichier d'origine.

💡 **Explication**

Un raccourci garantit qu'il n'existe qu'une seule version. Mais il faut penser aux droits séparément, car le raccourci ne les modifie pas.

---

## Exercice 4 — Trop de « final »

📝 **Énoncé**

Un dossier contient `Rapport.docx`, `Rapport v2.docx`, `Rapport final.docx` et `Rapport final OK.docx`, tous au format Google Docs. Comment éviter cette situation ?

✅ **Résolution**

Garder **un seul fichier**, `AAAA-MM-JJ_Projet_Rapport`, et utiliser l'**historique des versions** : on nomme la version importante, par exemple « Version envoyée au client ».

💡 **Explication**

Google Docs garde automatiquement les versions successives d'un fichier. Créer un nouveau fichier à chaque version, c'est refaire à la main, en moins bien, ce que l'outil fait déjà. Le fonctionnement de l'historique est détaillé dans le cours sur le travail à plusieurs.

---

## Exercice 5 — La recherche

📝 **Énoncé**

Écrire la recherche Drive qui trouve :
1. tous les tableurs ;
2. les fichiers dont on est propriétaire, modifiés depuis le 1ᵉʳ janvier 2026 ;
3. les fichiers dont le nom contient « Compte-rendu ».

✅ **Résolution**

1. `type:spreadsheet`
2. `owner:me after:2026-01-01`
3. `title:"Compte-rendu"`

💡 **Explication**

Les opérateurs se combinent en les séparant par une espace. La recherche est d'autant plus efficace que les noms suivent une convention.
