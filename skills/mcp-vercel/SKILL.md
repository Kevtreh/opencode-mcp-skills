---
name: MCP Vercel
description: Gérer Vercel via MCP — projets, déploiements, builds, logs, erreurs runtime, domaines, variables d'environnement, analytics, Blob, Edge Config, firewall. Charger avant tout appel à tools.vercel.*.
---

# MCP Vercel

## Quand charger ce skill

- Lister ou gérer des projets, déploiements, domaines, variables d'environnement.
- Diagnostiquer un build échoué ou une erreur en production.
- Dès qu'un appel `tools.vercel.*` est prévu.

## Accès et authentification

- Serveur MCP **remote** : `https://mcp.vercel.com`, connexion **OAuth**.
- Compte : **kevtreh** (`selvinokevin@gmail.com`), équipe **kevtreh's projects**, permissions **Read + Write** sur tous les projets actuels et futurs.
- Une vérification d'identité par code email peut être demandée lors de l'autorisation.
- Révocation : Vercel → Settings → **Security** → applications connectées.

## Convention d'appel

- Plus de **300 outils** : `search({ namespace: "vercel", query: "..." })` pour trouver le bon.
- Réutiliser les **IDs connus** (`teamId`, `projectId`, `deploymentId`) ; ne jamais les inventer.
- Ne découvrir que le scope manquant ; si la cible reste ambiguë, demander.

## Workflow recommandé

1. `get_auth_user` pour confirmer le compte et l'équipe par défaut.
2. Lister les projets (`teamId` si nécessaire) et récupérer l'ID.
3. **Build échoué** : lire l'état du déploiement puis les **build logs**.
4. **Erreur en production** : `get_runtime_errors` d'abord, puis `get_runtime_logs`.
5. Respecter les filtres projet/déploiement/environnement et la pagination ; inspecter chaque résultat.
6. Après une écriture, vérifier l'état réel avant de conclure.

## Pièges connus

- Distinguer une **panne observée** d'une **cause supposée**.
- Des données partielles doivent être signalées comme telles.
- `requires_user_action` : renvoyer l'URL du dashboard et laisser l'action en attente.
- Les mappings CLI de secours se trouvent dans `_meta["vercel.com/cli"]` si le MCP échoue.
- Les variables d'environnement ne se déchiffrent pas sans demande explicite.

## Sécurité et garde-fous

- Ne jamais demander ni imprimer d'identifiants, de secrets ou de clés privées (sauf un nouveau secret retourné par un outil).
- Ne pas déchiffrer les valeurs d'environnement sans demande.
- Confirmer avant : déploiement en production, promotion, rollback, suppression de projet/domaine, changement de variables.
- Vérifier les écritures avant de réessayer (éviter les doublons).

## Exemples

```js
const me = await tools.vercel.get_auth_user();
const errors = await tools.vercel.get_runtime_errors({ projectId: "prj_..." });
const logs = await tools.vercel.get_runtime_logs({ projectId: "prj_..." });
```
