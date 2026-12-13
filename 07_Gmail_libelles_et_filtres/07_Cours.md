# Gmail : libellés et filtres

**Ce que ce cours permet de comprendre :** comment Gmail range les e-mails (les **libellés**, qui ne sont pas des dossiers), comment automatiser ce rangement (les **filtres**), et comment retrouver n'importe quel e-mail (la **recherche**).

---

## 1. Le besoin

Quand on mène plusieurs projets, les e-mails de tous les projets arrivent mélangés dans la même boîte de réception. On passe du temps à trier, on rate un e-mail important noyé dans les autres, et on ne retrouve pas l'échange d'il y a trois mois.

Gmail résout ce problème avec trois outils :
1. les **libellés**, pour ranger ;
2. les **filtres**, pour ranger automatiquement ;
3. la **recherche**, pour retrouver sans avoir rangé.

---

## 2. Les libellés

### Un libellé n'est pas un dossier

Dans la plupart des logiciels de messagerie (Outlook, Mail sur Mac), on range un e-mail dans **un** dossier. L'aide Gmail le dit clairement : **« Les libellés sont différents des dossiers. »**

Un **libellé** est une **étiquette** qu'on colle sur un e-mail. La différence essentielle : **un même e-mail peut porter plusieurs libellés**. Une facture du projet Alpha peut avoir à la fois le libellé « Projet Alpha » et le libellé « Factures » : on la retrouve dans les deux, sans l'avoir dupliquée.

![Dossier et libellés](images/libelles.png)

### Créer et organiser des libellés

- **Créer :** dans le panneau de gauche, à côté de **Libellés**, cliquer sur **Nouveau libellé** (+), saisir le nom, puis **Créer**.
- **Sous-libellé :** cocher **Imbriquer le libellé sous** et choisir le libellé parent. Par exemple « Projet Alpha » avec les sous-libellés « Clients » et « Prestataires ».
- **Couleur :** passer la souris sur le libellé > **Plus** > **Couleur du libellé**. Les e-mails portent alors une étiquette de couleur dans la boîte de réception.
- **Afficher ou masquer** un libellé dans le panneau de gauche : **Paramètres** > **Voir tous les paramètres** > onglet **Libellés**.

### Appliquer un libellé

Cocher un ou plusieurs e-mails, cliquer sur l'icône **Libellés** en haut, puis cocher le ou les libellés voulus.

### Archiver

**Archiver** un e-mail le retire de la **boîte de réception** sans le supprimer. Il reste accessible dans ses libellés, et dans **Tous les messages**. Une boîte de réception ne contient alors plus que ce qui reste à traiter.

**Supprimer**, en revanche, retire l'e-mail de tous ses libellés et l'envoie dans la corbeille.

### Libellés et catégories

Gmail trie aussi automatiquement la boîte de réception en **catégories** (onglets **Principale**, **Promotions**, **Réseaux sociaux**, **Notifications**, **Forums**). On ne peut pas créer de catégorie : pour ranger par projet, ce sont les libellés qu'il faut utiliser.

---

## 3. Les filtres

### Définition

Un **filtre** est une **règle automatique** que Gmail applique à chaque e-mail qui arrive. Il a deux parties :
- une **condition** (les critères) : par exemple « l'expéditeur a une adresse en @alpha.fr » ;
- une ou plusieurs **actions** : par exemple « appliquer le libellé Projet Alpha » et « archiver ».

**Si** l'e-mail remplit la condition, **alors** Gmail applique les actions. Sinon, l'e-mail arrive normalement.

![Un filtre : condition et actions](images/filtre.png)

### Les actions possibles

Un filtre peut notamment : **appliquer un libellé**, **archiver** (ne pas afficher dans la boîte de réception), **marquer comme lu**, **activer le suivi** (étoile), **marquer comme important**, **classer dans une catégorie**, **transférer** à une autre adresse, **supprimer**, ou **envoyer une réponse toute prête** (un modèle).

### Créer un filtre

1. Dans la barre de recherche en haut, cliquer sur **Afficher les options de recherche** (l'icône de réglages à droite de la barre).
2. Saisir les critères : l'expéditeur, le destinataire, des mots de l'objet ou du message…
3. *(Conseillé)* Cliquer sur **Rechercher** pour vérifier quels e-mails correspondent.
4. En bas de la fenêtre, cliquer sur **Créer un filtre**.
5. Cocher les actions, puis **Créer un filtre**.

**Plus rapide, à partir d'un e-mail :** cocher l'e-mail > **Plus** (les trois points) > **Filtrer les messages similaires**. Les critères sont préremplis avec l'expéditeur.

### Gérer ses filtres

**Paramètres** > **Voir tous les paramètres** > **Filtres et adresses bloquées** : la liste des filtres, avec **Modifier** et **Supprimer**. On peut aussi **Exporter** ses filtres dans un fichier, et les **Importer** dans un autre compte Gmail.

### Les critères s'écrivent comme une recherche

La condition d'un filtre est une recherche Gmail. Tout ce qu'on sait chercher, on sait le filtrer (voir la section suivante). Par exemple, la condition « tout ce qui vient du domaine alpha.fr ou parle du projet Alpha dans l'objet » s'écrit : `from:alpha.fr OR subject:Alpha`.

---

## 4. La recherche

La barre de recherche de Gmail accepte des **opérateurs**, qui précisent ce qu'on cherche :

| Opérateur | Ce qu'il cherche | Exemple |
|:---|:---|:---|
| `from:` | l'expéditeur | `from:lea@alpha.fr` |
| `to:` | le destinataire | `to:me` |
| `subject:` | un mot de l'objet | `subject:budget` |
| `label:` | un libellé | `label:projet-alpha` |
| `has:attachment` | les e-mails avec pièce jointe | `has:attachment` |
| `filename:` | une pièce jointe d'un type ou d'un nom | `filename:pdf` |
| `after:` / `before:` | la date | `after:2026/01/01` |
| `older_than:` / `newer_than:` | l'ancienneté (d jours, m mois, y années) | `newer_than:7d` |
| `is:unread` | les non lus | `is:unread` |
| `in:anywhere` | partout, spam et corbeille compris | `in:anywhere facture` |
| `" "` | une expression exacte | `"comité de pilotage"` |
| `-` | exclure | `budget -newsletter` |
| `OR` | l'un ou l'autre | `from:lea OR from:marc` |

Les opérateurs se combinent : `from:alpha.fr has:attachment after:2026/01/01` trouve les e-mails du domaine alpha.fr avec une pièce jointe depuis le 1ᵉʳ janvier 2026.

---

## 5. Plusieurs adresses dans une seule boîte

### Envoyer en tant que

Gmail permet d'**envoyer des e-mails depuis une autre adresse** que l'on possède : **Paramètres** > **Voir tous les paramètres** > onglet **Comptes et importation** (ou **Comptes** sur un compte professionnel) > **Envoyer des e-mails en tant que** > **Ajouter une autre adresse e-mail**. Gmail envoie un e-mail de confirmation à cette adresse, sur lequel il faut cliquer. Ensuite, en écrivant un message, on choisit l'adresse d'envoi dans la ligne **De**.

### Une fonction qui change en 2027

Google a annoncé l'arrêt de plusieurs fonctions qui permettaient de regrouper des adresses **d'autres fournisseurs** (Outlook, iCloud, une adresse d'entreprise non Google…) dans Gmail sur ordinateur :
- **« Consulter d'autres comptes de messagerie »** (la récupération par POP) et **Gmailify** ;
- **« Envoyer en tant que »** pour les adresses d'autres fournisseurs.

Selon l'aide Gmail, ces fonctions sont supprimées en **janvier 2027**. « Envoyer en tant que » reste possible pour les autres adresses Gmail et les alias Google Workspace. Google propose à la place le **transfert automatique** depuis l'autre fournisseur vers Gmail, ou l'**application mobile Gmail**, qui continue d'accepter les comptes d'autres fournisseurs.

**Conséquence pratique :** construire aujourd'hui son organisation sur la récupération d'adresses tierces dans Gmail n'est pas durable. Il vaut mieux, pour chaque projet, lire le courrier dans la boîte de l'adresse concernée.

### Les modèles de réponse

Pour les e-mails qu'on écrit souvent (confirmation de rendez-vous, envoi d'un document), Gmail propose des **modèles**, à activer une fois : **Paramètres** > **Voir tous les paramètres** > **Paramètres avancés** > **Modèles** > **Activer**. Ensuite, dans un nouveau message : **Plus d'options** > **Modèles** > **Enregistrer en tant que modèle**, puis, pour l'utiliser, **Plus d'options** > **Modèles** > choisir le modèle. Les modèles ne se créent et ne s'utilisent que sur ordinateur.

---

## À retenir

- Un **libellé** est une étiquette, pas un dossier : un même e-mail peut en porter plusieurs. **Archiver** sort un e-mail de la boîte de réception sans le supprimer.
- Un **filtre** est une règle « **si** condition, **alors** actions », appliquée automatiquement aux e-mails qui arrivent.
- La condition d'un filtre s'écrit comme une **recherche** : les opérateurs (`from:`, `subject:`, `has:attachment`…) servent aux deux.
- La récupération d'adresses d'**autres fournisseurs** dans Gmail sur ordinateur s'arrête en **janvier 2027**.

---

*Sources : aide officielle Gmail (consultée en décembre 2026) — « Créer des libellés pour organiser Gmail », « Créer des règles pour filtrer vos e-mails », « Rechercher dans Gmail » (opérateurs), « Envoyer des e-mails depuis une autre adresse ou un alias », « Modifications à venir concernant Gmailify et l'accès POP dans Gmail », « Utiliser des modèles de message ». Les intitulés peuvent changer légèrement d'une version à l'autre.*
