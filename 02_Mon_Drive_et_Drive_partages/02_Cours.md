# Mon Drive et Drive partagés

**Ce que ce cours permet de comprendre :** où « vit » un fichier dans Google Drive, à qui il appartient, et pourquoi c'est la question à se poser avant de créer un fichier pour une équipe.

---

## 1. Le besoin

Une équipe travaille sur un projet. Paul crée le compte rendu de réunion et le budget dans son Google Drive, puis les partage à Léa et Marc. Tout le monde travaille dessus pendant des mois.

Un jour, Paul quitte le projet. Que deviennent le compte rendu et le budget ? Est-ce que l'équipe peut encore les ouvrir ? Qui peut les supprimer ?

La réponse dépend d'une seule question : **à qui appartient le fichier ?** Google Drive offre deux espaces de rangement qui répondent différemment à cette question : **Mon Drive** et les **Drive partagés**.

---

## 2. Mon Drive : les fichiers appartiennent à une personne

### Définition

**Mon Drive** est l'espace personnel de chaque compte Google. Tout compte Google en a un, qu'il soit personnel (adresse en `@gmail.com`) ou professionnel.

La règle de propriété est simple : **« Vous êtes propriétaire des fichiers que vous créez ou importez dans Google Drive. »** (aide Google). Le **propriétaire** est la personne qui a le plus de pouvoir sur le fichier : il peut le partager, le supprimer, et décider de ce que les autres ont le droit de faire.

### Ce que ça implique

- Quand Paul partage un fichier de son Mon Drive à Léa, **le fichier reste à Paul**. Léa a seulement un accès.
- Si Paul supprime le fichier, il va dans sa corbeille. Léa ne peut pas le supprimer, puisqu'elle n'en est pas propriétaire.
- Si Paul quitte le projet, ses fichiers restent dans **son** Drive. L'équipe dépend de lui pour y accéder.

![Propriété dans Mon Drive et dans un Drive partagé](images/propriete.png)

### Changer de propriétaire

Pour qu'un fichier de Mon Drive ne dépende plus d'une personne, on peut **transférer sa propriété** à quelqu'un d'autre.

1. Le fichier doit déjà être partagé avec le futur propriétaire.
2. Dans Drive : clic droit sur le fichier > **Partager** > **Partager**. Dans un Docs, Sheets ou Slides ouvert : bouton **Partager** en haut à droite.
3. À côté du nom de la personne, cliquer sur la flèche, puis **Transférer la propriété**.
4. Entre deux comptes personnels, la personne reçoit un e-mail et doit **accepter**. Tant qu'elle n'a pas accepté, on reste propriétaire. Pour retrouver les fichiers en attente, elle peut chercher `pendingowner:me` dans Drive.
5. Une fois le transfert accepté, l'ancien propriétaire devient **Éditeur**.

**Les limites, à connaître :**
- On ne peut pas transférer un fichier d'un compte **personnel** vers un compte **professionnel ou scolaire**.
- Dans une organisation (compte professionnel), le transfert n'est possible qu'**à l'intérieur de l'organisation**, et la personne n'a pas besoin d'accepter.
- Transférer un **dossier** ne transfère pas les fichiers qu'il contient : on reste propriétaire de ceux-ci.

---

## 3. Le Drive partagé : les fichiers appartiennent à l'équipe

### Définition

Un **Drive partagé** est un espace de stockage commun à une équipe. La phrase clé de l'aide Google : **« Les fichiers d'un Drive partagé appartiennent à une équipe, et non à une personne. »**

Conséquence : **quand un membre quitte l'équipe, les fichiers restent.** C'est exactement ce qui manquait dans l'exemple de Paul.

### Qui peut en créer un ?

C'est le point qui surprend le plus : **les Drive partagés n'existent qu'avec un compte professionnel ou scolaire** (Google Workspace). Un compte Gmail personnel **ne peut pas en créer**.

Même avec un compte professionnel, il faut que l'édition de Google Workspace le permette et que l'administrateur l'autorise. Par défaut, c'est autorisé dans les éditions Business et Enterprise, et désactivé dans les éditions Éducation.

Une personne extérieure à l'organisation (par exemple avec un Gmail) peut être **ajoutée comme membre** d'un Drive partagé, si l'organisation l'autorise.

**Pour savoir si on peut créer un Drive partagé :** sur drive.google.com, dans le menu de gauche, il y a une entrée **Drive partagés**. Si elle n'y est pas, ou si le bouton **Nouveau** n'apparaît pas dedans, le compte ne le permet pas.

### Créer un Drive partagé

1. Sur drive.google.com, à gauche, cliquer sur **Drive partagés**.
2. En haut à gauche, cliquer sur **Nouveau**.
3. Donner un nom, puis **Créer**.
4. Ajouter les membres : **Gérer les membres**, saisir les adresses, choisir le rôle, **Envoyer**.

Les rôles dans un Drive partagé sont détaillés dans le cours sur les droits d'accès.

---

## 4. Comparaison

Le tableau reprend la comparaison officielle de Google :

| Question | Mon Drive | Drive partagé |
|:---|:---|:---|
| Qui est propriétaire des fichiers ? | La personne qui les a créés | L'équipe |
| Qui peut ajouter des fichiers ? | Le propriétaire de Mon Drive | Les membres ayant au moins le rôle Contributeur |
| Qui voit les fichiers ? | Ceux avec qui chaque fichier ou dossier est partagé | Par défaut, tous les membres voient tous les fichiers |
| Si un membre part | Ses fichiers partent avec lui | Les fichiers restent |
| Corbeille | Celle du propriétaire | Chaque Drive partagé a sa propre corbeille |
| Qui peut en avoir ? | Tout compte Google | Seulement les comptes professionnels ou scolaires |

### Et si l'équipe n'a pas de compte professionnel ?

Si tout le monde est en Gmail personnel, il n'y a pas de Drive partagé. La solution de remplacement : **un dossier de projet dans le Mon Drive d'une personne**, partagé à l'équipe.

Il faut alors savoir deux choses :
- le dossier, et tout ce qu'il contient, dépend de la personne qui le possède ;
- un fichier créé **par Léa** dans ce dossier **appartient à Léa**, pas au propriétaire du dossier. Pour regrouper la propriété, il faut transférer les fichiers importants.

---

## 5. Déplacer un fichier vers un Drive partagé

Quand on déplace un de ses fichiers de Mon Drive vers un Drive partagé :
- on en reste le **créateur**, mais on n'en est **plus le propriétaire** : il appartient maintenant à l'équipe ;
- les personnes avec qui il était partagé **directement** gardent leur accès ;
- les personnes qui y avaient accès **parce qu'il était dans un dossier partagé** peuvent **perdre** cet accès. Il faut vérifier après le déplacement.

---

## 6. Sur Mac : Google Drive pour ordinateur

Google propose une application, **Google Drive pour ordinateur**, qui fait apparaître Mon Drive et les Drive partagés dans le **Finder**, comme un disque. On travaille sur les fichiers comme s'ils étaient sur le Mac, et ils se synchronisent avec Google Drive.

C'est pratique pour les fichiers Office (PowerPoint, Word, Excel) qu'on veut ouvrir avec les applications du Mac. Les règles de propriété et de partage sont exactement les mêmes : le Finder montre seulement les mêmes espaces.

---

## À retenir

- **Mon Drive** : les fichiers appartiennent à la personne qui les crée. Partager ne change pas le propriétaire.
- **Drive partagé** : les fichiers appartiennent à l'équipe et restent quand un membre part. Il faut un compte professionnel ou scolaire pour en créer un.
- Avant de créer un fichier pour un projet, la question à se poser est : **à qui ce fichier doit-il appartenir ?**
- Sans Drive partagé, on utilise un dossier de projet partagé, en sachant que chaque fichier appartient à celui qui l'a créé.

---

*Sources : aide officielle Google Drive et Google Workspace (consultée en décembre 2026) — « Qu'est-ce qu'un Drive partagé ? », « Créer un Drive partagé », « Désigner une autre personne comme propriétaire d'un fichier », « Fonctionnement de l'accès aux fichiers dans les Drive partagés ». Les intitulés des menus peuvent changer légèrement d'une version à l'autre.*
