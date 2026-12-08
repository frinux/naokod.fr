# naokod.fr

Site statique (une page) + portfolio + CV. Aucune dépendance, aucun build.

## Contenu
- `index.html` : le site (accueil, offre, projets, parcours, contact, mentions légales)
- `portfolio.html` : les 4 pages projets (16:9), ouvertes depuis les vignettes du site
- `cv.html` + `CV-Francois-Le-Quemener.pdf` : le CV en ligne et en PDF
- `img/`, `fonts/` : images et polices (Tilt Warp, Inter) servies en local
- `favicon.*`, `apple-touch-icon.png`, `icon-512.png` : icônes
- `mentions-legales.html` : ancienne adresse des mentions légales, redirige vers `index.html#mentions`
- `CNAME` : domaine personnalisé naokod.fr ; `.nojekyll` : désactive Jekyll

## Mise en ligne
Servi par GitHub Pages (branche `main`, racine du dépôt) sur naokod.fr. Un push sur `main` met le site à jour.
