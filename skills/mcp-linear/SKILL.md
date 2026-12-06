---
name: MCP Linear
description: Gérer Linear via MCP — issues, projets, cycles, documents, commentaires, équipes, statuts, labels. Charger avant tout appel à tools.linear.*.
---

# MCP Linear

## Quand charger ce skill

- Créer, lire ou mettre à jour une issue, un projet, un cycle, un document ou un commentaire Linear.
- Rechercher des issues ou suivre l'activité d'une équipe.
- Dès qu'un appel `tools.linear.*` est prévu.

## Accès et authentification

- Serveur MCP **remote** : `https://mcp.linear.app/mcp`, connexion **OAuth**.
- Workspace connecté : **PhoneNAS** (`selvinokevin@gmail.com`), permissions **Read + Write**, toutes les équipes.
- Révocation : Linear → Settings → **Applications** → `opencode`.

## Convention d'appel

- Les outils acceptent des **références lisibles** : `LIN-123`, nom/clé d'équipe, `me`.
- Utiliser `list_issues` pour les requêtes structurées (assigné à `me`, équipe, statut, label, projet, cycle) et son paramètre `query` pour la recherche par mots-clés.
- Pagination : si `hasNextPage` est vrai, repasser le `cursor` retourné.
- `save_*` crée **et** met à jour : sans `id` → création ; avec `id` → mise à jour ; ne transmettre que les champs modifiés.
- Pour éditer un long texte : `patch` plutôt que de renvoyer tout le contenu.

## Workflow recommandé

1. Identifier l'équipe (`team`) — obligatoire pour créer une issue.
2. Lire les **statuts** et **labels** de cette équipe (`list_issue_statuses`, `list_issue_labels`) : ils diffèrent d'une équipe à l'autre.
3. Chercher une issue existante (`list_issues` + `query`) pour éviter les doublons.
4. Créer ou mettre à jour, puis relire l'issue pour vérifier.
5. Pour les commentaires : `list_comments` (le détail d'une issue ne les inclut pas).

## Pièges connus

- `get_issue` **ne contient pas** la discussion → appeler `list_comments`.
- Les statuts et labels sont **propres à chaque équipe** ; ne pas réutiliser un ID d'une autre équipe.
- Le paramètre `labels` de `save_issue` **remplace** l'ensemble des labels ; utiliser `addLabels` / `removeLabels` pour un ajout/retrait ciblé.
- Les mentions `@displayName` notifient dans les commentaires et mises à jour ; dans les descriptions et documents elles sont silencieuses. Pour notifier : `<user id="…" notify />`.
- Les notes d'agent détaillées vont dans une section repliable `+++ Agent notes` … `+++`.
- Ne pas appeler `list_teams` / `list_users` sans nécessité : les références humaines suffisent.

## Sécurité et garde-fous

- Vérifier les doublons avant toute création.
- Confirmer avant de fermer, supprimer ou réassigner en masse.
- Ne pas mentionner (`notify`) quelqu'un sans demande explicite.
- Ne pas modifier les labels/statuts d'une équipe sans connaître sa configuration.

## Exemples

```js
const mine = await tools.linear.list_issues({ assignee: "me", limit: 20 });
const statuses = await tools.linear.list_issue_statuses({ team: "PhoneNAS" });
const issue = await tools.linear.get_issue({ id: "LIN-123" });
const comments = await tools.linear.list_comments({ issueId: "LIN-123" });
```
