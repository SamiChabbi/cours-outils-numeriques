# Gmail : libellés et filtres — Exercices et corrections

Dans ces exercices, **vous dirigez plusieurs projets** et recevez beaucoup d'e-mails.

Chaque exercice a trois blocs : 📝 **Énoncé**, ✅ **Résolution**, 💡 **Explication**.

---

## Exercice 1 — Libellé ou dossier ?

📝 **Énoncé**

Vous recevez la facture d'un prestataire du projet Alpha. Vous voulez la retrouver à la fois avec les e-mails du projet Alpha et avec toutes vos factures. Combien de copies de l'e-mail faut-il ? Comment faire ?

✅ **Résolution**

**Aucune copie** : on applique à l'e-mail les deux libellés, « Projet Alpha » et « Factures ».

💡 **Explication**

C'est la différence avec un dossier : un e-mail ne peut être que dans un seul dossier, mais il peut porter plusieurs libellés. Il apparaît sous chacun d'eux, et c'est toujours le même e-mail.

---

## Exercice 2 — Archiver ou supprimer ?

📝 **Énoncé**

Vous avez traité un e-mail du projet Alpha, qui porte le libellé « Projet Alpha ». Vous voulez qu'il disparaisse de votre boîte de réception, mais pouvoir le retrouver plus tard. Faut-il l'archiver ou le supprimer ?

✅ **Résolution**

L'**archiver**.

💡 **Explication**

Archiver le retire seulement de la boîte de réception : il reste sous le libellé « Projet Alpha » et dans **Tous les messages**. Supprimer l'enverrait à la corbeille et le retirerait de tous ses libellés.

---

## Exercice 3 — Un filtre par projet

📝 **Énoncé**

Toute l'équipe du projet Alpha écrit depuis des adresses en `@alpha.fr`. Vous voulez que ces e-mails portent automatiquement le libellé « Projet Alpha » et restent dans la boîte de réception.

1. Quelle est la condition du filtre ?
2. Quelle(s) action(s) cocher ?
3. Quelles sont les étapes ?

✅ **Résolution**

1. Condition : expéditeur `alpha.fr` (critère **De**, ou `from:alpha.fr`).
2. Action : **appliquer le libellé** « Projet Alpha », et **ne pas** cocher l'archivage.
3. Barre de recherche > **Afficher les options de recherche** > saisir `alpha.fr` dans **De** > **Rechercher** pour vérifier > **Créer un filtre** > cocher l'application du libellé « Projet Alpha » > **Créer un filtre**.

💡 **Explication**

Si on cochait aussi l'archivage, les e-mails n'apparaîtraient plus dans la boîte de réception : on ne les verrait que sous le libellé. C'est utile pour les e-mails qu'on lit plus tard, pas pour ceux de son équipe.

---

## Exercice 4 — Les notifications

📝 **Énoncé**

Vous recevez chaque jour des dizaines de notifications automatiques d'un outil de gestion de projet (adresse `notifications@outil.com`). Vous voulez les garder, mais qu'elles n'encombrent plus votre boîte de réception. Quel filtre créer ?

✅ **Résolution**

Condition : `from:notifications@outil.com`. Actions : appliquer un libellé « Notifications outil », et **ne pas afficher dans la boîte de réception (archiver)**. Éventuellement **marquer comme lu**.

💡 **Explication**

Les notifications sont rangées sous leur libellé, où on les consulte quand on veut, et la boîte de réception ne contient plus que les e-mails écrits par des personnes.

---

## Exercice 5 — Retrouver un échange

📝 **Énoncé**

Écrire la recherche Gmail qui trouve :
1. les e-mails de Léa (lea@alpha.fr) avec une pièce jointe ;
2. les e-mails dont l'objet contient « budget », reçus depuis le 1ᵉʳ janvier 2026 ;
3. les e-mails non lus qui portent le libellé « Projet Alpha ».

✅ **Résolution**

1. `from:lea@alpha.fr has:attachment`
2. `subject:budget after:2026/01/01`
3. `is:unread label:projet-alpha`

💡 **Explication**

Les opérateurs se combinent en les séparant par une espace. Dans la recherche, un nom de libellé qui contient des espaces s'écrit avec des tirets (« Projet Alpha » devient `projet-alpha`).

---

## Exercice 6 — Une adresse d'un autre fournisseur

📝 **Énoncé**

Vous avez une adresse professionnelle chez un fournisseur autre que Google, et vous lisez ses e-mails dans Gmail sur ordinateur grâce à « Consulter d'autres comptes de messagerie ». Que va-t-il se passer, et que prévoir ?

✅ **Résolution**

Cette fonction est supprimée de Gmail sur ordinateur en **janvier 2027**. Il faut prévoir une autre solution : mettre en place le **transfert automatique** depuis l'autre fournisseur vers Gmail, ou lire ce courrier dans la boîte de ce fournisseur (ou dans l'application mobile Gmail, qui continue d'accepter ces comptes).

💡 **Explication**

C'est une raison de plus de séparer ses adresses par projet plutôt que de tout centraliser dans une seule boîte Gmail. Si on choisit le transfert, il faudra aussi vérifier comment on répond depuis la bonne adresse, puisque « Envoyer en tant que » cesse aussi pour les adresses d'autres fournisseurs.
