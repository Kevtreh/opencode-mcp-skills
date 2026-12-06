---
name: MCP SEUS Community
description: Utiliser l'API MCP SEUS (s.eus) — profil, posts, médias, commentaires, feed, domaines, DNS, SSL et hébergement en lecture. Charger avant tout appel à tools.seus.*.
---

# MCP SEUS Community

## Quand charger ce skill

- Toute opération sur le compte SEUS : profil, publications, médias, commentaires, feed.
- Gestion des domaines, enregistrements DNS et certificats SSL.
- Dès qu'un appel `tools.seus.*` est prévu.

## Accès et authentification

- Serveur MCP **remote** : `https://s.eus/api/mcp`.
- Protocole **legacy** (JSON-RPC 2.0 sans état), `oauth: false`.
- Authentification par **token personnel** `mbt_...` stocké dans `C:\Users\kevtreh\.config\opencode\opencode.json` (`mcp.servers.seus.headers.Authorization`).
- **Ne jamais recopier ni afficher ce token.** Pour le révoquer : `s.eus/settings/tokens`.
- Limite : **60 requêtes/minute par token**. Grouper les lectures, éviter les boucles.

## Convention d'appel

- Les outils apparaissent sous `tools.seus.<nom>` (62 outils).
- Découvrir un outil : `search({ namespace: "seus", query: "..." })`.
- Appeler : `await tools.seus.nom_outil({ ... })`.

## Familles d'outils

| Domaine | Exemples |
|---|---|
| Profil | `get_profile`, `get_stats` |
| Domaines | `domains_list` |
| DNS | `dns_zones`, `dns_zone_export`, enregistrements |
| Posts / médias / commentaires / feed | outils de contenu |
| SSL | outils de certificats |
| Hébergement | lecture seule via MCP |

## Workflow recommandé

1. `get_profile` pour confirmer l'identité et les droits.
2. Pour un domaine : `domains_list` puis vérifier statut, expiration et nameservers.
3. Pour le DNS : `dns_zones` / export de zone **avant** toute modification.
4. Annoncer le changement exact (enregistrement, type, valeur, TTL) et attendre confirmation.
5. Appliquer, puis relire la zone pour vérifier.

## Pièges connus

- L'**hébergement** (espaces, MySQL, FTP, SSL cPanel) n'est **pas** exposé via le MCP : les endpoints `/api/hosting/*` exigent un cookie de session. Passer par le navigateur (`browsermcp`) sur un onglet `s.eus`.
- Le protocole legacy ne fournit ni prompts ni ressources MCP, seulement des outils.
- 60 req/min : une boucle non bornée peut bloquer le token temporairement.
- Domaine vérifié : `kevtreh.fs.kg` (actif, expire le 2027-11-30, NS `a.ns.fs5.net` / `b.ns.fs5.net`, synchronisé).
- `kevtreh.us.kg` est géré chez Cloudflare (zone encore `pending`) : ne pas modifier ses NS ici sans vérifier le registrar.
- Le token est en clair dans le fichier de config : ne pas le commiter, ne pas le coller dans un skill ou un dépôt.

## Sécurité et garde-fous

- Confirmer avant : suppression de contenu, changement DNS, révocation de certificat.
- Un changement DNS peut couper un site : toujours proposer un retour arrière.
- Ne pas élargir les droits du token sans nécessité.
- Ne jamais journaliser l'en-tête `Authorization`.

## Exemples

```js
const me = await tools.seus.get_profile();
const domains = await tools.seus.domains_list();
const zones = await tools.seus.dns_zones();
```
