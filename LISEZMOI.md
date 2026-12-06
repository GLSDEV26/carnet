# MA VIE : installation sur iPhone (gratuit, sans abonnement)

L'appli est un site statique. GitHub l'héberge gratuitement ; tes données restent dans ton iPhone. Le dépôt ne contient que le code, jamais tes jauges, missions ou rendez-vous.

## 1. Mettre l'appli en ligne (une fois, sur ordinateur, 10 minutes)

1. Sur github.com, clique sur **New repository**. Nom : `ma-vie`. Choisis **Public** (GitHub Pages est gratuit pour les dépôts publics). Clique sur **Create repository**.
2. Sur la page du dépôt, clique sur **uploading an existing file** et glisse les 7 fichiers de ce dossier : `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `LISEZMOI.md`. Clique sur **Commit changes**.
3. Va dans **Settings → Pages**. Dans « Branch », choisis `main` et `/ (root)`, puis **Save**.
4. Attends une à deux minutes. L'adresse s'affiche en haut de la page Pages : `https://TON-PSEUDO.github.io/ma-vie/`.

## 2. Installer sur l'iPhone

1. Ouvre cette adresse dans **Safari** (pas Chrome).
2. Touche le bouton **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Lance toujours MA VIE depuis l'icône de l'écran d'accueil : l'appli installée garde ses propres données, séparées de l'onglet Safari.

Après le premier lancement, l'appli marche sans Internet.

## 3. Trois réglages à faire le premier jour

1. **Réglages → Rappels sur l'iPhone** : choisis l'heure du bilan, touche « Créer mes rappels », enregistre le fichier dans Fichiers, ouvre-le et touche « Tout ajouter ». Crée d'abord un calendrier nommé MA VIE dans l'app Calendrier : il suffira de le supprimer pour retirer tous les rappels.
2. **Réglages → Récompenses** : écris ce que tu t'offres à chaque niveau.
3. **Réglages → Sauvegarder maintenant** → « Enregistrer dans Fichiers » → iCloud Drive. À refaire chaque semaine (le téléphone de l'appli et le rappel du dimanche te préviennent).

## Les garde-fous

- Aucune donnée ne quitte le téléphone : la page interdit toute connexion réseau (règle de sécurité dans `index.html`).
- L'appli demande à iOS de ne pas effacer son stockage.
- Une copie automatique par jour est gardée 7 jours (Réglages → Copies automatiques).
- Avant chaque restauration ou remise à zéro, une copie de secours est gardée.
- La sauvegarde dans Fichiers reste la seule protection si tu supprimes l'appli ou changes de téléphone.

## Mettre à jour l'appli plus tard

Remplace `index.html` dans le dépôt GitHub (Add file → Upload files). Au prochain lancement avec Internet, l'iPhone prend la nouvelle version ; tes données restent en place. Fais une sauvegarde avant, par sécurité.

## Changer de téléphone

Ancien téléphone : Sauvegarder. Nouveau téléphone : installer l'appli, puis Réglages → Restaurer → choisir le fichier dans Fichiers.
