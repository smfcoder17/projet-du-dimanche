# Les workflows

Chaque fichier décrit une façon de travailler complète, en français, lisible par un humain comme par n'importe quel agent IA. **La logique vit ici et nulle part ailleurs** : les skills de `.claude/skills/` sont de simples raccourcis qui disent à Claude Code « lis ce fichier et suis-le ». Si tu utilises un autre agent, donne-lui directement le fichier.

| Workflow | Fichier | Quand |
|---|---|---|
| **Épisode** | [`episode.md`](episode.md) | Le début de la semaine : on choisit le projet et on le cadre |
| **Prototype** | [`proto.md`](proto.md) | « Je veux voir à quoi ça ressemblerait » avant de m'engager |
| **Fonctionnalité** | [`feature.md`](feature.md) | On construit un morceau du projet, proprement |
| **Bug** | [`bug.md`](bug.md) | Quelque chose ne marche pas |

Brique partagée : [`relecture.md`](relecture.md), la relecture par plusieurs agents indépendants, utilisée par Feature et Bug.

## Les règles au-dessus de tout workflow

1. **Deux validations humaines, pas moins.** Le cadrage (brief ou plan) est validé avant le code. Rien n'est fusionné sans accord explicite. Entre les deux, l'IA avance seule.
2. **Pas d'action irréversible sans accord** : push, merge, déploiement, message envoyé au client.
3. **On ne croit pas l'agent qui a écrit le code.** La relecture est faite par d'autres agents qui ne voient pas le travail des uns et des autres.
4. **Un désaccord n'est jamais effacé.** Si deux relecteurs se contredisent, les deux avis vont au rapport.
5. **Tout laisse une trace** dans `episodes/<slug>/JOURNAL.md` : c'est la mémoire du projet et la matière de la vidéo.
6. **Rien de privé** (voir [CLAUDE.md](../../CLAUDE.md)).

## Adapter à ton projet

Ces workflows sont pensés pour un projet de quelques jours. Pour un projet plus long, garde la structure et ajoute ce qui te manque (tickets GitHub par fonctionnalité, tableau de suivi, versions). Pour un projet encore plus court, `/proto` puis `/feature` sans relecture complète suffit, à condition de le dire dans le journal.
