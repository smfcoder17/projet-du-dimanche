# La relecture : plusieurs agents indépendants, un rapport, zéro complaisance

Brique partagée de [`feature.md`](feature.md) et [`bug.md`](bug.md). Principe : **on ne croit pas l'agent qui a écrit le code.** Chaque rôle attaque le travail avec sa propre mission, rend un verdict sans voir celui des autres, puis un coordinateur rassemble le tout.

## Les rôles

| # | Rôle | Mission | Comment |
|---|---|---|---|
| 1 | **Testeur utilisateur** | Dérouler les vrais parcours de l'utilisateur dans l'app qui tourne, y compris les parcours voisins | Navigateur piloté ou commandes réelles, une capture à chaque étape clé |
| 2 | **Critique de l'interface** | Juger l'écran : clarté, états vides / chargement / erreur, textes, mobile | Compare les captures aux bonnes pratiques du type d'écran. Critique franchement, sans politesse inutile |
| 3 | **Relecteur adversarial** | Trouver les bugs dans le diff : logique, valeurs nulles, cas oubliés | Lit le diff avec l'intention de le refuser. Chaque constat = `fichier:ligne` + scénario d'échec concret |
| 4 | **Chasseur de cas limites** | Casser la fonctionnalité : vide, énorme, accents et emojis, réseau coupé, double clic | Manipulations réelles dans l'app, puis lecture du code pour viser les entrées non vérifiées |
| 5 | **Gardien de l'existant** | Retester ce qui marchait déjà autour du changement | Part des critères d'acceptation des fonctionnalités précédentes de l'épisode |
| 6 | **Sécurité et données** | Secrets dans le code, données privées, injections (SQL, prompt, XSS), droits d'accès | Lit chaque route et chaque champ de saisie touchés ; prouve une faille par ce qui s'affiche, pas par la théorie |
| 7 | **Coordinateur** | Lire tous les verdicts, écarter les faux positifs en le justifiant, hiérarchiser, **approuver ou refuser** | Le seul qui voit tout le monde. Idéalement un autre modèle que celui qui a écrit le code |

Sur un petit changement, les rôles 1, 2 et 5 peuvent répondre « non concerné » avec une raison, jamais en silence. Les rôles 3, 6 et 7 sont toujours là.

**Indépendance** : chaque rôle démarre sans voir les verdicts des autres. Avec Claude Code, ce sont des sous-agents lancés en parallèle. Sans sous-agents, des sessions séparées l'une après l'autre, sans partage de contexte.

**Un second modèle, si tu en as un** : faire jouer le relecteur adversarial ou le coordinateur par un modèle différent de celui qui a codé attrape d'autres erreurs. C'est un plus, pas une obligation. Ne jamais faire semblant : si le second avis n'a pas pu être obtenu, le rapport le dit.

## Le verdict (même format pour tous les rôles)

```markdown
### Verdict : <rôle>
**Résultat : OK | À CORRIGER | NON CONCERNÉ (raison)**

| Gravité | Constat | Preuve |
|---|---|---|
| bloquant / majeur / mineur | <une phrase factuelle> | <fichier:ligne, capture, commande et sa sortie> |

**Ce que je n'ai pas pu tester :** <liste, ou « rien »>
```

- `bloquant` : la fonctionnalité ment à l'utilisateur, casse l'existant ou expose une donnée. À CORRIGER.
- `majeur` : vrai défaut mais contournable. À CORRIGER, sauf si le coordinateur justifie le contraire.
- `mineur` : à noter, ne bloque pas.
- **Un constat sans preuve n'existe pas.**

## La boucle

1. Les rôles 1 à 6 rendent leurs verdicts, en parallèle si possible.
2. Le coordinateur lit tout, écarte les faux positifs en disant pourquoi, et rend **APPROUVÉ** ou **REFUSÉ** avec la liste des corrections.
3. Refusé : on corrige, puis on reteste **tout ce qui était rouge**. **3 boucles maximum** ; au-delà, on s'arrête et l'état réel part au rapport.

**Les désaccords** : quand deux rôles se contredisent, les deux avis vont au rapport avec l'arbitrage proposé. Effacer un désaccord est une faute.

## Le rapport

```markdown
# Rapport de relecture : <fonctionnalité ou bug>

## Verdict : APPROUVÉ / APPROUVÉ AVEC RÉSERVES / REFUSÉ
<Deux phrases : ce qui a été livré, ce qu'en disent les relecteurs.>

## Rôles
| Rôle | Verdict | Bloquants | Majeurs | Mineurs |
|---|---|---|---|---|

## Captures
<Les parcours clés, avant/après si utile.>

## Désaccords
<Chaque désaccord avec l'arbitrage proposé. « Aucun » s'écrit.>

## Resté rouge / pas testé
<C'est ici qu'on juge l'honnêteté du rapport. « Rien » s'écrit.>

## Boucles : N/3
```
