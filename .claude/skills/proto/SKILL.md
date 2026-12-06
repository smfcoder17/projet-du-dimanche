---
name: proto
description: "Prototype jetable pour répondre à une seule question : question cadrée en 1-2 séries, maquette HTML, script isolé ou branche spike, démo honnête, décision on y va / on n'y va pas par l'utilisateur. Utiliser quand l'utilisateur veut prototyper, visualiser vite, essayer une API ou une techno, ou dit /proto."
---

1. Lis en entier `docs/workflows/proto.md` à la racine du repo et suis les phases dans l'ordre. Règle d'or : **un prototype ne devient jamais du code du projet en douce** ; s'il est retenu, il repasse par `/feature`.
2. Avec Claude Code :
   - **Questions** : `AskUserQuestion`, deux séries au maximum.
   - **Maquette** : un fichier HTML autonome (ou un artifact si tu es dans une interface qui en propose), sans toucher au code de l'épisode.
   - **Script isolé** : `episodes/<slug>/spikes/<nom>/`.
   - **Branche spike** : `spike/<slug>` depuis la branche de l'épisode, jamais fusionnée, supprimée après la décision.
3. La décision appartient à l'utilisateur ; écris-la avec sa raison dans `episodes/<slug>/JOURNAL.md`.
