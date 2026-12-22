---
name: t3-claude-autenticacao
description: >-
  Corrige o aviso "Claude: indisponível. Claude Code is not authenticated. Run `claude auth login`"
  no seletor de modelos do T3 Code, autenticando o Claude Code CLI no computador onde o T3 Code roda.
---

# Skill: Autenticar o Claude Code CLI para usar o Claude no T3 Code

## Sintoma

No seletor de modelos do T3 Code, o ícone do Claude aparece apagado e o tooltip diz:

> Claude: indisponível. Claude Code is not authenticated. Run `claude auth login` and try again.

## Causa

O T3 Code não tem login próprio para o Claude: ele usa o **Claude Code CLI** instalado no computador onde a sessão roda (o nome desse computador aparece no painel direito do projeto, ex.: `P302938`). Se o CLI não estiver logado **nesse** computador, com o **mesmo usuário do Windows** que roda o T3 Code, o Claude fica indisponível. Estar logado em outro PC não resolve.

## Passo a passo (feito no computador afetado)

1. Abra o PowerShell com o mesmo usuário que roda o T3 Code.
2. Confirme que o CLI existe:
   ```powershell
   claude --version
   ```
   Se `claude` não for reconhecido, instale e abra um novo PowerShell:
   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```
3. Faça o login:
   ```powershell
   claude auth login
   ```
4. O navegador abre em `claude.ai/oauth/authorize`. Entre na conta Claude e clique em **Autorizar**. Se o navegador não abrir, use o link impresso no terminal.
5. A página mostra um código com um `#` no meio. Copie o código **inteiro** e cole **só** no prompt `Paste code here if prompted >` do terminal (clique direito ou Ctrl+V), depois Enter.
6. Confira:
   ```powershell
   claude auth status
   ```
   Deve mostrar `"loggedIn": true`.
7. **Feche o T3 Code por completo e abra de novo.** O ícone do Claude volta a ficar ativo no seletor de modelos.

## Armadilhas encontradas

- **Colar o comando no lugar do código.** No prompt `Paste code here if prompted >` o terminal espera o código do navegador. Colar `claude auth login` ali gera: `That doesn't look like the full code. Copy all of it, including the # in the middle.` Basta colar o código certo no mesmo prompt, ou rodar o login de novo.
- **Código incompleto.** Sem a parte depois do `#` o login é recusado. Use o botão de copiar da página.
- **Código expira.** Se demorar, rode `claude auth login` de novo e use o código novo.
- **Logado, mas o T3 continua indisponível.** Veja se o T3 usa outra instalação do CLI ou outro usuário: `Get-Command claude -All | Select-Object Source`. Reinicie o T3 Code.
- **Nunca** compartilhe o código de autorização em chat, issue ou commit; ele é credencial.

## Verificação rápida

```powershell
claude auth status
```

Campos úteis: `loggedIn`, `authMethod` (`claude.ai`), `email`, `subscriptionType` e `loginExpiresAt`. Perto da data de expiração, repita o `claude auth login`.
