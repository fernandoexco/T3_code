# Registro: Configuração de Idioma pt-BR no T3 Code (2026-11-27)

Objetivo: Identificar como o T3 Code estava em Português do Brasil (pt-BR) na máquina atual e documentar o procedimento universal para replicação em qualquer outro computador.

## Linha do Tempo e Investigação

1. **Inspeção do Sistema Operacional e Processo:**
   - SO: Windows 11 com Culture `pt-BR` (LCID 1046) e LanguageTag `pt-BR`.
   - Processo: `T3 Code (Beta).exe` em execução via Electron (`C:\Users\fvdsantos\AppData\Local\Programs\t3code`).
2. **Inspeção dos Arquivos de Configuração do T3:**
   - Verificado `%USERPROFILE%\.t3\userdata\`.
   - Encontrado o arquivo principal de preferências do cliente: `client-settings.json`.
3. **Identificação da Chave de Configuração:**
   - A preferência persistida no JSON está explicitamente definida como:
     ```json
     "language": "pt-BR"
     ```
   - Isso garante que a UI permaneça em pt-BR independentemente do locale padrão do sistema ou em novas sessões.
4. **Criação da Skill e Procedimento de Replicação:**
   - Criada a skill `t3-config-idioma-ptbr` contendo o método via UI (Settings -> Idioma -> pt-BR) e os scripts de automação em PowerShell e Bash para aplicação headless/provisionamento.

## Decisões e Lições

- O T3 Code armazena configurações de interface no nível do usuário em `~/.t3/userdata/client-settings.json`.
- Modificações manuais ou por script no JSON surtem efeito imediato no próximo carregamento do app (`Ctrl + R` ou reinício).
- Compatibilidade Multi-Agente: A documentação e as skills utilizam padrão Open Agent Skills (YAML frontmatter + Markdown padrão UTF-8), legível por todos os motores suportados (Antigravity/Gemini, Claude Code, OpenAI Codex, OpenCode, Qwen, Grok, Copilot).
