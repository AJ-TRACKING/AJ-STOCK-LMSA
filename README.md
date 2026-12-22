# AJ STOCK LMSA — application smartphone

© 2026 AJ TRACKING - Jonathan Lema · tous droits réservés

Coquille d'application (PWA) hébergée sur GitHub Pages. Elle affiche en plein écran
l'application web Google Apps Script « AJ STOCK LMSA », avec son propre nom, son icône
et un écran de démarrage.

## Fichiers
- `index.html` : l'application (renseigner `APP_URL` avec l'adresse /exec d'Apps Script)
- `manifest.webmanifest` : nom, icônes et couleurs pour l'installation
- `sw.js` : démarrage rapide (le stock reste toujours en direct)
- `icon-*.png`, `logo.png` : icônes et logo (à la racine du dépôt)

## Mise à jour
Les changements de l'application se font dans Apps Script (Nouvelle version du déploiement).
Ce dépôt GitHub ne change que si l'adresse /exec, le nom ou les icônes changent.
