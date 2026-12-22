# Conexão local do Codex ao T3 Code no Windows

Em 22/12/2026, o Codex executou a CLI do T3 Code Beta v0.1.17 no computador em que o aplicativo já estava aberto. A consulta de sessões retornou dados válidos e código de saída 0. Cada comando consulta o ambiente local sob demanda.

## Repetir o teste no PowerShell

Abra o T3 Code com o mesmo usuário do Windows. Execute no host com acesso ao aplicativo local.

```powershell
$cli = (Get-Command t3.cmd -ErrorAction Stop).Source
& $cli --version
$resposta = & $cli auth session list --json
if ($LASTEXITCODE -ne 0) { throw "Falha ao consultar o T3 Code" }
$sessoes = @($resposta | ConvertFrom-Json -ErrorAction Stop)
"Consulta concluída. Sessões retornadas: $($sessoes.Count)"
```

Se o PowerShell não localizar o comando, confira se existe `$HOME\.t3\bin\t3.cmd` e atribua esse caminho a `$cli`. Evite publicar a resposta bruta, que contém identificadores e dados dos clientes.

## Consultar conversas de um projeto

Dentro de uma pasta já cadastrada no T3, use `t3 thread list --json`. Para outra pasta, use `t3 thread list --project "C:\caminho\do\projeto" --json`. A pasta do teste não estava cadastrada e o servidor informou que não encontrou um projeto correspondente. Nenhuma conversa foi criada ou alterada. Nesta versão, `t3 project` apenas mostra a ajuda.

## Limite do teste MCP

O comando `t3 mcp url` localizou o servidor em `http://127.0.0.1:3773/mcp`. Consulte a URL na própria máquina, pois a porta pode variar. A chamada MCP `initialize` sem credencial recebeu HTTP 401 (`invalid_mcp_credential`). Para usar MCP é preciso autorizar o cliente com uma credencial válida do T3. Não foi configurada uma conexão MCP permanente no Codex.
