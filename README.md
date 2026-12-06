# OpenCode MCP Skills

Skills [OpenCode](https://opencode.ai) prêts à l'emploi pour les serveurs MCP connectés.

| Skill | MCP | Usage |
|---|---|---|
| `mcp-browsermcp` | Browser MCP (Chrome) | Piloter le navigateur |
| `mcp-seus` | SEUS Community | Profil, posts, domaines, DNS |
| `mcp-cloudflare` | Cloudflare | Zones, DNS, Workers, R2, D1, KV |
| `mcp-linear` | Linear | Issues, projets, cycles, documents |
| `mcp-vercel` | Vercel | Projets, déploiements, logs |
| `mcp-supabase` | Supabase | Projets, tables, migrations, SQL |

## Installation

Copier dans le dossier global OpenCode :

```powershell
# Windows
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\skills" | Out-Null
Copy-Item -Recurse .\skills\* "$env:USERPROFILE\.config\opencode\skills\"
Copy-Item .\AGENTS.md "$env:USERPROFILE\.config\opencode\AGENTS.md"
```

```bash
# macOS / Linux
mkdir -p ~/.config/opencode/skills
cp -R ./skills/* ~/.config/opencode/skills/
cp ./AGENTS.md ~/.config/opencode/AGENTS.md
```

Ouvrir une nouvelle session OpenCode : les skills sont découverts automatiquement dans `~/.config/opencode/skills`.

## Utilisation

- **Automatique** : la règle de `AGENTS.md` demande de charger le skill correspondant avant le premier appel d'un MCP dans une session.
- **Manuel** : mentionner `@mcp-cloudflare` dans le prompt, ou appeler l'outil `skill` avec l'ID du skill.

## Structure

```text
.
├── AGENTS.md
└── skills/
    ├── mcp-browsermcp/SKILL.md
    ├── mcp-seus/SKILL.md
    ├── mcp-cloudflare/SKILL.md
    ├── mcp-linear/SKILL.md
    ├── mcp-vercel/SKILL.md
    └── mcp-supabase/SKILL.md
```

## Mise à jour

Modifier ce dépôt puis recopier `skills/` et `AGENTS.md` dans `~/.config/opencode/`.

## Sécurité

- Aucun secret n'est stocké dans ce dépôt.
- Les tokens (ex. SEUS) restent dans `~/.config/opencode/opencode.json`, hors dépôt.
- Les connexions Cloudflare, Linear, Vercel et Supabase passent par OAuth, révocable côté fournisseur.
