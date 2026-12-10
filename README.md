# Charte des pages du module R5.Real.10

Charte commune des sites GitHub Pages de l'organisation `IUTInfoAix-R510`, alignée sur la page d'accueil https://iutinfoaix-r510.github.io/.

- `charte.css` et `polices/` (Space Grotesk, Figtree, licence SIL OFL 1.1) sont servis à https://iutinfoaix-r510.github.io/charte/ : les pages qui ne passent pas par Jekyll (index des points cours, énoncé du projet, Grand Tableau) les chargent par `<link rel="stylesheet" href="/charte/charte.css">`.
- `_layouts/default.html` est un thème Jekyll distant pour les pages tirées d'un README (syllabus, énoncés des TP) : barre de navigation du module, table des matières « Sur cette page » (titres de niveau 2), couleur des encadrés selon leur pictogramme (💡 conseil, ⚠️ attention, ❗ important, sinon bleu). Chaque dépôt l'active par son `_config.yml` :

```yaml
remote_theme: IUTInfoAix-R510/charte
plugins:
  - jekyll-remote-theme
```

Couleurs relevées sur univ-amu.fr : bleu `#1F63DE`, jaune `#FFFF85`, encre `#1D1D1B`. Un changement de `charte.css` s'applique à toutes les pages au déploiement de ce dépôt ; un changement de `_layouts/` ne s'applique à un site qu'à sa prochaine construction (push sur ce site).

Ce dépôt est public : un thème distant doit l'être.
