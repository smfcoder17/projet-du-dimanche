# Le Projet du dimanche

Chaque semaine, on construit un vrai projet pour une vraie personne (une entreprise, un client, un créateur, toi peut-être) avec l'IA, du premier échange à la démo. L'épisode sort le **dimanche** sur YouTube, et tout le code est ici, en public.

Ce repo sert à deux choses :

1. **Les archives de la série** : un dossier et une branche par épisode, avec le code, le brief et ce qu'on a appris.
2. **Un environnement prêt à l'emploi** : des workflows et des skills Claude Code que tu peux copier pour lancer tes propres projets du dimanche.

> 🇬🇧 Each week we build a real project for a real person with AI, published on Sunday. Episodes, code and the AI workflows are public. Docs are in French.

---

## Les épisodes

| # | Projet | Pour qui | Type | Branche | Vidéo |
|---|---|---|---|---|---|
| _001_ | _à venir_ | | | | |

<!-- La ligne d'un épisode est ajoutée par le skill /episode. Format :
| 001 | [Nom du projet](episodes/ep001-nom-du-projet-type/) | Le client, en une phrase | webapp | [`ep001-nom-du-projet-type`](../../tree/ep001-nom-du-projet-type) | [Regarder](https://youtube.com/...) |
-->

**Tu veux qu'on construise ton projet ?** [Propose-le ici](../../issues/new?template=proposer-un-projet.yml). On en choisit un par semaine.

---

## Comment c'est organisé

```
.
├── README.md                 ← tu es ici : le concept et la liste des épisodes
├── CLAUDE.md / AGENTS.md     ← les règles que suit l'IA dans ce repo
├── docs/
│   ├── demarrer.md           ← installer l'environnement et lancer ton premier épisode
│   ├── conventions.md        ← branches, dossiers, commits, types de projet
│   └── workflows/            ← les méthodes de travail, lisibles par un humain ou n'importe quelle IA
│       ├── episode.md        ← la semaine type, de la demande à la publication
│       ├── proto.md          ← tester une idée vite, puis décider
│       ├── feature.md        ← construire une fonctionnalité proprement
│       ├── bug.md            ← corriger un bug sans jamais le revoir
│       └── relecture.md      ← la relecture par plusieurs agents indépendants
├── .claude/skills/           ← les commandes /episode, /proto, /feature, /bug pour Claude Code
├── episodes/
│   ├── _modele/              ← le dossier copié au début de chaque épisode
│   └── ep001-nom-du-projet-type/
└── .github/                  ← formulaires d'issues, modèle de PR, détection de secrets
```

**Une branche par épisode**, nommée `ep<numéro>-<nom-du-projet>-<type>`, par exemple `ep001-menu-qr-restaurant-webapp`. Tout le travail de la semaine se fait sur cette branche, dans le dossier du même nom, `episodes/ep001-menu-qr-restaurant-webapp/`. Le jour de la sortie, la branche est fusionnée dans `main` et marquée d'un tag `ep001-sortie`. Détails dans [docs/conventions.md](docs/conventions.md).

---

## Faire pareil chez toi

Il te faut [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) (ou un autre agent de code : les workflows sont de simples fichiers Markdown) et Git.

```bash
# 1. Récupère le repo (ou clique sur « Use this template » / « Fork » sur GitHub)
git clone https://github.com/<toi>/<ton-repo>.git
cd <ton-repo>

# 2. Lance Claude Code dans le dossier
claude

# 3. Démarre un épisode
/episode
```

Les skills de `.claude/skills/` sont chargés automatiquement quand Claude Code s'ouvre dans ce dossier. Le guide complet, avec la semaine type, est dans [docs/demarrer.md](docs/demarrer.md).

| Commande | Quand l'utiliser |
|---|---|
| `/episode` | Démarrer un nouvel épisode : choisir le projet, créer la branche et le dossier, cadrer le brief |
| `/proto` | « Je veux voir à quoi ça ressemblerait » : une maquette ou un essai jetable, puis on décide |
| `/feature` | Construire une fonctionnalité : questions, plan validé, code, relecture, PR |
| `/bug` | Quelque chose casse : reproduire, trouver la cause, test, correction |

---

## Règle n°1 : tout est public

Ce repo est public, donc **rien de privé n'y entre** : pas de clé d'API, de mot de passe, de `.env`, de vraies données clients (noms, emails, téléphones, factures), ni d'informations personnelles. Les clients de la série sont présentés avec leur accord, et les données de démo sont inventées. L'IA a la même consigne dans [CLAUDE.md](CLAUDE.md), et une vérification automatique bloque les secrets à chaque push.

## Licence

Le code est sous licence [Apache 2.0](LICENSE) : prends-le, modifie-le, construis dessus.
