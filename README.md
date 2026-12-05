# JPS DÉCOUVERTE RDC — première base technique

Application Android construite avec HTML, CSS, JavaScript et Capacitor.

## Contenu de cette première base
- Écran d'accueil adaptatif
- Menu des grandes rubriques
- Sélecteur des cinq langues (interface de démarrage)
- Thème clair/sombre
- Préférences conservées localement
- Cache hors connexion de base (service worker pour la partie web)
- Workflow GitHub Actions pour générer un APK Android de test

## Important
Cette livraison est un socle de démarrage. Les fiches encyclopédiques, traductions complètes relues, atlas, audio, quiz, sauvegardes exportables et actualités vérifiées seront développés ensuite. Les traductions actuellement incluses dans l'interface sont une première ébauche et doivent être relues par des locuteurs compétents avant publication.

## Générer l'APK avec GitHub
1. Créer un dépôt GitHub public ou privé nommé `jps-decouverte-rdc`.
2. Extraire le contenu de cette archive ZIP.
3. Envoyer tous les fichiers et dossiers à la racine du dépôt.
4. Ouvrir l'onglet **Actions** du dépôt.
5. Sélectionner **Build JPS DECOUVERTE RDC APK** puis **Run workflow** (ou attendre le lancement après un push).
6. À la fin, ouvrir l'exécution réussie et télécharger l'artefact `JPS-DECOUVERTE-RDC-APK`.
7. L'APK se trouve dans l'archive de l'artefact sous le nom `app-debug.apk`.

## Développement local
Prérequis : Node.js 20 et Java 17.
- `npm install`
- `npx cap add android`
- `npx cap sync android`
- `cd android && ./gradlew assembleDebug`

L'identifiant Android initial est `cd.lugozitech.jpsdecouverterdc`.
