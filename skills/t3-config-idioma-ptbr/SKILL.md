---
name: t3-config-idioma-ptbr
description: >-
  Configura o T3 Code em Português do Brasil (pt-BR) de forma automatizada ou manual
  (GUI / client-settings.json) em qualquer computador (Windows, macOS, Linux).
---

# Skill: Configuração de Idioma pt-BR no T3 Code

Esta skill descreve como auditar e definir o idioma da interface do **T3 Code** para **Português do Brasil (`pt-BR`)**, seja via interface gráfica (GUI) ou automatizado por script/JSON em outros computadores.

---

## 1. Como o T3 Code armazena o idioma

O T3 Code persiste a preferência de idioma da interface no arquivo de configurações do cliente:

- **Windows:** `%USERPROFILE%\.t3\userdata\client-settings.json`
- **Linux / macOS:** `~/.t3/userdata/client-settings.json`

A chave responsável é:
```json
"language": "pt-BR"
```

> [!NOTE]
> Quando `language` está configurado como `"pt-BR"`, a interface do T3 Code adota o português do Brasil. O sistema operacional também pode fornecer o locale padrão, mas a chave explícita no JSON garante a aplicação independente do idioma padrão do SO.

---

## 2. Método 1: Via Interface Gráfica (GUI)

Recomendado para usuários navegando diretamente no aplicativo:

1. Abra o **T3 Code**.
2. Abra as Configurações:
   - Atalho `Ctrl + ,` (Windows/Linux) ou `Cmd + ,` (macOS).
   - Ou clique no ícone de engrenagem / menu de configurações.
3. Localize a seção de **Idioma / Language** (ou **Appearance & Language**).
4. Selecione **Português (Brasil)** (`pt-BR`).
5. Se solicitado ou se a interface não recarregar de imediato, reinicie o T3 Code.

---

## 3. Método 2: Automação por Arquivo JSON (Sem Abrir o App)

Ideal para provisionamento de novas máquinas, scripts de onboarding e agentes de IA.

### 3.1. PowerShell (Windows)

```powershell
$settingsPath = "$env:USERPROFILE\.t3\userdata\client-settings.json"
$userDataDir  = Split-Path $settingsPath

if (-not (Test-Path $userDataDir)) {
    New-Item -ItemType Directory -Path $userDataDir -Force | Out-Null
}

if (Test-Path $settingsPath) {
    $json = Get-Content $settingsPath -Raw | ConvertFrom-Json
    $json | Add-Member -MemberType NoteProperty -Name "language" -Value "pt-BR" -Force
    $json | ConvertTo-Json -Depth 10 | Set-Content $settingsPath -Encoding UTF8
} else {
    @{ language = "pt-BR" } | ConvertTo-Json | Set-Content $settingsPath -Encoding UTF8
}

Write-Host "T3 Code configurado com sucesso para pt-BR!" -ForegroundColor Green
```

### 3.2. Bash (macOS / Linux)

```bash
SETTINGS_DIR="$HOME/.t3/userdata"
SETTINGS_FILE="$SETTINGS_DIR/client-settings.json"

mkdir -p "$SETTINGS_DIR"

if [ -f "$SETTINGS_FILE" ]; then
  # Se jq estiver instalado
  if command -v jq &> /dev/null; then
    jq '.language = "pt-BR"' "$SETTINGS_FILE" > "$SETTINGS_FILE.tmp" && mv "$SETTINGS_FILE.tmp" "$SETTINGS_FILE"
  else
    # Fallback Python
    python3 -c "import json, os; p='$SETTINGS_FILE'; d=json.load(open(p)) if os.path.exists(p) else {}; d['language']='pt-BR'; json.dump(d, open(p,'w'), indent=2)"
  fi
else
  echo '{"language": "pt-BR"}' > "$SETTINGS_FILE"
fi

echo "T3 Code configurado para pt-BR!"
```

---

## 4. Snippet / Prompt para Instruir Outro Agente de IA

Se você estiver em outro computador e quiser pedir para qualquer agente de IA (Antigravity, Claude Code, OpenAI Codex, OpenCode, Qwen, Grok, Copilot) fazer essa configuração sozinho, envie este prompt:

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

## 5. Verificação de Funcionamento

Após executar a configuração ou editar o arquivo:

1. Certifique-se de fechar completamente as instâncias em execução do T3 Code antes ou recarregue a janela (`Ctrl + R` / `Cmd + R`).
2. Abra o aplicativo.
3. Verifique se menus, configurações, placeholders do compositor e rótulos de navegação estão exibidos em Português (Brasil).
