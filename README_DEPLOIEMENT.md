# Application note de frais - version partage

## Objectif

Ce dossier est une application web statique. Une fois déposé sur un hébergement web, les utilisateurs ouvrent simplement une URL dans Chrome, Edge, Firefox ou Safari récent.

Exemple d'URL attendue :

```text
https://intranet.monsociete.local/note-de-frais/
```

## Pourquoi ne pas ouvrir `index.html` directement ?

Ne pas ouvrir l'application en double-cliquant sur le fichier HTML.

Une URL du type `file:///C:/.../index.html` bloque les modules PDF/OCR dans Chrome et Edge. C'est une règle de sécurité du navigateur. L'application doit être servie en `https://` ou, pour test local uniquement, en `http://127.0.0.1`.

## Déploiement recommandé

Déposer tout le contenu de ce dossier sur un hébergement statique :

- serveur intranet IIS, Apache ou Nginx ;
- GitHub Pages ;
- Netlify ;
- Azure Static Web Apps ;
- tout serveur qui sert des fichiers HTML/JS statiques.

Le fichier d'entrée est :

```text
index.html
```

## Configuration MIME minimale

Le serveur doit servir :

```text
.html -> text/html
.js   -> text/javascript
.mjs  -> text/javascript
```

Un fichier `web.config` est fourni pour IIS.

## Accès Internet

PDF.js et le worker OCR sont inclus dans le dossier `vendor/`.

Au premier OCR, Tesseract peut télécharger son moteur et les langues depuis :

```text
https://cdn.jsdelivr.net
https://tessdata.projectnaptha.com
```

Si ces domaines sont bloqués par l'entreprise, demander à l'IT de les autoriser ou de mettre les fichiers Tesseract en miroir interne.

## Confidentialité

Les PDF sélectionnés par l'utilisateur sont lus localement dans le navigateur. L'application ne téléverse pas les justificatifs sur le serveur d'hébergement.

