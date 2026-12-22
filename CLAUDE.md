# CLAUDE.md — Règles du projet CinéPass

## Le projet
Site de réservation de places de cinéma (projet DWWM). Parcours principal : film → séance → siège → confirmation.

## HTML
- HTML5 sémantique : `header`, `nav`, `main`, `section`, `article`, `footer`.
- Un seul `h1` par page, titres dans l'ordre (pas de saut de niveau).
- `lang="fr"` sur la balise `html`.

## Accessibilité (RGAA niveau AA)
- Contraste minimum 4,5:1 pour le texte (3:1 pour les gros textes).
- Zones cliquables d'au moins 44 × 44 px.
- Jamais d'information transmise par la couleur seule (ex. siège pris = couleur + icône).
- Texte alternatif sur les images utiles, `aria-hidden="true"` sur les images décoratives.
- Navigation possible au clavier, focus visible.
- Champs de formulaire toujours liés à un `label`.

## Design
- Couleurs : fond #15161c, cartes #1f2129, texte #f3f1ec, secondaire #a9a7a1, accent #f2b84b.
- Approche mobile-first.

## Git
- Branches : `main` (stable), `dev` (intégration), `feat/<nom>` pour chaque fonctionnalité.
- Commits au format Conventional Commits : `feat:`, `fix:`, `docs:`, `chore:`, `style:`, `refactor:`.
- Ne jamais commiter le fichier `.env`.