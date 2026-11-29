# Mes recettes (et celles que j'ai chipé)

Voici quelques unes de "mes" recettes de cuisine. C'est surtout là pour moi, mais si vous voulez proposer une recette, n'hésitez pas !

👉 **Site web :** [cmaneu.github.io/recipes](https://cmaneu.github.io/recipes) — un carnet de recettes en cartes photo, inspiré de [maneu.net](https://www.maneu.net/) et construit avec [Astro](https://astro.build). Le site est disponible en **anglais** ([/en](https://cmaneu.github.io/recipes/en)) et en **français** ([/fr](https://cmaneu.github.io/recipes/fr)), l'anglais étant la langue par défaut.

Vous pouvez aussi parcourir directement les recettes ci-dessous sur GitHub. Chaque recette est disponible en français (`fr/`) et en anglais (`en/`).

## Boissons

- [Mojito Cubain]()

## Entrées

- [Cake au chorizo](./snacks/fr/cake-chorizo.md) · [EN](./snacks/en/cake-chorizo.md)
- [Petits pains au chorizo](./snacks/fr/pain-chorizo.md) · [EN](./snacks/en/pain-chorizo.md)
- [Quiche lorraine](./snacks/fr/quiche.md) · [EN](./snacks/en/quiche.md)
- [Roulés au chorizo](./snacks/fr/roules-chorizo.md) · [EN](./snacks/en/roules-chorizo.md)

## Plats

- [Buns](./plats/fr/buns.md) · [EN](./plats/en/buns.md)
- [Pasta alla Carbonara](./plats/fr/carbonara.md) · [EN](./plats/en/carbonara.md)
- [Lasagnes alla bolognese](./plats/fr/lasagnes.md) · [EN](./plats/en/lasagnes.md)
- [Pad-Thaï](./plats/fr/pad-thai.md) · [EN](./plats/en/pad-thai.md)
- [Pâte à pizza](./plats/fr/pate-pizza.md) · [EN](./plats/en/pate-pizza.md)
- [Pâtes fraîches](./plats/fr/pates-fraiches.md) · [EN](./plats/en/pates-fraiches.md)
- [Tagliatelle chorizo & burrata](./plats/fr/tagliatelle-chorizo-burrata.md) · [EN](./plats/en/tagliatelle-chorizo-burrata.md)

## Desserts & sucré

- [Amaretti](./patisserie/fr/amaretti.md) · [EN](./patisserie/en/amaretti.md)
- [Banana cake](./patisserie/fr/banana-cake.md) · [EN](./patisserie/en/banana-cake.md)
- [Pain à la banane sans sucre](./patisserie/fr/banana-bread-sans-sucre.md) · [EN](./patisserie/en/banana-bread-sans-sucre.md)
- [Boules Coco](./patisserie/fr/boules-coco.md) · [EN](./patisserie/en/boules-coco.md)
- [Brownie Banane et Beurre de Cacahuète Sans Sucre Ajouté](./patisserie/fr/brownie-sans-sucres.md) · [EN](./patisserie/en/brownie-sans-sucres.md)
- [Roulés à la cannelle](./patisserie/fr/cinnamon-roll.md) · [EN](./patisserie/en/cinnamon-roll.md)
- [American cookie](./patisserie/fr/cookie.md) · [EN](./patisserie/en/cookie.md)
- [Crème catalane](./patisserie/fr/creme-catalane.md) · [EN](./patisserie/en/creme-catalane.md)
- [Crêpes sucrées](./patisserie/fr/crepes.md) · [EN](./patisserie/en/crepes.md)
- [Fondant au chocolat et mascarpone de Cyril Lignac](./patisserie/fr/fondant-chocolat-mascarpone.md) · [EN](./patisserie/en/fondant-chocolat-mascarpone.md)
- [Gâteau au fromage blanc](./patisserie/fr/gateau-fromage-blanc.md) · [EN](./patisserie/en/gateau-fromage-blanc.md)
- [Gâteau léger au fromage blanc, peu sucré](./patisserie/fr/gateau-leger-fromage-blanc.md) · [EN](./patisserie/en/gateau-leger-fromage-blanc.md)
- [Gâteau praliné façon grand cru](./patisserie/fr/gateau-praline-grand-cru.md) · [EN](./patisserie/en/gateau-praline-grand-cru.md)
- [Gâteau roulé](./patisserie/fr/gateau-roule.md) · [EN](./patisserie/en/gateau-roule.md)
- [Fer à cheval (Henneke)](./patisserie/fr/henneke.md) · [EN](./patisserie/en/henneke.md)
- [Moelleux choco-banane](./patisserie/fr/moelleux-choco-banane.md) · [EN](./patisserie/en/moelleux-choco-banane.md)
- [Moelleux Pommes Cannelle](./patisserie/fr/moelleux-pommes-cannelle.md) · [EN](./patisserie/en/moelleux-pommes-cannelle.md)
- [Mug cake Cookie](./patisserie/fr/mug-cake-cookie.md) · [EN](./patisserie/en/mug-cake-cookie.md)
- [Mug cake Crème de marrons](./patisserie/fr/mug-cake-marrons.md) · [EN](./patisserie/en/mug-cake-marrons.md)
- [Pancakes](./patisserie/fr/pancakes.md) · [EN](./patisserie/en/pancakes.md)
- [Pancakes express banane et flocons d'avoine](./patisserie/fr/pancakes-banane-flocons-avoine.md) · [EN](./patisserie/en/pancakes-banane-flocons-avoine.md)
- [Roulé suisse au double chocolat](./patisserie/fr/roule-suisse-double-chocolat.md) · [EN](./patisserie/en/roule-suisse-double-chocolat.md)
- [Tarte tatin](./patisserie/fr/tarte-tatin.md) · [EN](./patisserie/en/tarte-tatin.md)

## À tester / Inbox

- [Cookies à la banane](./inbox/fr/banana-cookies.md) · [EN: Banana Cookies](./inbox/en/banana-cookies.md)

## Le site web

Le site est généré à partir des fichiers Markdown des recettes (aucun contenu n'est dupliqué) et déployé automatiquement sur GitHub Pages à chaque `push` sur `main` via le workflow [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml). La langue active fait partie de l'URL (`/en`, `/fr`) et la racine redirige vers l'anglais.

```bash
npm install      # installer les dépendances
npm run dev      # serveur de développement (http://localhost:4321/recipes)
npm run build    # générer le site statique dans dist/
npm run preview  # prévisualiser le build
```

> Pour activer le déploiement, réglez **Settings → Pages → Build and deployment → Source** sur **GitHub Actions**.

### Photos

Le site associe automatiquement une photo à chaque recette en cherchant `<catégorie>/<slug>.jpg` (ou `.jpeg`, `.png`, `.webp`), par exemple `plats/pad-thai.jpg` pour `plats/fr/pad-thai.md`. À défaut, il utilise la première image distante du Markdown. Les photos sont converties en WebP au build.

> La plupart des photos de plats (assiette sur table en bambou) sont **générées par IA** en attendant que je réussisse à nouveau ces recettes et puisse les photographier moi-même. Remplacez simplement le fichier par une vraie photo pour la mettre à jour.

## Todo

- https://cuisineplurielle.com/archives/2012/01/20/cristallines-de-pommes-vertes-sorbet-pommes-vertes-cf-michel-trama/
- https://odelices.ouest-france.fr/recette/pate-praline-maison-facile-r4119/
- https://cuisine.journaldesfemmes.fr/recette/318006-baba-au-rhum-la-meilleure-recette
- https://gourmantissimes.com/pate-a-choux-tous-les-secrets-de-sa-reussite/
- https://www.mycake.fr/chantilly-mascarpone/
- https://www.gourmandiseries.fr/bouchees-mangue-chantilly-rhum/
- http://lespetitesdouceurs-emilie.over-blog.com/article-chantilly-a-la-vanille-et-au-rhum-85634121.html
- https://cuisine.journaldesfemmes.fr/recette/310899-moelleux-pommes-cannelle
- https://www.750g.com/macarons-a-la-vanille-r90447.htm
