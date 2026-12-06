# Conventions

Quelques règles simples pour que chaque épisode se retrouve facilement, que l'on regarde le repo dans un an ou que l'on ouvre une branche au hasard.

## Le nom d'un épisode (le slug)

Chaque épisode a un nom unique, le **slug**, qui sert à la fois de nom de branche et de nom de dossier. Il dit ce que c'est sans rien ouvrir :

```
ep<numéro>-<nom-du-projet>-<type>
```

- `numéro` : trois chiffres (`001`, `002`… `052`), pour que les épisodes restent triés même après la centième semaine.
- `nom-du-projet` : 2 à 4 mots en minuscules, sans accents, séparés par des tirets. Il décrit **le projet**, pas le client : `agenda-salon-coiffure`, pas `chez-sandrine`.
- `type` : un mot de la liste ci-dessous.

Exemples : `ep001-menu-qr-restaurant-webapp`, `ep002-devis-vocal-artisan-app`, `ep003-relances-factures-agent`.

### Types de projet

| Type | Ce que c'est |
|---|---|
| `webapp` | Une application web avec des écrans et des utilisateurs |
| `app` | Une application mobile |
| `site` | Un site vitrine ou une landing page |
| `agent` | Un assistant ou un agent IA qui raisonne et agit (y compris sur une messagerie) |
| `outil` | Un script, une automatisation, une extension ou une commande qui remplace une tâche répétitive |
| `dashboard` | Un tableau de bord, une analyse de données |
| `jeu` | Un jeu |

Si aucun ne convient, on en ajoute un ici plutôt que d'inventer un type pour un seul épisode.

## Les branches

| Branche | Rôle |
|---|---|
| `main` | Le repo publié : README, docs, skills, et les épisodes déjà sortis |
| `ep<numéro>-…` | Tout le travail d'un épisode (même nom que son dossier), ex. `ep001-menu-qr-restaurant-webapp` |
| `spike/<slug>` | Un essai jetable lancé par `/proto`, jamais fusionné, supprimé après la décision |
| `outillage/<sujet>` | Une amélioration des docs, des skills ou du modèle d'épisode |

Cycle d'un épisode :

1. `/episode` crée `<slug>` depuis `main` et le dossier `episodes/<slug>/`.
2. Toute la semaine, les commits vont sur cette branche. Les fonctionnalités passent par `/feature`, les essais par `/proto`, les bugs par `/bug`.
3. Le jour de la sortie, une PR fusionne la branche dans `main`, on ajoute le tag `ep<numéro>-sortie` et la ligne de l'épisode dans le README.
4. La branche reste en place : c'est l'état exact du projet à la fin de l'épisode, que les spectateurs peuvent cloner.

Un épisode touche **uniquement son dossier** `episodes/<slug>/` (plus la ligne du README à la sortie). Une amélioration des workflows découverte pendant l'épisode part sur une branche `outillage/…` séparée.

## Le dossier d'un épisode

Copié depuis [`episodes/_modele/`](../episodes/_modele/) :

```
episodes/ep001-menu-qr-restaurant-webapp/
├── README.md       ← la fiche : le client, le problème, ce qu'on a construit, comment le lancer, la vidéo
├── BRIEF.md        ← le cadrage validé avant de coder (ce qu'on fait, ce qu'on ne fait pas)
├── JOURNAL.md      ← ce qui s'est passé, jour par jour : décisions, impasses, prompts utiles
├── .env.example    ← les variables nécessaires, avec des valeurs factices
└── app/            ← le code (le nom du sous-dossier dépend de la stack)
```

Chaque épisode est **autonome** : sa propre stack, ses propres dépendances, ses propres instructions de lancement. Rien n'est partagé entre deux dossiers d'épisodes.

## Les commits

Format court, en français, avec le numéro de l'épisode :

```
ep001: ajoute la prise de rendez-vous
ep001: corrige le double créneau le samedi
outillage: précise le gabarit du brief
```

## Les issues

| Formulaire | Pour |
|---|---|
| Proposer un projet | Quelqu'un veut qu'on construise son projet dans la série |
| Signaler un bug | Un projet d'un épisode ne fonctionne pas comme prévu |

Labels : `episode:001` pour rattacher une issue à un épisode, `proposition` pour les idées de projets, `bug`, `retenue` quand une proposition est choisie pour un épisode.

## Les données

Voir la règle n°1 du [README](../README.md#règle-n1--tout-est-public) et la section « Données » de [CLAUDE.md](../CLAUDE.md). En résumé : données inventées, secrets dans `.env` (jamais commité), et un `.env.example` avec des valeurs factices.
