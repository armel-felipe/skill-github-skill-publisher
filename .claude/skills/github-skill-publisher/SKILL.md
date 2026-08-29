---
name: github-skill-publisher
description: |
  Publica skills no GitHub como repositórios, com suporte multi-agente e instalação via secure-skill-installer.

  Acionada quando o usuário menciona:
  - "publicar skill no github"
  - "comitar skill para o github"
  - "criar repositório de skill"
  - "exportar skill para github"
  - "publish skill to github"
  - "commit skill to github"
---

# GitHub Skill Publisher

Publica uma skill em um repositório GitHub dedicado, preparado para instalação multi-agente (OpenCode, Claude, agents, etc.) e compatível com secure-skill-installer.

## Fluxo

### 1. Coletar informações da skill

Antes de publicar, obtenha:
- **Nome da skill**: identificador kebab-case (ex: `minha-skill`)
- **Conteúdo da skill**: o arquivo SKILL.md completo
- **Descrição**: descrição clara do que a skill faz

Se a skill já existir no workspace ou Cloud, leia seu SKILL.md primeiro.

### 2. Verificar repositório GitHub

O repositório deve seguir o padrão de nomenclatura: **sempre começar com "skill-"** seguido do nome da skill.

Exemplos:
- `skill-meu-relatorio`
- `skill-analise-dados`
- `skill-tradutor`

Use `search_capabilities` para encontrar capacidades GitHub disponíveis (ex: `github repo check`, `github repository`, `github create`).

**Se o repositório não existir:**
- Pergunte ao usuário se deseja criar como **público** ou **privado**
- Não prossiga sem essa confirmação explícita

### 3. Estrutura do repositório

O repositório deve ter esta estrutura para suporte multi-agente:

```
skill-nome-da-skill/
├── SKILL.md                    # Arquivo principal da skill
├── README.md                   # Instruções de instalação
├── agents/
│   └── skills/
│       └── nome-da-skill/      # Para agents/skills
│           └── SKILL.md
├── .claude/
│   └── skills/
│       └── nome-da-skill/      # Para claude/skills
│           └── SKILL.md
└── opencode/
    └── skills/
        └── nome-da-skill/      # Para opencode/skills
            └── SKILL.md
```

**Importante**: A skill deve ser instalável em múltiplos agentes. O secure-skill-installer deve conseguir instalar de qualquer uma dessas localizações.

### 4. Criar README.md com instruções de instalação

O README.md deve incluir:

```markdown
# <Nome da Skill>

<Descrição da skill>

## Instalação

### Via secure-skill-installer (recomendado)

A skill pode ser instalada em qualquer agente compatível:

\`\`\`bash
# Para OpenCode/opencode
npx skills add github:<usuario>/skill-nome-da-skill

# Para agents
npx skills add github:<usuario>/skill-nome-da-skill

# Para Claude
npx skills add github:<usuario>/skill-nome-da-skill
\`\`\`

### Instalação manual

#### OpenCode/opencode
Copie `opencode/skills/nome-da-skill/SKILL.md` para:
- `~/.config/opencode/skills/nome-da-skill/` (global)
- `.opencode/skills/nome-da-skill/` (projeto)

#### agents
Copie `agents/skills/nome-da-skill/SKILL.md` para:
- `~/.agents/skills/nome-da-skill/`

#### Claude
Copie `.claude/skills/nome-da-skill/SKILL.md` para:
- `~/.claude/skills/nome-da-skill/`

## Uso

<Instruções de como usar a skill>

## Licença

<Se aplicável>
```

### 5. Publicar no GitHub

Use a capacidade GitHub encontrada para:

1. **Criar repositório** (se não existir):
   - Nome: `skill-<nome-da-skill>` (sempre com prefixo "skill-")
   - Visibilidade: público ou privado (confirmado com usuário)
   - Descrição: descrição da skill
   - README: incluir o README.md gerado

2. **Fazer commit dos arquivos**:
   - `SKILL.md` na raiz
   - `README.md` na raiz
   - `agents/skills/<nome>/SKILL.md`
   - `.claude/skills/<nome>/SKILL.md`
   - `opencode/skills/<nome>/SKILL.md`

Use `search_capabilities` com variações:
- "github create repository"
- "github repo create"
- "github commit file"
- "github push files"

### 6. Confirmar publicação

Após publicar:

1. **Reporte o URL do repositório**
2. **Forneça o comando de instalação** específico:
   ```
   npx skills add github:<usuario>/skill-nome-da-skill
   ```
3. **Ofereça para testar a instalação** usando secure-skill-installer se disponível

### 7. Erros e tratamentos

- **Repositório já existe**: pergunte se deve atualizar ou usar existente
- **Falha de autenticação GitHub**: instrua o usuário a conectar GitHub em Settings > Connect
- **Nome inválido**: rejeite nomes que não começam com "skill-"
- **Conteúdo vazio**: não publique sem SKILL.md válido

## Regras

- **SEMPRE** prefixe repositórios de skill com "skill-"
- **SEMPRE** confirme visibilidade (público/privado) antes de criar
- **SEMPRE** inclua estrutura multi-agente
- **SEMPRE** inclua README com instruções de instalação via secure-skill-installer
- **NUNCA** publique sem confirmação explícita do usuário
- **NUNCA** crie repositórios sem o prefixo "skill-"

## Exemplo de fluxo completo

1. Usuário: "quero publicar minha skill de relatório no github"
2. Skill: "Qual o nome da skill? (vou usar skill-<nome> para o repositório)"
3. Usuário: "relatorio-ollama"
4. Skill: "O repositório skill-relatorio-ollama não existe. Deseja criar como público ou privado?"
5. Usuário: "público"
6. Skill: cria repositório, estrutura multi-agente, README, faz commit
7. Skill: "✅ Publicado em https://github.com/<user>/skill-relatorio-ollama"
   "Instale com: `npx skills add github:<user>/skill-relatorio-ollama`"
