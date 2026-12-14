# Les droits d'accès dans Google Drive

**Ce que ce cours permet de comprendre :** qui peut voir, commenter ou modifier un fichier, comment ces droits se transmettent d'un dossier à son contenu, et ce que change le partage par lien.

---

## 1. Le besoin

On partage un document « pour que ce soit plus simple », en donnant à tout le monde le droit de le modifier, ou en envoyant un lien ouvert. Quelques semaines plus tard, un paragraphe a disparu, le document circule chez des personnes extérieures au projet, et on ne sait plus qui peut faire quoi.

Pour maîtriser ses partages, il faut comprendre trois choses :
1. les **rôles** : ce que chaque personne a le droit de faire ;
2. l'**héritage** : comment les droits d'un dossier s'appliquent à tout ce qu'il contient ;
3. l'**accès général** : ce que permet un lien.

---

## 2. Les rôles

### Définition

Quand on partage un fichier ou un dossier avec une personne, on lui donne un **rôle**. Il en existe trois :

![Les trois rôles](images/roles.png)

| Rôle | Ce qu'il permet |
|:---|:---|
| **Lecteur** | Afficher le fichier. Dans un dossier : ouvrir les fichiers qu'il contient. Ne peut ni modifier, ni commenter, ni partager. |
| **Commentateur** | Tout ce que fait le lecteur, plus ajouter des **commentaires** et des **suggestions**. Ne peut pas modifier le texte directement, ni partager. |
| **Éditeur** | Tout ce que fait le commentateur, plus **modifier**. Dans un dossier : ajouter, déplacer, supprimer des fichiers. **Par défaut, un éditeur peut aussi partager** et changer les autorisations. |

Au-dessus de ces trois rôles, il y a le **propriétaire** (voir le cours sur Mon Drive et les Drive partagés).

### Partager avec une personne

1. Clic droit sur le fichier ou le dossier > **Partager** (ou bouton **Partager** en haut à droite d'un Docs, Sheets, Slides ouvert).
2. Saisir l'adresse e-mail de la personne, ou d'un groupe.
3. Choisir le rôle : **Lecteur**, **Commentateur** ou **Éditeur**.
4. Laisser ou décocher **Envoyer une notification**, puis **Envoyer**.

### Deux réglages à connaître

Dans la fenêtre **Partager**, l'icône **Paramètres** (la roue dentée) donne accès à deux réglages. **Par défaut, les deux sont cochés.**

- **« Autoriser les éditeurs à modifier les autorisations et à partager »** : coché, chaque éditeur peut inviter d'autres personnes et changer leurs rôles, sans demander au propriétaire. Pour rester seul à décider qui entre, on le décoche.
- **« Personnes autorisées à accéder à des contenus, les télécharger, les copier et les imprimer »** : quand la case **Commentateurs et lecteurs** est cochée, ceux qui n'ont qu'un accès en lecture peuvent quand même télécharger le fichier, l'imprimer et copier son texte, donc en garder une copie hors de Drive. Pour qu'ils puissent seulement consulter, on la décoche.

### Le bon réflexe : le rôle le plus bas qui suffit

On donne à chaque personne **le rôle minimal dont elle a besoin** :
- quelqu'un qui doit seulement lire un livrable : **Lecteur** ;
- quelqu'un qui relit et propose des corrections : **Commentateur** (il pourra faire des suggestions, que l'auteur acceptera ou non) ;
- quelqu'un qui écrit avec nous : **Éditeur**.

---

## 3. L'héritage des droits

### Définition

**Hériter**, ici, veut dire recevoir automatiquement les droits du dossier dans lequel on se trouve. L'aide Google le dit ainsi : **« Lorsque vous partagez un dossier, tous les fichiers et sous-dossiers qu'il contient héritent des mêmes autorisations de partage. »**

![L'héritage des droits](images/heritage.png)

### Ce que ça implique

- **Partager un dossier suffit** : tout ce qu'on y range ensuite, y compris dans les sous-dossiers, est partagé avec les mêmes personnes, avec les mêmes rôles. On n'a pas à partager chaque fichier.
- **On ne peut pas donner moins de droits sur un fichier que sur son dossier.** Si Léa est Éditeur du dossier, on ne peut pas la mettre Lecteur d'un fichier de ce dossier.
- **On peut en donner plus** : on peut partager un fichier du dossier à une personne qui n'a pas accès au dossier, ou donner à quelqu'un un rôle plus élevé sur un seul fichier.

### Couper l'héritage d'un dossier : « Limiter l'accès »

Pour un **dossier**, on peut couper l'héritage. Dans **Partager** > **Paramètres** (la roue dentée), on active **« Limiter l'accès à [nom du dossier] »**, puis **Retour**.

- Seuls le **propriétaire** et les personnes **ajoutées directement sur ce dossier** peuvent alors l'ouvrir.
- Les personnes qui y avaient accès **par le dossier du dessus** passent dans une rubrique **Accès supprimé** de la fenêtre de partage. Elles voient le dossier **grisé** et ne peuvent pas l'ouvrir. On peut en rajouter une avec **Ajouter**, en choisissant son rôle.
- Ce réglage n'existe **que pour les dossiers**. Pour protéger un fichier seul, on le met dans un sous-dossier à accès limité, ou on le range dans un autre dossier, partagé à moins de monde.
- Dans Mon Drive, il peut être activé par le propriétaire, et par les éditeurs si « Autoriser les éditeurs à modifier les autorisations et à partager » est coché.

C'est pour ça que l'arborescence (voir le cours suivant) et les droits vont ensemble : **on range les fichiers selon qui doit y avoir accès**.

### Dans un Drive partagé

Le principe est le même, un cran au-dessus : les membres du Drive partagé ont accès à tous ses dossiers. Seuls les **administrateurs** du Drive partagé peuvent activer « Limiter l'accès » sur un de ses dossiers.

---

## 4. L'accès général : partager par lien

### Définition

En bas de la fenêtre **Partager**, la rubrique **Accès général** règle ce qui se passe pour les personnes qui n'ont pas été ajoutées nommément. Trois options :

| Option | Qui peut ouvrir le fichier |
|:---|:---|
| **Limité** | Seulement les personnes ajoutées nommément. Quelqu'un d'autre qui reçoit le lien ne peut pas l'ouvrir : il doit demander l'accès. C'est le réglage le plus sûr. |
| **Votre organisation** *(comptes professionnels uniquement)* | Tous les membres de l'organisation qui ont le lien. |
| **Tous les utilisateurs disposant du lien** | N'importe qui sur Internet qui a le lien, **même sans compte Google**. |

Quand on choisit une option ouverte, on choisit aussi le rôle donné par le lien (Lecteur, Commentateur ou Éditeur).

### Le risque du lien ouvert

Un lien ouvert ne vérifie pas **qui** ouvre le fichier. Si le lien est transféré, copié dans un e-mail ou une messagerie, toute personne qui le reçoit peut ouvrir le fichier. Les personnes non connectées apparaissent alors sous des **noms d'animaux anonymes** dans le document.

**Règle d'usage :** on garde **Limité** pour tout ce qui est interne au projet, et on réserve « Tous les utilisateurs disposant du lien » aux documents destinés à l'extérieur, en **Lecteur**.

---

## 5. Vérifier et nettoyer les accès

**Voir qui a accès à un fichier :** clic droit > **Partager**. La fenêtre liste les personnes et leur rôle, et l'accès général. Pour retirer une personne ou changer son rôle, cliquer sur la flèche à côté de son nom.

**Retrouver ses fichiers trop ouverts** grâce à la recherche de Drive :
- `sharedwith:public` : les fichiers accessibles à tous ceux qui ont le lien ;
- `sharedwith:external` : les fichiers partagés en dehors de l'organisation ;
- `owner:me` : les fichiers dont on est propriétaire.

Ces critères se combinent, par exemple `owner:me sharedwith:public`.

**Donner un accès temporaire** *(comptes professionnels ou scolaires uniquement)* : dans **Partager**, flèche à côté du nom > **Ajouter une date d'expiration**. Pour un dossier, cette option n'existe que pour le rôle Lecteur.

---

## 6. Les rôles dans un Drive partagé

Dans un Drive partagé, les membres ont un rôle sur **tout** le Drive partagé. Il y en a cinq :

| Rôle | Ce qu'il ajoute au rôle précédent |
|:---|:---|
| **Lecteur** | Consulter les fichiers. |
| **Commentateur** | Commenter. |
| **Contributeur** | Créer et modifier des fichiers, en ajouter depuis Mon Drive, partager des fichiers. |
| **Gestionnaire de contenu** | Déplacer et mettre à la corbeille des fichiers et des dossiers, partager des dossiers. |
| **Administrateur** | Gérer les membres et leurs rôles, supprimer définitivement, renommer ou supprimer le Drive partagé. |

*(Selon les pages de l'aide Google, le rôle le plus élevé apparaît sous le nom « Administrateur » ou « Responsable ».)*

Quand on ajoute un membre, son rôle par défaut est **Gestionnaire de contenu**. On peut le baisser au moment de l'ajout.

---

## À retenir

- Trois rôles : **Lecteur** (voir), **Commentateur** (voir et commenter), **Éditeur** (modifier et, par défaut, partager).
- On donne le **rôle le plus bas qui suffit**, et on peut empêcher les éditeurs de partager.
- Les droits d'un dossier sont **hérités** par tout son contenu. Sur un fichier, on ne peut pas donner moins que sur son dossier ; un dossier peut être sorti de l'héritage avec **« Limiter l'accès »**.
- L'accès général **Limité** est le réglage sûr. Un lien « Tous les utilisateurs disposant du lien » ouvre le fichier à quiconque reçoit le lien.

---

*Sources : aide officielle Google Drive et Google Workspace (consultée en décembre 2026) — « Partager des fichiers et des dossiers dans Google Drive et gérer les accès », « Fonctionnement de l'accès aux fichiers dans les Drive partagés », « Créer un Drive partagé », « Rechercher des fichiers dans Google Drive ». Les intitulés peuvent changer légèrement d'une version à l'autre.*
