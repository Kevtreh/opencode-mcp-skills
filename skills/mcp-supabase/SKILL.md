---
name: MCP Supabase
description: Gérer Supabase via MCP — projets, branches, tables, migrations, SQL, edge functions, storage, logs, advisors. Charger avant tout appel à tools.supabase.*.
---

# MCP Supabase

## Quand charger ce skill

- Inspecter ou modifier un projet Supabase : schéma, tables, migrations, SQL.
- Gérer les edge functions, le storage, les branches ou les logs.
- Dès qu'un appel `tools.supabase.*` est prévu.

## Accès et authentification

- Serveur MCP **remote** : `https://mcp.supabase.com/mcp`, connexion **OAuth**.
- Organisation : **Kevtreh's Org**. Scopes : DB/Storage/Edge Functions/Env en lecture-écriture ; secrets/analytics/organisations en lecture.
- Révocation : Supabase → Account → **Authorized applications**.
- **`project_id` est obligatoire** pour toute opération sur un projet.
- `list_projects` retourne actuellement une liste vide (aucun projet dans l'org).

## Convention d'appel

- Les outils apparaissent sous `tools.supabase.*` (37 outils).
- Découvrir : `search({ namespace: "supabase", query: "..." })`.
- Toujours résoudre le `project_id` via `list_projects` ou `get_project`.

## Workflow recommandé

1. `list_projects` → choisir le projet et noter son `project_id`.
2. **Avant toute modification de schéma** : inspecter les tables existantes (`list_tables`) et les migrations.
3. Écrire des migrations plutôt que des `ALTER` improvisés quand c'est possible.
4. Tester en local (CLI Supabase) avant d'appliquer sur le remote si un environnement local existe.
5. Après migration : vérifier le schéma et les advisors.
6. En cas de problème : commencer par les **issues**, **logs**, advisors sécurité/performance/santé.

## Pièges connus

- Le SQL s'exécute sur le **serveur de base de données** : ne jamais lire de fichiers serveur ni lancer de commandes OS via SQL.
- Les changements de schéma vont **directement** sur le projet distant : les appliquer avec prudence.
- Les migrations destructives (`DROP`, `TRUNCATE`, `DELETE` massif) exigent une confirmation explicite.
- Vérifier les politiques **RLS** avant d'exposer une table.
- Ne pas supposer qu'un projet existe : l'org peut être vide.

## Sécurité et garde-fous

- Confirmer avant toute suppression de table/colonne/données ou modification de politique RLS.
- Ne jamais afficher de secret, de clé de service ou de chaîne de connexion.
- Préférer une requête en lecture seule pour commencer (`SELECT`).
- Respecter les scopes OAuth ; ne pas tenter de contourner un refus.

## Exemples

```js
const projects = await tools.supabase.list_projects();
const tables = await tools.supabase.list_tables({ project_id: "..." });
```
