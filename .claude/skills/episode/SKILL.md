---
name: episode
description: "Démarre un nouvel épisode du Projet du dimanche : choix du projet, numéro et slug, branche et dossier depuis le modèle, brief cadré par questions puis validé, construction, préparation de la sortie. Utiliser quand l'utilisateur dit /episode, « nouvel épisode », « on attaque le projet de la semaine », ou veut préparer la sortie d'un épisode."
---

1. Lis en entier `docs/workflows/episode.md` à la racine du repo, ainsi que `docs/conventions.md` et `CLAUDE.md`, puis suis les phases dans l'ordre. Les validations 🔒 sont bloquantes : ne passe jamais l'une d'elles sans un accord explicite de l'utilisateur.
2. Avec Claude Code :
   - **Questions** : utilise `AskUserQuestion` (options proposées + réponse libre), une série à la fois, en t'adaptant aux réponses.
   - **Propositions** : `gh issue list --label proposition` pour lister les projets proposés, si `gh` est installé et connecté. Sinon, demande à l'utilisateur.
   - **Phase 3** : pour chaque morceau du découpage, enchaîne sur le skill `/proto`, `/feature` ou `/bug`.
3. Règles absolues : rien de privé dans le repo (voir `CLAUDE.md`), pas de push ni de merge sans demande explicite de l'utilisateur.
