# Démarrer : ton propre Projet du dimanche

Ce guide t'amène d'un ordinateur vide à ton premier épisode. Compte 15 minutes.

## 1. Ce qu'il te faut

- **Git** et un compte **GitHub**.
- **Claude Code**, l'agent de code d'Anthropic, en ligne de commande. Installation officielle : [code.claude.com/docs](https://code.claude.com/docs/en/overview).
  ```bash
  # macOS, Linux, WSL
  curl -fsSL https://claude.ai/install.sh | bash
  # Windows (PowerShell)
  irm https://claude.ai/install.ps1 | iex
  ```
  Il faut un abonnement Claude (Pro ou plus) ou une clé d'API Anthropic.
- **Optionnel** : la CLI GitHub (`gh`), pour que l'IA lise les propositions de projets et commente les issues.

Tu utilises un autre agent (Codex, Copilot, Cursor) ? Tout marche aussi : les workflows sont des fichiers Markdown dans `docs/workflows/`, et `AGENTS.md` dit à ton agent où les trouver. Seuls les raccourcis `/episode`, `/proto`… sont propres à Claude Code.

## 2. Ton repo

Sur GitHub, clique sur **Use this template** (ou **Fork**) en haut de ce repo, puis :

```bash
git clone https://github.com/<toi>/<ton-repo>.git
cd <ton-repo>
```

Vide le tableau des épisodes du `README.md` et les dossiers `episodes/ep*` qui ne sont pas les tiens : garde `episodes/_modele/`.

## 3. Les skills

Rien à installer : Claude Code charge automatiquement les skills du dossier `.claude/skills/` quand tu le lances dans le repo. Vérifie :

```bash
claude
> /episode
```

Si la commande apparaît, c'est prêt.

| Fichier | Ce qu'il fait |
|---|---|
| `.claude/skills/episode/SKILL.md` | Raccourci vers `docs/workflows/episode.md` |
| `.claude/skills/proto/SKILL.md` | Raccourci vers `docs/workflows/proto.md` |
| `.claude/skills/feature/SKILL.md` | Raccourci vers `docs/workflows/feature.md` |
| `.claude/skills/bug/SKILL.md` | Raccourci vers `docs/workflows/bug.md` |

Pour changer la façon de travailler, modifie le fichier de `docs/workflows/`, pas le skill : le skill ne fait que dire à Claude de le lire.

## 4. La semaine type

| Quand | Quoi | Commande |
|---|---|---|
| Lundi | Choisir le projet, créer la branche et le dossier, cadrer le brief avec la personne | `/episode` |
| Mardi à jeudi | Lever les doutes avec des prototypes, puis construire morceau par morceau | `/proto`, `/feature`, `/bug` |
| Vendredi | Préparer la sortie : fiche de l'épisode, test depuis un clone propre, vérification « rien de privé » | `/episode` (phase 4) |
| Samedi | Tournage et montage, à partir du `JOURNAL.md` | |
| Dimanche | Fusion dans `main`, tag, publication de la vidéo | `/episode` (phase 5) |

Adapte le rythme : l'important, c'est le cadrage validé avant le code et la vérification avant la sortie.

## 5. Les trois règles à garder

1. **Rien de privé dans le repo.** Les secrets vont dans `.env` (ignoré par Git), les données de démo sont inventées. La vérification automatique de `.github/workflows/secrets.yml` bloque les clés qui passeraient quand même.
2. **Tu valides, l'IA exécute.** Brief et plans sont validés par toi avant le code ; push et fusion sont toujours ta décision.
3. **Tiens le journal.** `JOURNAL.md` raconte la semaine : c'est ce qui rend la vidéo vivante et ce qui aide le prochain qui clonera ton projet.

## Questions fréquentes

**Je n'ai pas de client.** Prends une proposition dans les issues de ce repo, ou un problème de ton entourage (un commerçant, une association, un parent). Le projet doit juste servir à une vraie personne.

**Mon projet a besoin d'une clé d'API payante.** Mets-la dans `.env`, documente la variable dans `.env.example`, et dis dans le README de l'épisode combien ça coûte à faire tourner.

**La relecture par plusieurs agents prend du temps.** Sur un petit changement, `docs/workflows/relecture.md` permet de répondre « non concerné » pour certains rôles. Garde au moins le relecteur adversarial et la sécurité.
