# Les droits d'accès — Exercices et corrections

Dans ces exercices, **vous dirigez le projet** et vous décidez qui accède à quoi.

Chaque exercice a trois blocs : 📝 **Énoncé**, ✅ **Résolution**, 💡 **Explication**.

---

## Exercice 1 — Choisir le bon rôle

📝 **Énoncé**

Pour chaque personne, quel rôle lui donnez-vous sur le document « Rapport de projet » ?
1. Un membre du comité de direction, qui doit seulement le lire avant la réunion.
2. Une collègue qui relit et propose des corrections, que l'auteur veut valider une par une.
3. Le co-auteur, qui rédige la moitié du rapport.

✅ **Résolution**

1. **Lecteur**.
2. **Commentateur**.
3. **Éditeur**.

💡 **Explication**

La relectrice n'a pas besoin du rôle Éditeur : en Commentateur, elle peut faire des **suggestions**, que l'auteur accepte ou refuse. S'il lui donnait le rôle Éditeur, ses modifications s'appliqueraient directement, sans validation.

---

## Exercice 2 — L'héritage

📝 **Énoncé**

Le dossier « Projet Alpha » est partagé à Léa en Éditeur. Il contient un sous-dossier « Livrables », qui contient « Rapport.docx ».

1. Quel est le rôle de Léa sur « Rapport.docx » ?
2. On veut que Léa puisse seulement lire « Rapport.docx ». Peut-on la mettre Lecteur sur ce fichier ?
3. Que faire, alors ?

✅ **Résolution**

1. **Éditeur** : le droit est hérité du dossier « Projet Alpha », à travers « Livrables ».
2. **Non** : on ne peut pas donner moins de droits sur un fichier que sur son dossier.
3. Trois solutions : mettre « Rapport.docx » dans un **sous-dossier** dont on **limite l'accès** (Partager > Paramètres > « Limiter l'accès à… »), puis y ajouter Léa en Lecteur ; ou le ranger **dans un autre dossier**, que Léa n'a pas en Éditeur ; ou baisser le rôle de Léa **sur le dossier**.

💡 **Explication**

Les droits descendent du dossier vers tout son contenu. On ne peut pas restreindre un fichier seul, mais on peut sortir un **dossier** de l'héritage : c'est le rôle de « Limiter l'accès ».

---

## Exercice 3 — Donner plus sur un seul fichier

📝 **Énoncé**

Marc n'a aucun accès au dossier « Projet Alpha ». On veut lui faire relire un seul fichier de ce dossier, « Plan.docx ». Est-ce possible sans lui ouvrir tout le dossier ?

✅ **Résolution**

**Oui** : on partage « Plan.docx » directement à Marc, en Commentateur. Il aura accès à ce fichier seulement.

💡 **Explication**

Sur un fichier, l'héritage empêche de **restreindre** par rapport au dossier. Il n'empêche pas d'**ouvrir** un fichier à quelqu'un de plus.

---

## Exercice 4 — Le lien transféré

📝 **Énoncé**

Un document interne est en accès général **« Tous les utilisateurs disposant du lien »**, en Lecteur. Un membre de l'équipe colle le lien dans un e-mail envoyé à un client, qui le transfère à un fournisseur.

1. Le fournisseur peut-il ouvrir le document ?
2. Et si l'accès général avait été **« Limité »** ?

✅ **Résolution**

1. **Oui**, même sans compte Google : le lien suffit.
2. **Non** : il verrait une demande d'accès. Seules les personnes ajoutées nommément peuvent ouvrir le document.

💡 **Explication**

Un lien ouvert ne vérifie pas qui l'ouvre. Pour un document interne, on garde **Limité** et on ajoute les personnes nommément.

---

## Exercice 5 — Empêcher la diffusion

📝 **Énoncé**

Léa est Éditeur d'un document. Vous en êtes propriétaire et ne voulez pas qu'elle puisse le partager à d'autres personnes, mais elle doit pouvoir continuer à le modifier. Quel réglage utiliser ?

✅ **Résolution**

Dans **Partager** > **Paramètres**, décocher **« Autoriser les éditeurs à modifier les autorisations et à partager »**.

💡 **Explication**

Par défaut, un éditeur peut partager. Ce réglage lui retire ce pouvoir sans toucher à son droit de modifier. Si le document est dans un dossier partagé, ce sont les réglages du dossier qui s'appliquent.

---

## Exercice 6 — Faire le ménage

📝 **Énoncé**

Vous voulez retrouver tous les fichiers dont vous êtes propriétaire et qui sont accessibles à n'importe qui disposant du lien. Que taper dans la barre de recherche de Drive ?

✅ **Résolution**

`owner:me sharedwith:public`

💡 **Explication**

`owner:me` limite aux fichiers dont on est propriétaire, et `sharedwith:public` aux fichiers ouverts à tous ceux qui ont le lien. Pour chacun, on ouvre **Partager** et on repasse l'accès général en **Limité** si le fichier n'a pas à être public.

---

## Exercice 7 — Drive partagé

📝 **Énoncé**

Dans un Drive partagé, Karim est **Contributeur**.
1. Peut-il créer un document ?
2. Peut-il mettre un dossier à la corbeille ?
3. Peut-il ajouter un nouveau membre au Drive partagé ?

✅ **Résolution**

1. **Oui**.
2. **Non** : il faut être au moins Gestionnaire de contenu.
3. **Non** : seul l'Administrateur gère les membres.

💡 **Explication**

Le rôle Contributeur est fait pour **produire** du contenu, pas pour réorganiser le Drive partagé ni gérer l'équipe. C'est souvent le bon rôle pour la plupart des membres d'un projet.
