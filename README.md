# Éditions du Sablier — Site statique (exemple)

Ceci est un site statique de démonstration représentant une librairie en ligne fictive — « Éditions du Sablier ». Le contenu est généré pour des usages pédagogiques (ex. entraînement au web scraping, prototypes). Toutes les données sont fictives.

## Description
- Type : site statique HTML/CSS/JS
- But : catalogue de livres (données incluses dans `index.html`), SEO friendly, PWA minimale
- Données : tableau `BOOKS` (liste d'objets) défini dans `index.html` — facile à modifier pour ajouter/simuler des livres

## Structure du dépôt
- [index.html](index.html) : page principale, styles et script JS embarqués
- [site.webmanifest](site.webmanifest) : manifeste PWA
- [netlify.toml](netlify.toml) : configuration Netlify (plugin sitemap)
- [robots.txt](robots.txt) : directives pour les crawlers
- [sitemap.xml](sitemap.xml) : plan du site
- [googlee3542b9a1f46220d.html](googlee3542b9a1f46220d.html) : fichier de vérification Google (texte simple)
- `assets/` (référencé depuis la page) : dossier attendu pour icônes, images et captures d'écran (non inclus ici)

## Points d'intérêt
- Le site inclut des balises SEO (meta, Open Graph, Twitter Card) et JSON-LD (organisation, WebSite, WebPage, FAQ).
- Les cartes livres sont rendues côté client à partir de la constante `BOOKS` (dans le script de `index.html`).
- Pour le scraping ou les tests, les sélecteurs utiles sont : `.book-card`, `.book-title`, `.book-price`, `.book-rating`, et les attributs `data-isbn`, `data-available`.

## Exécution locale
1. Ouvrir `index.html` directement dans un navigateur (double-clic) pour une prévisualisation rapide.
2. Pour servir localement (recommandé), utiliser un serveur statique. Exemple avec Python 3 :

```
python3 -m http.server 8000
# puis ouvrir http://localhost:8000/index.html
```

## Déploiement
- Ce site est prêt à être déployé sur Netlify. La présence de `netlify.toml` active le plugin sitemap.
- Vérifiez que le dossier `assets/` contient les images et icônes référencées avant déploiement.

## Modifier le catalogue
- Ouvrez [index.html](index.html) et éditez le tableau `BOOKS` (en bas du fichier). Chaque objet contient : `id`, `isbn`, `title`, `author`, `category`, `price`, `oldPrice`, `rating`, `reviews`, `available`, `badge`, `lang`, `pages`, `year`, `color`, `desc`.
- Après modification, recharger la page pour voir les changements.

## Licence & Remarques
- Site fictif et pédagogique. Les données et contacts dans la page sont générés à des fins de démonstration.
- Si vous voulez que j'ajoute un script de build, un système de templates, ou un petit backend, dites-le — je peux scaffolder ça.

---
Fichier généré automatiquement : README du projet
