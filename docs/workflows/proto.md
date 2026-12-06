# Workflow Prototype : voir vite, décider, jeter ou garder

Entrée : « je veux voir à quoi ça ressemblerait », une intuition à vérifier, une techno ou une API à essayer.
Sortie : une **décision** (on y va / on n'y va pas / on change d'idée) appuyée sur quelque chose de concret.

Règle d'or : **un prototype ne devient jamais du code du projet en douce.** S'il est bon, on le reconstruit proprement avec [`feature.md`](feature.md). Le prototype est une preuve, pas une fondation.

## Phase 0 : la question

Une ou deux séries de questions, pas plus :

- **À quelle question le prototype doit-il répondre ?** (« est-ce que l'écran est clair ? », « est-ce que l'API renvoie ce qu'il faut ? », « est-ce que c'est assez rapide ? ») Une question par prototype : deux questions, deux prototypes.
- **À quoi ressemble une réponse ?** Une maquette cliquable, une mesure, un rendu, une démo d'API.
- **Combien de temps ?** Une heure ou deux par défaut. Au-delà d'une demi-journée, c'est une fonctionnalité déguisée : passer à `feature.md`.

Pas de document à valider : une reformulation en trois lignes que l'humain confirme d'un mot.

## Phase 1 : choisir le support, du plus jetable au moins jetable

1. **Maquette hors du code** : un fichier HTML autonome ou un artifact, sans toucher au projet. Premier choix pour tout ce qui est visuel.
2. **Script isolé** : `episodes/<slug>/spikes/<nom>/`, pour tester une bibliothèque, une API, un algorithme. Il n'importe rien du code de l'app.
3. **Branche spike** : `spike/<slug>` depuis la branche de l'épisode, quand il faut le vrai contexte de l'app. Pas d'exigence de qualité, jamais fusionnée, supprimée après la décision.

## Phase 2 : construire vite

- Le chemin le plus court vers la réponse : données en dur, style approximatif, cas limites ignorés. C'est assumé, et c'est dit.
- À la fin du temps prévu, on montre l'état, fini ou pas.
- Seule exigence : ce qu'on montre est **honnête**. Pas de résultat truqué qui ferait décider sur du faux.

## Phase 3 : montrer et décider

1. Montrer : capture, maquette cliquable, chiffres, sortie de commande.
2. Dire ce que le prototype **ne prouve pas** (ce qui a été ignoré pour aller vite).
3. 🔒 **L'humain décide** : on y va, on n'y va pas, ou on change de question.

## Phase 4 : la suite

- **On y va** : lancer `feature.md`. Le prototype et la décision servent d'entrée aux questions, qui seront plus courtes. Le code du prototype peut servir de référence, pas de base.
- **On n'y va pas / on change** : écrire la décision et sa raison dans `JOURNAL.md`. Une décision non écrite sera retentée dans un mois.
- Dans tous les cas : branche spike supprimée. Un script isolé utile peut rester dans `spikes/` avec une ligne d'explication en tête ; sinon, il est supprimé.

Un bon prototype raté fait souvent un bon moment de vidéo : garder la capture.
