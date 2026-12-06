# Workflow Bug : reproduire d'abord, corriger ensuite, ne jamais le revoir

Entrée : un comportement cassé, signalé par l'humain, par une issue, ou trouvé pendant la relecture.
Sortie : une correction prouvée par un test qui échouait avant et passe après.

Règle d'or : **un bug qu'on n'a pas reproduit est un bug qu'on n'a pas compris.** On ne touche pas au code avant la phase 2.

## Phase 0 : noter le signalement

1. Si le bug vient d'une issue, la lier. Sinon, noter le signalement **tel quel** dans `JOURNAL.md`, y compris ce qui est vague. Le vague se résout à la phase 1, pas en réécrivant.

## Phase 1 : reproduire

Reproduire le bug dans l'application qui tourne vraiment, et noter :

- les **étapes numérotées**, le minimum pour déclencher le bug ;
- une **capture** ou la sortie de commande du comportement cassé ;
- **attendu / observé**, une ligne chacun ;
- les logs utiles (console, serveur, réseau) ;
- depuis quand, si on peut le savoir (`git log`, `git bisect`).

Si le bug ne se reproduit pas après un effort sérieux : noter ce qui a été tenté et demander des précisions. Pas de correction « au cas où ».

## Phase 2 : trouver la cause

1. Remonter jusqu'à la **cause racine**, pas le symptôme : pouvoir dire « le bug existe parce que X », et le montrer dans le code.
2. Noter : la cause, pourquoi on ne l'a pas vue avant, les pistes écartées.
3. Si la cause révèle un chantier plus gros que la correction, la correction reste minimale et le chantier est noté à part.

## Phase 3 : test rouge, puis correction

1. **Écrire d'abord le test qui échoue**, à partir du comportement attendu par l'utilisateur. Il doit être rouge sur le code cassé, sinon il ne prouve rien.
2. Corriger avec le changement minimal qui le rend vert, sans casser les autres vérifications du projet.
3. Refaire les étapes de la phase 1 dans l'application : capture du comportement réparé, à côté de la capture cassée (un bon avant/après pour la vidéo).

## Phase 4 : relecture

Suivre [`relecture.md`](relecture.md), à la taille du correctif :

- correction locale : 3 rôles minimum (relecteur adversarial, chasseur de cas limites, gardien de l'existant) ;
- correction qui touche aux données, à l'authentification ou aux paiements : la relecture complète.

## Phase 5 : rapport et commit

1. Rapport court avec les captures avant/après, présenté à l'humain. 🔒 **Validation.**
2. Commit `ep<numéro>: corrige <le comportement>` (avec `Closes #N` si une issue existe), après son accord.
3. Entrée dans `JOURNAL.md` : la cause en une phrase et le nom du test qui garde le bug à distance.
