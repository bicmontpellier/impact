# Mode d'emploi : administrer le site « Mesurer et valoriser son impact »

- **Le site** : https://roml-lab.github.io/impact/
- **L'administration** : https://roml-lab.github.io/impact/admin/

Tout se fait dans le navigateur, sans rien installer. Chaque modification enregistrée apparaît sur le site environ 1 à 2 minutes plus tard (rechargez la page).

---

## 1. Se connecter à l'administration

1. Ouvrez https://roml-lab.github.io/impact/admin/
2. Cliquez sur **Sign In Using Access Token** (n'utilisez pas « Sign In with GitHub », qui ne fonctionne pas).
3. Collez votre clé d'accès personnelle (voir la partie 4 pour la créer), puis validez.

Chaque personne utilise **sa propre clé**. Ne partagez jamais votre clé : c'est l'équivalent d'un mot de passe.

## 2. Modifier ou ajouter une action

1. Dans le menu de gauche, cliquez sur **Actions**. Vous pouvez les regrouper par principe ou faire une recherche.
2. Pour modifier : cliquez sur l'action, corrigez les champs, puis cliquez sur **Save** (Enregistrer).
3. Pour ajouter : cliquez sur **New Action** (Nouvelle action), remplissez :
   - **Titre de l'action** (obligatoire) ;
   - **Principe de l'Impact Score** (obligatoire) : le pilier est déduit automatiquement ;
   - **C'est quoi ?**, **En plus !**, **Exemples**, **Qui contacter ?** (facultatifs). Les adresses web (https://…) deviennent des liens cliquables.
4. Pour supprimer : ouvrez l'action, menu **⋮** puis **Delete**.

## 3. Modifier les textes du site

Menu **Textes du site** puis **Accueil, ressources et pied de page** : titre, introduction, encadré « Bon à savoir », liens de la rubrique « Pour aller plus loin » et texte du pied de page.

## 4. Créer sa clé d'accès

### Pour Rom (propriétaire du dépôt) : clé « fine-grained »

1. Sur github.com, photo de profil en haut à droite, **Settings**, puis tout en bas **Developer settings**.
2. **Personal access tokens**, puis **Fine-grained tokens**, puis **Generate new token**.
3. Nom : « Admin site impact ». Expiration : 1 an (notez la date dans votre agenda).
4. **Repository access** : *Only select repositories*, choisissez **impact**.
5. **Permissions**, **Repository permissions**, **Contents** : *Read and write*.
6. **Generate token**, puis copiez la clé (elle commence par `github_pat_`). Elle ne sera plus jamais affichée : gardez-la dans votre gestionnaire de mots de passe.

### Pour les autres éditeurs : clé « classic »

GitHub ne permet pas à une clé fine-grained d'écrire dans le dépôt personnel de quelqu'un d'autre. Les éditeurs invités utilisent donc une clé « classic », limitée au strict nécessaire :

1. Chaque éditeur doit d'abord avoir accepté l'invitation (partie 5).
2. Sur github.com : **Settings**, **Developer settings**, **Personal access tokens**, **Tokens (classic)**, **Generate new token (classic)**.
3. Note : « Admin site impact ». Expiration : 1 an.
4. Cochez **uniquement** la case **public_repo**.
5. **Generate token**, copiez la clé (elle commence par `ghp_`) et conservez-la précieusement.

## 5. Ajouter un éditeur

1. La personne crée un compte gratuit sur https://github.com si elle n'en a pas.
2. Rom ouvre https://github.com/romL-lab/impact/settings/access, puis **Add people**, et saisit l'identifiant GitHub ou l'adresse e-mail de la personne.
3. La personne reçoit un e-mail et clique sur **Accept invitation**.
4. Elle crée sa clé « classic » (partie 4), puis se connecte à l'administration (partie 1).

Pour retirer un éditeur : même page, **Remove** à côté de son nom. Sa clé cesse aussitôt de fonctionner sur le site.

## 6. En cas de souci

- **« Bad credentials » ou connexion refusée** : la clé a expiré ou a été mal copiée. Créez-en une nouvelle.
- **La modification n'apparaît pas** : attendez 2 minutes et rechargez la page (Ctrl+F5). L'état des publications est visible sur https://github.com/romL-lab/impact/actions
- **Une erreur à annuler** : chaque enregistrement est conservé dans l'historique du dépôt (https://github.com/romL-lab/impact/commits/main). Demandez à Rom, qui peut revenir à une version précédente.
- **Deux personnes modifient la même action en même temps** : le second enregistrement est refusé. Rechargez la page et refaites la modification.
