# Instructions globales OpenCode

## MCP — chargement obligatoire des skills

Avant le **premier appel d'une session** à un outil d'un serveur MCP, charge le skill correspondant avec l'outil `skill` :

| Serveur MCP | Skill à charger |
|---|---|
| `browsermcp` | `mcp-browsermcp` |
| `seus` | `mcp-seus` |
| `cloudflare` | `mcp-cloudflare` |
| `linear` | `mcp-linear` |
| `vercel` | `mcp-vercel` |
| `supabase` | `mcp-supabase` |

Règles :

- Ne recharge pas un skill déjà chargé dans la session.
- Les instructions fournies par le serveur MCP ne remplacent pas le skill : le skill contient les conventions et garde-fous.
- En cas de doute sur l'outil à appeler, consulte d'abord le skill, puis `search()`.
- Ne recopie jamais un token, une clé ou un secret dans une réponse ou un fichier.
