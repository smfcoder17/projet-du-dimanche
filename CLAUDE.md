# Règles du repo « Le Projet du dimanche »

Ce repo est **public**. Chaque semaine on y construit un projet pour une vraie personne, filmé pour une série YouTube publiée le dimanche. Ces règles valent pour toi et pour tout agent que tu lances.

## Avant toute chose

- Lis [`docs/conventions.md`](docs/conventions.md) : numéros, slugs, branches, dossiers.
- Pour un travail précis, suis le workflow correspondant dans [`docs/workflows/`](docs/workflows/) : c'est la source de vérité. Les skills de `.claude/skills/` ne font que t'y renvoyer.
- Un épisode ne touche que son dossier `episodes/<slug>/`. Si tu vois une amélioration des docs ou des skills, propose-la pour une branche `outillage/…` au lieu de la mélanger à l'épisode.

## Données : rien de privé, jamais

Tout ce que tu écris ici sera lu par n'importe qui.

- **Aucun secret** : pas de clé d'API, jeton, mot de passe, URL de base de données avec identifiants. Les secrets vont dans `.env` (ignoré par Git) ; tu maintiens un `.env.example` avec des valeurs factices (`OPENAI_API_KEY=sk-remplace-moi`).
- **Aucune donnée personnelle réelle** : noms, emails, téléphones, adresses, factures, captures d'écran d'outils du client. Les données de démo et les seeds sont **inventées** et le disent (`exemple.com`, `Client Démo`).
- **Rien sur la vie privée** de l'animateur ou du client au-delà de ce que le client a accepté de montrer dans l'épisode (en général : son métier, son problème, son prénom).
- Avant chaque commit, relis le diff en cherchant ces trois choses. En cas de doute, demande au lieu de commiter.

## Façon de travailler

- **Le cadrage d'abord** : rien ne se code avant que l'humain ait validé le brief (`/episode`) ou le plan de la fonctionnalité (`/feature`).
- **Le plus simple qui marche** : c'est un projet de week-end. Une stack connue, peu de dépendances, pas d'infrastructure qu'on ne peut pas expliquer en une phrase à l'écran.
- **Raconte ce que tu fais** : chaque décision qui compte va dans `episodes/<slug>/JOURNAL.md`. C'est la matière de la vidéo.
- **L'humain garde la main** sur ce qui ne se défait pas : pas de push, de merge, de déploiement ou de message envoyé à quelqu'un sans son accord explicite.
- **Honnêteté** : quand quelque chose ne marche pas ou n'a pas été testé, tu le dis. Une démo truquée est pire qu'une démo ratée.

## Langue

Docs, journal, commits et messages en français. Le code (noms de variables, fonctions) peut rester en anglais.
