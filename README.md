# Images en ligne du forum (`lumbrileto-images`)

Les images que le forum affiche. Elles ne peuvent pas vivre dans le dépôt du code
(`refonte-claude`) : celui-ci est **privé**, et jsDelivr — le service qui sert ces
fichiers au forum — ne distribue que des dépôts **publics**.

D'où deux dépôts, dans un seul dossier sur le Bureau :

| | Dépôt | Visibilité | Contient |
|---|---|---|---|
| le dossier parent | `Lumbrileto` | privé | le code du forum |
| ce dossier-ci | `lumbrileto-images` | **public** | seulement des images |

Ce dossier est ignoré par le dépôt privé (voir son `.gitignore`) : il se commite et
se pousse **chez lui**, séparément.

## Ce qu'il y a dedans

| Fichier | Sert à |
|---|---|
| `etoile-forme.svg` | La silhouette de l'étoile, utilisée partout en découpe (puces de catégories, compteurs de la liste des sujets, profils). Appelée par `--forme-etoile` dans `src/css/01-tokens.css`. |
| `fond-bann-clair.svg` | Le décor de nuages derrière le bandeau de la page d'accueil, **version claire**. |
| `fond-bann-sombre.svg` | Le même décor, **version sombre**. Les deux ne diffèrent pas que par la teinte des nuages : les traits sont noirs ici, blancs dans la version claire. |
| `fond-bann-saison.svg` | Sa **version saisonnière**. Copie conforme de la sombre pour l'instant, à recolorier quand tu voudras. |
| `cadre-avatar-clair/sombre/saison.svg` | Le cadre du profil affiché. Appelé par `--profil-cadre` dans `src/css/01-tokens.css`. Pas de version sans suffixe : les trois thèmes suffisent, elle ne servait plus à rien. |
| `cadre-liste-membre-clair/sombre/saison.svg` | Le même cadre, redimensionné pour la liste des membres. Appelé par `--membres-cadre`. Même chose : pas de version sans suffixe. |
| `nuage-clair/sombre/saison.svg` | Le nuage décoratif des catégories et des profils. Appelé par `--nuage` dans `src/css/01-tokens.css`. Pas de version sans suffixe : elle ne servait plus à rien. |
| `soleil-nuage-titre-clair/sombre/saison.svg` | L'illustration derrière le titre d'un sujet. Appelée par `--sujet-titre-image`. Même chose : pas de version sans suffixe. |
| `chouette.svg` | Déposée, publiée, mais **pas encore appelée** par le forum. |
| `fond-bann-maisons-clair/sombre/saison.svg` | Le décor du bandeau, **juste les maisons**, le reste transparent — pour l'animer séparément au survol. |
| `fond-bann-nuage-droit-clair/sombre/saison.svg` | Le même décor, **juste le nuage du coin droit**, le reste transparent. |
| `fond-bann-nuage-haut-gauche-clair/sombre/saison.svg` | Le même décor, **juste le nuage en haut à gauche**, le reste transparent. |
| `fond-bann-nuage-haut-milieu-clair/sombre/saison.svg` | Le même décor, **juste le nuage du haut au centre**, le reste transparent. |
| `fond-bann-nuage-bas-gauche-clair/sombre/saison.svg` | Le même décor, **juste le nuage du coin bas-gauche**, le reste transparent. |

## La règle des noms : `dessin-thème.svg`

Un même dessin peut exister en trois versions, une par ambiance du forum :

```
fond-bann-clair.svg     fond-bann-sombre.svg     fond-bann-saison.svg
```

Les suffixes reconnus sont **`-clair`**, **`-sombre`** et **`-saison`**. Un fichier
sans suffixe (`chouette.svg`) est une version unique, la même pour les trois thèmes.

C'est cette règle qui permet à l'outil du simulateur (*Couleurs des SVG*) de
regrouper les versions d'un dessin, de passer de l'une à l'autre, et d'en créer
une qui manque à partir d'une autre. **Changer une version ne touche jamais les
autres** : ce sont trois fichiers distincts.

Si tu renommes un fichier, pense à l'adresse qui le désigne dans le CSS : elle
contient le nom.

## Le bandeau découpé en morceaux

`fond-bann-*.svg` existe aussi en version découpée : `fond-bann-maisons-*.svg`,
`fond-bann-nuage-droit-*.svg`, `fond-bann-nuage-haut-gauche-*.svg`,
`fond-bann-nuage-haut-milieu-*.svg`, `fond-bann-nuage-bas-gauche-*.svg`. Chacun
ne garde qu'un seul groupe du dessin d'origine (`<g id="maisons">`,
`<g id="nuage-droit">`...), le reste rendu transparent — pensé pour empiler
plusieurs images de fond en CSS et animer chacune séparément au survol, sans
toucher au dessin complet.

**Ce sont des copies, pas des reflets** : recolorier `fond-bann-sombre.svg`
avec l'outil *Couleurs des SVG* ne change aucun des morceaux — il faudra
reporter la retouche à la main sur chacun, ou refaire le découpage.

## Ajouter une image

1. Déposer le fichier dans ce dossier.
2. Depuis ce dossier, publier :

```powershell
git add .
git commit -m "Ajoute <nom du fichier>"
git push origin main
```

3. Son adresse sur le forum est alors, en remplaçant le nom du fichier :

```
https://cdn.jsdelivr.net/gh/Moineau-songeur/lumbrileto-images@main/etoile-forme.svg
```

**Attendre quelques minutes** après le `git push` : jsDelivr met le temps de
recopier le fichier avant que l'adresse réponde.

## Le piège : remplacer une image existante

Si on remplace une image **en gardant le même nom**, l'adresse ne change pas — et
jsDelivr continue de servir l'ancienne version, jusqu'à **12 heures**. Deux façons
de s'en sortir :

- **Le plus simple : donner un nouveau nom au fichier** (`etoile-forme-2.svg`), et
  mettre à jour l'adresse dans le CSS. Effet immédiat, aucune surprise.
- Ou vider le cache en ouvrant cette adresse dans le navigateur (le chemin du
  fichier, précédé de `purge.jsdelivr.net`) :

```
https://purge.jsdelivr.net/gh/Moineau-songeur/lumbrileto-images@main/etoile-forme.svg
```

## Ce qui ne doit jamais entrer ici

Ce dépôt est **public** : tout ce qu'on y dépose est visible de n'importe qui. Donc
des images, et rien d'autre — jamais de code du forum, de page copiée depuis
l'administration, ni de capture d'écran où apparaît un identifiant.
