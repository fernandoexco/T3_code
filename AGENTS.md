# AGENTS.md

Instruções para qualquer agente de IA (Antigravity/Gemini, Claude Code, Codex/GPT, OpenCode, Qwen Code, Grok, GitHub Copilot etc.).

## O que há neste repositório

Procedimentos, skills e registros para configuração, automação e uso do **T3 Code** (desktop e remoto).

| Caminho / Arquivo | Conteúdo |
|---|---|
| `skills/t3-config-idioma-ptbr/SKILL.md` | Skill para configurar o T3 Code em Português-BR (GUI e automação via PowerShell/Bash) |
| `skills/t3-code-acesso-remoto/SKILL.md` | Passo a passo para acesso remoto do celular ao T3 Code (T3 Connect/Tailscale) |
| `skills/t3-claude-autenticacao/SKILL.md` | Skill para corrigir "Claude Code is not authenticated" no T3 Code (`claude auth login`) |
| `docs/registro-2026-12-07-claude-auth.md` | Registro da correção do Claude indisponível no P302938 |
| `docs/snippet-prompt-agentes-ptbr.md` | Snippet / Prompt pronto para colar em outros agentes de IA |
| `docs/registro-2026-11-27-idioma-ptbr.md` | Registro técnico da descoberta e configuração do idioma pt-BR |
| `docs/registro-2026-11-12.md` | Registro da configuração de acesso remoto via celular |
| `docs/registro-2026-12-22-conexao-opencode-mcp.md` | Registro da conexão do OpenCode ao MCP do T3 Code (OAuth 2.1, PKCE e código de pareamento) |

## Como usar as Skills

- **Para configurar idioma pt-BR em outros computadores:** Leia `skills/t3-config-idioma-ptbr/SKILL.md`.
- **Para configurar acesso remoto:** Leia `skills/t3-code-acesso-remoto/SKILL.md`.
- O formato utilizado é Open Agent Skills (Markdown UTF-8 com frontmatter YAML padrão), consumível por qualquer LLM ou harness de agentes sem necessidade de ferramentas proprietárias.

## Copiar as skills para seu ambiente

- **Claude Code:** Copie para `~/.claude/skills/<nome-da-skill>/`
- **Antigravity / Gemini CLI:** Copie para `~/.gemini/config/skills/<nome-da-skill>/` ou acesse direto pelo workspace.
- **Demais motores (OpenCode, Codex, Qwen, Grok, Copilot):** Basta apontar o caminho do `SKILL.md` ou incluir no contexto do prompt.
