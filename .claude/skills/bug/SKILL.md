---
name: bug
description: "Corrige un bug sans jamais le revoir : reproduction documentée dans l'app réelle, cause racine, test rouge puis correction, captures avant/après, relecture indépendante, rapport. Utiliser quand l'utilisateur signale un bug, un comportement cassé, une régression, ou dit /bug."
---

1. Lis en entier `docs/workflows/bug.md` à la racine du repo, puis `docs/workflows/relecture.md` pour la phase 4, et suis les phases dans l'ordre. Règle d'or : **reproduire avant de toucher au code.**
2. Avec Claude Code :
   - **Reproduction** : lance l'app et reproduis le bug avec les outils de navigateur ou de preview disponibles (captures, logs de console) ou en ligne de commande ; tout va dans `JOURNAL.md`, et en commentaire de l'issue s'il y en a une (`gh issue comment`).
   - **Relecture** : sous-agents séparés (outil Agent), en parallèle, à la taille du correctif.
3. Règles absolues : validation de l'utilisateur avant le commit, rien de privé dans le repo, pas de push ni de merge sans demande explicite.
