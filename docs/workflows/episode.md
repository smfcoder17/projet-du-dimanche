# Workflow Épisode : de la demande à la sortie du dimanche

Entrée : une idée de projet (une proposition reçue en issue, une idée de la banque, une personne rencontrée).
Sortie : un dossier d'épisode complet, fusionné dans `main` le dimanche, avec sa fiche, son journal et un projet qui tourne.

```
Choix du projet → Numéro + slug → Branche + dossier → Brief (questions) → 🔒 Brief validé
  → Construction (/proto, /feature, /bug) → Fiche + démo → 🔒 Validation → PR vers main → Sortie
```

## Phase 0 : choisir le projet

1. Si l'humain arrive avec un projet, on part de celui-là. Sinon, lister les issues ouvertes avec le label `proposition` et proposer les 3 plus adaptées à un épisode, avec une phrase chacune.
2. Un bon projet du dimanche :
   - résout un **vrai problème** d'une personne identifiable (on peut dire « pour qui » en une phrase) ;
   - se **montre bien à l'écran** : un avant/après visible, une démo qui tient en 30 secondes ;
   - tient en **un week-end** de travail avec l'IA. Plus gros : on en fait une première version, le reste est dit hors périmètre ;
   - **n'exige aucune donnée privée** pour fonctionner en démo.
3. L'humain choisit. Si c'est une proposition, ajouter le label `retenue` à l'issue.

## Phase 1 : numéro, slug, branche, dossier

1. Numéro : le plus grand numéro de `episodes/` sur `main` + 1, sur trois chiffres. Vérifier aussi les branches `ep*` existantes pour ne pas reprendre un numéro en cours.
2. Slug : `ep<numéro>-<nom-du-projet>-<type>` selon [conventions.md](../conventions.md). Le proposer à l'humain, il valide ou corrige d'un mot.
3. Créer la branche depuis `main` à jour : `git switch main && git pull && git switch -c <slug>`.
4. Copier `episodes/_modele/` vers `episodes/<slug>/` et remplir l'en-tête de `README.md` (numéro, nom, type).
5. Première entrée datée dans `JOURNAL.md` : « Épisode lancé, projet choisi parce que… ».

## Phase 2 : le brief

But : savoir exactement ce qu'on construit avant d'écrire du code. Une incompréhension coûte cinq minutes ici, et un épisode raté plus tard.

1. Reformuler le projet en deux phrases.
2. Poser des questions **par séries courtes** (3 à 4 questions, avec des options proposées), série après série, tant qu'un point reste flou :
   - **Pour qui** : la personne, son métier, comment elle fait aujourd'hui, ce qui l'agace.
   - **Le moment « waouh »** : le geste qu'on montrera à la fin de la vidéo.
   - **Périmètre** : ce qui est dans la version du dimanche, et ce qui n'y est pas.
   - **Contraintes** : budget, outils déjà utilisés par la personne, appareil (téléphone, ordinateur), langue.
   - **Données** : ce qu'il faut pour la démo, et comment l'inventer.
   - **Stack** : la plus simple qui fait le travail, et pourquoi.
3. Dernier passage « avocat du diable » : qu'est-ce qui ferait rater la démo de dimanche ? S'il y a un trou, une dernière série de questions.
4. Écrire `BRIEF.md` (le gabarit est dans le dossier) et le présenter.

🔒 **Validation n°1 : l'humain valide le brief.** Ses corrections sont intégrées et le brief est présenté de nouveau. Pas de code avant.

Commit : `ep<numéro>: brief validé`.

## Phase 3 : construire

Découper le brief en 2 à 5 morceaux livrables, notés dans `BRIEF.md` § « Découpage ». Puis, pour chaque morceau :

- une incertitude (« est-ce que cette API fait ce qu'on veut ? », « à quoi ressemblerait l'écran ? ») : [`proto.md`](proto.md) ;
- un morceau clair : [`feature.md`](feature.md) ;
- un bug : [`bug.md`](bug.md).

Le journal est tenu au fil de l'eau : décisions, impasses, le prompt qui a débloqué la situation, le moment où l'IA s'est trompée. C'est ce qui rend la vidéo intéressante.

## Phase 4 : préparer la sortie

1. Compléter le `README.md` de l'épisode : le problème, ce qu'on a construit, une capture, comment le lancer en local (commandes testées depuis un clone propre), ce qui n'est pas fait, ce qu'on a appris.
2. Vérifier le dossier comme un inconnu le ferait : clone neuf, `.env.example` copié, l'app démarre en suivant uniquement le README.
3. Relire tout le diff de la branche pour la règle « rien de privé » : secrets, vraies données, captures avec des informations du client.
4. Présenter à l'humain : la fiche, la démo, la liste de ce qui n'est pas fait.

🔒 **Validation n°2 : l'humain valide la sortie.**

## Phase 5 : sortie

1. PR de la branche de l'épisode vers `main`, titre `Épisode <numéro> : <nom du projet>`. Le corps reprend le résumé de la fiche et le lien de la vidéo s'il existe.
2. Dans la même PR : la ligne de l'épisode dans le tableau du `README.md` racine.
3. Fusion **par l'humain**, puis tag `ep<numéro>-sortie` sur le commit de fusion.
4. La branche de l'épisode n'est pas supprimée : elle reste l'état du projet à la fin de l'épisode.
5. Si l'épisode venait d'une proposition, commenter l'issue avec le lien de la vidéo et la fermer.
