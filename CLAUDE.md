# All Apps : notes pour Claude

Page vitrine : une carte par application (logo, nom, domaine, une phrase, lien). Français au vouvoiement, pas d'emoji, pas de tiret cadratin.

## Structure
- `site/index.html` et `site/styles.css`, polices dans `site/fonts/`. Statique, sans build ni dépendance.
- Déploiement : `.github/workflows/pages.yml` publie `site/` sur GitHub Pages à chaque push sur `main`. URL : https://jahnitoo.github.io/All-Apps/

## Règles
- Très succinct : une phrase par app, deux lignes au plus sur téléphone.
- Pas de numéro de version par app : il serait faux à la livraison suivante.
- Les logos sont ceux des en-têtes des apps, recopiés. Celui de Tune That Drum MF a été dessiné ici, l'app n'en a pas.
- Les six cartes tiennent dans le premier écran, 412 × 780.
- Nouvelle app : ajouter une carte, puis corriger « Six » dans le titre, la description et l'accroche.
- Ne jamais modifier le dépôt d'une app depuis ici.

## Expérience partagée
Document commun à lire en entier en début de session et à compléter en fin de livraison, selon son « Mode d'emploi » : « XP pour création d'application digitale », https://claude.ai/artifact/SDq6oKBZjYrccqHAzviH3i . C'est un document Claude Docs (outils `read` / `update`, jamais de téléchargement web). Ajouter sans rien effacer, préfixer par [All Apps], relire juste avant d'écrire, aucun secret.
