# GitHub Skill Publisher

Publica skills no GitHub como repositórios, com suporte multi-agente e instalação via secure-skill-installer.

## Instalação

### Via secure-skill-installer (recomendado)

A skill pode ser instalada em qualquer agente compatível:

```bash
# Para OpenCode/opencode
npx skills add github:armel-felipe/skill-github-skill-publisher

# Para agents
npx skills add github:armel-felipe/skill-github-skill-publisher

# Para Claude
npx skills add github:armel-felipe/skill-github-skill-publisher
```

### Instalação manual

#### OpenCode/opencode
Copie `opencode/skills/github-skill-publisher/SKILL.md` para:
- `~/.config/opencode/skills/github-skill-publisher/` (global)
- `.opencode/skills/github-skill-publisher/` (projeto)

#### agents
Copie `agents/skills/github-skill-publisher/SKILL.md` para:
- `~/.agents/skills/github-skill-publisher/`

#### Claude
Copie `.claude/skills/github-skill-publisher/SKILL.md` para:
- `~/.claude/skills/github-skill-publisher/`

## Uso

A skill é acionada automaticamente quando você menciona:
- "publicar skill no github"
- "comitar skill para o github"
- "criar repositório de skill"
- "exportar skill para github"
- "publish skill to github"
- "commit skill to github"

Ela vai:
1. Pedir o nome da skill a ser publicada
2. Verificar se o repositório existe no GitHub
3. Se não existir, perguntar se deseja criar como público ou privado
4. Criar a estrutura multi-agente completa
5. Publicar no GitHub
6. Retornar o URL e comando de instalação

## Exemplo

```
quero publicar minha skill de relatório no github
```

A skill vai guiar você pelo processo completo de publicação.

## Licença

MIT
