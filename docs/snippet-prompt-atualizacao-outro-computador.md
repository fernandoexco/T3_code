# Prompt para o Agente no Outro Computador (Atualização e Alinhamento do T3 Code)

Cole este prompt diretamente no chat do agente de IA que está rodando no outro computador:

---

```markdown
Por favor, atualize o T3 Code neste computador e configure as preferências para o padrão correto.

Contexto da investigação técnica:
1. Este computador está na versão antiga 0.1.9, cujo ClientSettingsSchema descartava a chave "language" e não incluía o subsistema de i18n.
2. O computador de referência está na versão 0.1.12 (pacote oficial winget T3Tools.T3Code), que já inclui nativamente o campo `language: String` no ClientSettingsSchema e o arquivo oficial `src/i18n/translations/pt-BR.json` dentro do app.asar.
3. Observação importante sobre a UI: Os menus estruturais fixos da aplicação (Settings, Sidebar, General, Confirmations) ainda são em inglês por design do projeto upstream; o i18n na versão 0.1.12 cobre diálogos de sistema, inicialização, erros e mensagens do backend, além da aceitação formal da chave "language": "pt-BR" no schema de configurações.

Instruções para você executar agora:
1. Feche o T3 Code se estiver em execução, ou execute o upgrade via terminal:
   `winget upgrade --id T3Tools.T3Code --accept-source-agreements --accept-package-agreements`
2. Verifique se o arquivo `$env:USERPROFILE\.t3\userdata\client-settings.json` contém `"language": "pt-BR"`. Se não existir, crie ou adicione preservando todos os campos já existentes.
3. Confirme para mim a versão instalada após o upgrade executando:
   `winget list --id T3Tools.T3Code`
```

---

## Versão em Comando Direto (PowerShell)

Caso você queira rodar diretamente no terminal do outro computador:

```powershell
# 1. Atualizar T3 Code para a versão mais recente
winget upgrade --id T3Tools.T3Code --accept-source-agreements --accept-package-agreements

# 2. Garantir chave "language": "pt-BR" no client-settings.json
$path = "$env:USERPROFILE\.t3\userdata\client-settings.json"
$dir  = Split-Path $path
if (-not (Test-Path $dir)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }
$json = if (Test-Path $path) { Get-Content $path -Raw | ConvertFrom-Json } else { [PSCustomObject]@{} }
$json | Add-Member -MemberType NoteProperty -Name "language" -Value "pt-BR" -Force
$json | ConvertTo-Json -Depth 10 | Set-Content $path -Encoding UTF8

# 3. Conferir versão final
winget list --id T3Tools.T3Code
```
