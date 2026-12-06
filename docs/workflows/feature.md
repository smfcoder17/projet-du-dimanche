# Workflow Fonctionnalité : de l'idée au code relu

Entrée : un morceau du projet à construire, même décrit en une phrase.
Sortie : du code qui marche, testé, relu par des agents indépendants, présenté avec un rapport honnête.

```
Idée → [0 Questions] → Plan + schémas → 🔒 Plan validé
     → [1 Conception critiquée] → [2 Construction] → [3 Relecture] (≤ 3 boucles)
     → [4 Rapport] → 🔒 Validation → [5 Commit / PR]
```

## Phase 0 : les questions

But : couvrir tous les angles avant d'écrire quoi que ce soit.

1. Reformuler la fonctionnalité en deux phrases. Relire d'abord `BRIEF.md` et `JOURNAL.md` de l'épisode pour ne pas reposer une question déjà tranchée.
2. Poser des questions **par séries courtes**, avec des options proposées. Angles à couvrir, dans l'ordre où ils débloquent le plus :
   - **Qui** : quel utilisateur, dans quelle situation ?
   - **Quoi** : le geste exact et le résultat qu'on voit à l'écran, avec les mots du métier ;
   - **Périmètre** : ce qui est dedans, ce qui est dehors (écrit noir sur blanc) ;
   - **Cas limites** : vide, énorme, erreur, réseau coupé, double clic, téléphone ;
   - **Échecs** : que voit l'utilisateur quand ça rate ? Qu'est-ce qui ne se défait pas ?
   - **Succès** : à quoi voit-on que c'est réussi ?
3. On continue tant qu'un angle reste flou, et on s'arrête dès que l'humain dit « assez ».
4. **Avocat du diable** : relire toutes les réponses en cherchant l'angle oublié (« qu'est-ce qui ferait rater la démo ? »). S'il y en a un, une dernière série.
5. Écrire le plan (gabarit ci-dessous) dans `episodes/<slug>/plans/<fonctionnalite>.md` et le présenter.

🔒 **Validation n°1 : l'humain valide le plan.** Sans validation, on s'arrête là.

### Gabarit du plan (une à deux pages, zéro jargon)

```markdown
# <Nom de la fonctionnalité>

## L'histoire
En tant que <qui>, je veux <quoi>, afin de <pourquoi>.

## Critères d'acceptation
Ce qu'on voit à l'écran ou en sortie, jamais « la fonction X retourne Y ».
- Étant donné <situation>, quand <geste>, alors <résultat visible>.

## Hors périmètre
- <Ce qu'on ne fait pas, et pourquoi.>

## Le parcours
<Diagramme Mermaid `sequenceDiagram` : les personnes et les objets du métier, avec les mots du produit.>

## Les objets
<Diagramme Mermaid `classDiagram` : les objets du domaine et leurs liens, en mots simples.>

## Questions ouvertes
<Ce qui reste à trancher. Rien : l'écrire.>
```

## Phase 1 : la conception, critiquée avant de coder

1. Proposer la conception : fichiers touchés, modèle de données, flux, ce qu'on réutilise.
2. **La faire critiquer** par un agent indépendant (qui n'a pas écrit la conception) : sur-ingénierie, alternative plus simple, faille de sécurité, donnée privée qui fuirait.
3. Noter la conception retenue, la critique et les arbitrages dans le plan, section « Conception ». Les pistes écartées y sont, avec leur raison.

## Phase 2 : construire

1. **La version la plus simple d'abord**, celle qui satisfait les critères d'acceptation.
2. Les tests sont écrits **à partir des critères d'acceptation**, pas à partir du code.
3. **Auto-relecture** : relire son propre diff comme un relecteur hostile, simplifier, vérifier la règle « rien de privé ».
4. Les vérifications du projet passent (tests, typage, lint, selon la stack de l'épisode).
5. Une entrée datée dans `JOURNAL.md` : quoi, pourquoi, comment c'est vérifié.

## Phase 3 : la relecture

Suivre [`relecture.md`](relecture.md). Règles clés :

- **3 boucles de correction maximum.** Ce qui reste rouge après part au rapport au lieu d'être caché.
- Chaque boucle reteste **tout** ce qui était rouge, pas seulement le dernier point corrigé.

## Phase 4 : le rapport

Écrire le rapport (format dans `relecture.md`) à la fin du plan, et le présenter à l'humain avec les captures.

🔒 **Validation n°2 : l'humain valide le rapport.** C'est là qu'il voit les désaccords entre relecteurs et ce qui a été laissé de côté.

## Phase 5 : commit et PR

1. Commit sur la branche de l'épisode : `ep<numéro>: <ce que fait la fonctionnalité>`, après accord de l'humain.
2. Si le projet est assez gros pour avoir des PR internes (branche de fonctionnalité vers la branche d'épisode), la PR contient le résumé et le lien vers le rapport.
3. **La fusion appartient à l'humain.**
