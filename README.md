# T3_code

Skills, automações e registros para o [T3 Code](https://github.com/pingdotgg/t3code).

## Conteúdo do Repositório

### Skills Disponíveis
- [`skills/t3-config-idioma-ptbr/SKILL.md`](skills/t3-config-idioma-ptbr/SKILL.md): Como colocar o T3 Code em Português do Brasil (`pt-BR`) via interface ou script automatizado (PowerShell / Bash).
- [`skills/t3-code-acesso-remoto/SKILL.md`](skills/t3-code-acesso-remoto/SKILL.md): Passo a passo reproduzível para pareamento e uso remoto pelo celular (T3 Connect / Tailscale).

- [`skills/t3-claude-autenticacao/SKILL.md`](skills/t3-claude-autenticacao/SKILL.md): Corrige o aviso "Claude Code is not authenticated" no T3 Code autenticando o Claude Code CLI (`claude auth login`).

### Registros Técnicos
- [Conexão do OpenCode ao T3 Code por MCP (OAuth + pareamento)](docs/registro-2026-12-22-conexao-opencode-mcp.md) - handshake MCP com OAuth 2.1, PKCE e código de pareamento.
- [Conexão local do Codex ao T3 Code pelo PowerShell](docs/registro-2026-12-22-conexao-local.md) — teste de leitura e autenticação MCP.
- [`docs/snippet-prompt-agentes-ptbr.md`](docs/snippet-prompt-agentes-ptbr.md): Snippet com prompt pronto para colar em qualquer agente de IA (Antigravity, Claude, Codex, OpenCode, Qwen, Grok, Copilot) em outra máquina.
- [`docs/registro-2026-11-27-idioma-ptbr.md`](docs/registro-2026-11-27-idioma-ptbr.md): Registro da investigação da chave de idioma no `client-settings.json` e replicação em novos computadores.
- [`docs/registro-2026-11-12.md`](docs/registro-2026-11-12.md): Registro da configuração de acesso remoto pelo celular.

- [`docs/registro-2026-12-07-claude-auth.md`](docs/registro-2026-12-07-claude-auth.md): Registro da correção do Claude indisponível no T3 Code do P302938.

### Compatibilidade com Motores de IA
Este repositório segue o padrão universal cross-agent:
- `AGENTS.md`: Instruções universais para **Antigravity**, **Claude Code**, **OpenAI Codex/GPT**, **OpenCode**, **Qwen Code**, **Grok** e **GitHub Copilot**.
- `CLAUDE.md`, `GEMINI.md` e `.github/copilot-instructions.md` integrados.
