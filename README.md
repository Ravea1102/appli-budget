# Taumata Budget

Budget et plan patrimoine familial (PC et mobile). Site statique hébergé sur GitHub Pages, données dans Firebase (Authentication + Firestore).

Aucune donnée personnelle n'est dans ce dépôt : tout est stocké dans le compte Firebase de l'utilisateur.

## Mise en route

1. **Firebase** › console.firebase.google.com › ton projet
   - Paramètres du projet › Vos applications › Ajouter une application Web (nom : Taumata Budget). Copie l'objet `firebaseConfig` dans `firebase-config.js`.
   - Authentication › Sign-in method › activer **Adresse e-mail/Mot de passe**.
   - Authentication › Paramètres › Domaines autorisés › ajouter `ravea1102.github.io` (site : https://ravea1102.github.io/appli-budget/).
   - Firestore Database › Règles : ajouter le bloc de `firestore.rules` (sans effacer les règles de l'autre site).
2. **GitHub Pages** › Settings › Pages › Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Ouvrir le site, créer son compte, puis Paramètres › Données › Restaurer une sauvegarde.
4. Une fois le compte créé, désactiver la création de nouveaux comptes (Authentication › Paramètres › Actions utilisateur) pour que personne d'autre ne puisse s'inscrire.

## Fichiers

- `index.html` : interface et styles
- `app.js` : logique (projection, mois de paie, Amex, enveloppes, export Excel et calendrier)
- `firebase-config.js` : configuration publique Firebase
- `firestore.rules` : règles de sécurité à coller dans la console
