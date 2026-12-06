---
name: MCP Cloudflare
description: Gérer Cloudflare via MCP — zones, DNS, Workers, R2, D1, KV, Pages, tokens, analytics, firewall. Charger avant tout appel à tools.cloudflare.* (plus de 3000 outils).
---

# MCP Cloudflare

## Quand charger ce skill

- Toute lecture ou modification d'une ressource Cloudflare : zone, DNS, Worker, R2, D1, KV, Pages, WAF, analytics, token.
- Dès qu'un appel `tools.cloudflare.*` est prévu.

## Accès et authentification

- Serveur MCP **remote** : `https://mcp.cloudflare.com/mcp`.
- Connexion **OAuth** via OpenCode. Aucun token API n'est stocké dans `opencode.json`.
- Révocation : `dash.cloudflare.com` → Mon profil → **Applications connectées** → `opencode`.
- Le catalogue expose **~3043 outils**. Ne jamais deviner un nom : `search({ namespace: "cloudflare", query: "..." })`.

## Convention d'appel

Chaque outil correspond à une opération API et prend souvent `path`, `query`, `headers`, `body` :

```js
await tools.cloudflare.zones_list();
await tools.cloudflare.dns_records_list({
  path: { zone_id: "..." },
  query: { per_page: 100 },
});
```

## Workflow recommandé

1. `user_tokens_verify` n'est **pas** un test valable en OAuth (voir pièges).
2. Identifier les IDs : `accounts_list`, `zones_list`, puis l'ID de la ressource.
3. Lire l'état actuel avant d'écrire.
4. Pour un changement destructif ou en production : annoncer la cible exacte et attendre confirmation.
5. Écrire, puis **relire** pour vérifier.
6. Paginer (`page`, `per_page`) et inspecter tous les résultats avant de conclure.

## Pièges connus

- `user_tokens_verify` renvoie **HTTP 401 « Invalid API Token »** avec OAuth : c'est normal. Tester avec `zones_list`.
- La création d'un token dans le dashboard exige le scope **« Account API Tokens Write »** ; sinon le bouton `Authorize` reste bloqué sur « Authorizing… ».
- Une erreur de permission nomme le scope manquant : le lire avant de réessayer.
- Certaines opérations exigent un `account_id` : le récupérer via `accounts_list`, ne pas le supposer.
- Zone connue : `kevtreh.us.kg`, id `a3c9b1057933cc8ab84d16c43daad74b`, statut **`pending`** tant que les NS assignés par Cloudflare ne sont pas configurés chez le registrar.
- L'outil `docs` explique la sémantique d'un produit : le consulter avant une opération complexe.

## Sécurité et garde-fous

- Ne jamais afficher un token API, un secret R2 ou une clé Workers en clair.
- Confirmer explicitement avant : suppression de zone, purge de cache, changement DNS, déploiement Worker en production, modification WAF.
- Ne pas modifier les NS d'une zone sans vérifier où le domaine est enregistré.
- Respecter les permissions OAuth ; ne pas tenter de contourner un refus.

## Exemples

```js
const zones = await tools.cloudflare.zones_list();
const accounts = await tools.cloudflare.accounts_list();
const records = await tools.cloudflare.dns_records_list({
  path: { zone_id: "a3c9b1057933cc8ab84d16c43daad74b" },
});
```
