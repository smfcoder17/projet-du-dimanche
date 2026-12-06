---
name: feature
description: "Construit une fonctionnalité de l'épisode : questions par séries, plan avec critères d'acceptation et schémas validé par l'utilisateur, conception critiquée, code et tests, relecture par plusieurs agents indépendants, rapport, commit. Utiliser quand l'utilisateur décrit une fonctionnalité à construire, dit /feature, « on ajoute… », ou enchaîne après un /proto retenu."
---

1. Lis en entier `docs/workflows/feature.md` à la racine du repo, puis `docs/workflows/relecture.md` quand tu arrives à la phase 3, et suis les phases dans l'ordre. Les deux validations 🔒 sont bloquantes.
2. Avec Claude Code :
   - **Questions** : `AskUserQuestion`, série par série, en t'adaptant.
   - **Critique de la conception et relecture** : lance chaque rôle comme un sous-agent séparé (outil Agent), en parallèle, sans lui montrer les verdicts des autres. Donne à chacun le diff, les critères d'acceptation et le format de verdict de `relecture.md`.
   - **Testeur utilisateur** : lance l'app et pilote-la avec les outils de navigateur ou de preview disponibles ; joins les captures. Si aucun outil de navigateur n'est disponible, le dire dans le verdict au lieu de deviner.
   - **Second modèle** : si l'utilisateur en a configuré un, utilise-le pour le relecteur adversarial ou le coordinateur. Sinon, écris-le dans le rapport ; ne simule jamais un avis tiers.
3. Règles absolues : rien de privé dans le repo, pas de commit, push ou merge sans demande explicite de l'utilisateur, journal de l'épisode tenu à jour.
