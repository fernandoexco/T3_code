# Snippet / Prompt para Agentes: Configuração de Idioma pt-BR no T3 Code

Este snippet foi elaborado para ser colado diretamente no chat de qualquer agente de IA (Antigravity, Claude Code, OpenAI Codex, OpenCode, Qwen, Grok, Copilot, etc.) em outro computador para que ele configure o T3 Code automaticamente para Português do Brasil (`pt-BR`).

---

## 📋 Prompt para Enviar ao Agente

```markdown
Por favor, configure o idioma da interface do T3 Code neste computador para Português do Brasil (pt-BR).

Para fazer isso de forma automatizada e segura:
1. Identifique o caminho do arquivo de configurações do cliente do T3 Code:
   - No Windows: `$env:USERPROFILE\.t3\userdata\client-settings.json`
   - No Linux/macOS: `~/.t3/userdata/client-settings.json`
2. Crie a pasta `~/.t3/userdata` se ela ainda não existir.
3. Se o arquivo `client-settings.json` já existir, leia o JSON, preserve todos os campos existentes e defina/atualize `"language": "pt-BR"`. Se não existir, crie-o contendo `{"language": "pt-BR"}`.
4. Salve o arquivo em UTF-8.
5. Confirme para mim que o arquivo foi atualizado com sucesso mostrando a linha com `"language": "pt-BR"`.
```

---

## ⚡ Comandos Rápidos por Sistema Operacional

Se o agente puder executar comandos diretamente no terminal:

### Windows (PowerShell)
```powershell
$path = "$env:USERPROFILE\.t3\userdata\client-settings.json"
$dir  = Split-Path $path
if (-not (Test-Path $dir)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }
$json = if (Test-Path $path) { Get-Content $path -Raw | ConvertFrom-Json } else { [PSCustomObject]@{} }
$json | Add-Member -MemberType NoteProperty -Name "language" -Value "pt-BR" -Force
$json | ConvertTo-Json -Depth 10 | Set-Content $path -Encoding UTF8
Write-Host "T3 Code configurado para pt-BR em: $path" -ForegroundColor Green
```

### Linux / macOS (Bash + Python / jq)
```bash
SETTINGS_DIR="$HOME/.t3/userdata"
SETTINGS_FILE="$SETTINGS_DIR/client-settings.json"
mkdir -p "$SETTINGS_DIR"
python3 -c "import json, os; p='$SETTINGS_FILE'; d=json.load(open(p)) if os.path.exists(p) else {}; d['language']='pt-BR'; json.dump(d, open(p,'w'), indent=2)"
echo "T3 Code configurado para pt-BR em: $SETTINGS_FILE"
```
