# Centre Dentaire Dr Brahim Achibane

Site statique en français, arabe et anglais. Le fichier index.html se place à la racine du dépôt avec app.js, style.css, les images, les polices et licenses.txt. Aucun serveur applicatif ni compilation ne sont nécessaires.

## Vérifier en local

Depuis ce dossier, lancer `python -m http.server 8080` puis ouvrir http://localhost:8080/. Sous Windows, la commande `py -m http.server 8080` convient aussi.

## Déployer avec GitHub Pages

1. Créer un dépôt GitHub vide nommé site-dr-brahime. Garder les sources privées pendant la validation.
2. Copier tout le contenu de ce dossier à la racine de la branche main. Si vous avez téléchargé le ZIP, décompresser d’abord son contenu. Vérifier que index.html est visible à la racine du dépôt.
3. Après validation de la diffusion et des autorisations sur les visuels, ouvrir Settings → Pages → Build and deployment. Sélectionner Deploy from a branch, puis main et / (root). Enregistrer avec Save. La disponibilité de Pages pour un dépôt privé dépend de l’offre GitHub. Vérifier la visibilité du site publié indépendamment de celle du dépôt.
4. Consulter le suivi de publication dans Actions, puis ouvrir l’adresse indiquée dans Settings → Pages.
5. Vérifier sur ordinateur et téléphone les trois langues, les neuf soins, les appels, la carte, les liens Instagram et les demandes de rendez-vous.

## Maintenance

- app.js contient les textes, coordonnées, horaires, prestations et liens.
- style.css contient la présentation et les adaptations aux écrans.
- Les rendez-vous sont des demandes par WhatsApp ou e-mail. Le cabinet confirme les créneaux.
- Les avis et leurs vignettes sont statiques. Avant publication, vérifier que les auteurs acceptent la réutilisation de leurs photos et commentaires.
- Pour publier une correction, modifier les fichiers sur main et adapter les paramètres de version des ressources dans index.html.
- Cet export est indépendant du site privé. Les modifications futures ne sont pas synchronisées automatiquement.

[Documentation GitHub Pages](https://docs.github.com/fr/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

