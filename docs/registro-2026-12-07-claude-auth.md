# Registro 2026-12-07: Claude indisponível no T3 Code (P302938)

**Problema:** no T3 Code rodando no computador **P302938**, o Claude aparecia indisponível: `Claude Code is not authenticated. Run claude auth login and try again.`

**Diagnóstico:** o PC principal (FERNANDO_PC) já tinha o Claude Code 2.1.x logado (`claude auth status` com `loggedIn: true`). O T3 Code do P302938 usa o CLI **daquele** computador, que não estava autenticado.

**Solução:** `claude auth login` no P302938, autorizando no navegador e colando o código completo (com `#`) no prompt do terminal; depois `claude auth status` e reinício do T3 Code.

**Erro no caminho:** o comando `claude auth login` foi colado por engano no prompt `Paste code here if prompted >`. O CLI respondeu que não era o código completo; basta colar o código do navegador no mesmo prompt.

Procedimento completo: [`skills/t3-claude-autenticacao/SKILL.md`](../skills/t3-claude-autenticacao/SKILL.md).
