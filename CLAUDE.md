# Site de Maître Anne PIGEON BORMANS – consignes pour Claude

Ce dépôt est le site vitrine de Me Anne PIGEON BORMANS, avocate à Paris 8. C'est un site statique (HTML/CSS/JS), publié automatiquement par GitHub Pages sur **https://www.annebormansavocat.fr** à chaque push sur `main`.

## Avec qui tu travailles

La personne qui te parle est le plus souvent Me Bormans elle-même. Elle n'est pas développeuse :
- réponds en français simple, sans jargon technique (pas de « commit », « branche », « push » dans tes réponses) ;
- reformule en une phrase ce que tu vas changer si la demande est ambiguë, sinon fais-le directement ;
- à la fin, dis simplement ce qui a changé et que ce sera visible sur le site dans 1 à 2 minutes (recharger la page avec Ctrl+F5).

## Publier une modification

1. Fais la modification demandée.
2. Relis le texte modifié (orthographe, accents, typographie française).
3. Commit puis **push directement sur `main`**, sans créer de branche ni de pull request : c'est ce qui met le site en ligne.

## Règles du site

- L'en-tête, les deux menus (ordinateur + mobile), le bloc « Informations pratiques » et le pied de page sont **recopiés dans chaque page** : un changement de téléphone, d'adresse, de lien ou de menu doit être fait dans **tous** les fichiers `.html`.
- Après toute modification de `assets/css/style.css` ou `assets/js/main.js`, change le numéro `?v=…` de leur lien dans **toutes** les pages.
- Pas de photos : seulement le logo (`assets/img/logo.png`) et la photo des colonnes du bandeau d'accueil (dans `style.css`). C'est un choix de Me Bormans.
- Réutilise les classes existantes (`section bg-gris / bg-noir / bg-brique`, `title`, `text-block`, `card`, `box`, `checks`, `btn`) plutôt que d'ajouter du style en ligne.
- Ne touche pas au fichier `CNAME` (nom de domaine) ni à la clé `access_key` du formulaire de contact (Web3Forms).
- Une nouvelle page = copier une page existante, changer `<title>`, `<meta name="description">`, le `<h1>` et le contenu de `<main>`, puis l'ajouter aux menus, au pied de page si besoin et à `plan-du-site.html`.

Plus de détails dans `README.md`.
