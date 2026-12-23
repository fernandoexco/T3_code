# Conexão do OpenCode ao T3 Code por MCP (OAuth + pareamento) no Windows

Em 22/12/2026, o OpenCode se conectou ao T3 Code Beta v0.1.17 aberto no Windows. A CLI local (`t3`) respondeu com código de saída 0 e o servidor MCP em `http://127.0.0.1:3773/mcp` aceitou uma sessão autenticada por OAuth 2.1 com PKCE, autorizada por um código de pareamento de uso único com acesso `read-only` (`orchestration:read`). O handshake MCP retornou `T3 Code 0.1.17` e `tools/list` listou 67 ferramentas; `t3_environment_read` e `t3_project_list` responderam com sucesso.

## O que funciona e o que não funciona

- `t3 auth session list --json` funciona pela CLI sem configuração extra, como no registro de conexão local.
- Token emitido por `t3 auth session issue` **não** autentica no MCP: a chamada recebe HTTP 401 `invalid_mcp_credential`.
- O MCP usa um OAuth 2.1 próprio: registro dinâmico do cliente em `/oauth/mcp/register`, autorização com PKCE S256 (`/oauth/mcp/authorize` → tela `/connect-agent`), troca do código em `/oauth/mcp/token` (form-urlencoded) e Bearer token nas chamadas MCP.
- Para aprovar sem interface, a mesma decisão da tela `/connect-agent` pode ser enviada direto a `POST /oauth/mcp/decision` com o código de pareamento (`t3 auth pairing create`).
- Com a decisão `access: "read-only"`, o `access_token` obtido traz `scope: orchestration:read`.
- Após o teste, a sessão OAuth do OpenCode e os códigos de pareamento temporários foram revogados.

## Ambiente

- T3 Code Beta v0.1.17 aberto no Windows (servidor local em `127.0.0.1:3773`; a porta pode variar).
- CLI: `%USERPROFILE%\.t3\bin\t3.cmd` (`t3`), que executa o CLI embutido no app.
- Endereço MCP: `t3 mcp url` → `http://127.0.0.1:3773/mcp`. A frase anterior na saída do comando apenas avisa que só agentes da mesma máquina alcançam essa URL.
- OpenCode atuando como agente local, sem credenciais do T3 no prompt.

## Passo a passo reproduzível

### 1. Conferir o T3 Code e a CLI

```powershell
$cli = (Get-Command t3.cmd -ErrorAction Stop).Source
& $cli --version
$mcpUrl = (& $cli mcp url | Select-Object -Last 1).Trim()
$mcpUrl
```

Saída esperada: `t3 v0.1.17` e a URL do MCP.

### 2. Criar o código de pareamento de uso único

```powershell
$pair = & $cli auth pairing create --label "opencode-mcp" --ttl 10m --json | ConvertFrom-Json
$pairCode = $pair.credential   # segredo: não imprimir nem salvar em log
```

O código funciona como senha de uso único e expira com o TTL. A tela `/connect-agent` também aceita esse código; a aprovação pode ser feita ali ou pelo endpoint `/oauth/mcp/decision` (passo 4).

### 3. Registrar o cliente OAuth (PKCE S256)

```powershell
$base = ([uri]$mcpUrl).GetLeftPart("Authority")   # ex.: http://127.0.0.1:3773
$redirect = "http://127.0.0.1:8765/callback"     # loopback; no fluxo abaixo nada precisa escutar nessa porta
$reg = @{
  client_name = "OpenCode"
  redirect_uris = @($redirect)
  grant_types = @("authorization_code")
  response_types = @("code")
  token_endpoint_auth_method = "none"
} | ConvertTo-Json -Depth 4
$clientId = ((Invoke-WebRequest -Uri "$base/oauth/mcp/register" -Method Post -ContentType "application/json" -Body $reg -UseBasicParsing).Content | ConvertFrom-Json).client_id

$rnd = New-Object byte[] 32
(New-Object System.Security.Cryptography.RNGCryptoServiceProvider).GetBytes($rnd)
$verifier = [Convert]::ToBase64String($rnd) -replace '\+','-' -replace '/','_' -replace '=',''
$challenge = [Convert]::ToBase64String(
  [System.Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::ASCII.GetBytes($verifier))
) -replace '\+','-' -replace '/','_' -replace '=',''
$state = "oc-" + [guid]::NewGuid().ToString("N")
$resource = $mcpUrl
```

Em uso normal por um cliente MCP, o cliente descobre os endpoints pelos metadados (`/.well-known/oauth-protected-resource/mcp` e `/.well-known/oauth-authorization-server`), abre a URL de autorização (`/oauth/mcp/authorize?...`) e a pessoa aprova na tela `/connect-agent` do T3 Code. Foi isso que resolveu o `401 invalid_mcp_credential` do teste anterior, que só tinha usado um bearer token comum.

### 4. Aprovar a autorização (sem interface, via endpoint)

```powershell
Add-Type -AssemblyName System.Web
$body = @{
  authorization = @{
    response_type = "code"; client_id = $clientId; redirect_uri = $redirect
    code_challenge = $challenge; code_challenge_method = "S256"; state = $state; resource = $resource
  }
  decision = @{ _tag = "pairing-code"; access = "read-only"; code = $pairCode }
} | ConvertTo-Json -Depth 6
$dec = (Invoke-WebRequest -Uri "$base/oauth/mcp/decision" -Method Post -ContentType "application/json" -Body $body -UseBasicParsing).Content | ConvertFrom-Json
$redirectTo = $dec.redirectTo
$q = [System.Web.HttpUtility]::ParseQueryString(([uri]$redirectTo).Query)
if ($q.Get("state") -ne $state) { throw "state inválido" }
$authCode = $q.Get("code")
```

Níveis de acesso aceitos em `decision.access`: `read-only`, `approval-required`, `auto-accept-edits`, `auto` e `full-access`. O teste usou `read-only`.

### 5. Trocar o código pelo token MCP

O endpoint `/oauth/mcp/token` exige `application/x-www-form-urlencoded`; enviar JSON nele retorna HTTP 415.

```powershell
$form = @{
  grant_type = "authorization_code"; code = $authCode; redirect_uri = $redirect
  client_id = $clientId; code_verifier = $verifier; resource = $resource
}
$tok = (Invoke-WebRequest -Uri "$base/oauth/mcp/token" -Method Post -ContentType "application/x-www-form-urlencoded" -Body $form -UseBasicParsing).Content | ConvertFrom-Json
# $tok.access_token: Bearer | $tok.token_type: Bearer | $tok.scope: orchestration:read | $tok.expires_in: 2592000 (30 dias)
```

### 6. Handshake MCP

Requisição `POST $mcpUrl` com os cabeçalhos:

```text
Authorization: Bearer <access_token>
Content-Type: application/json
Accept: application/json, text/event-stream
```

Corpo:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"opencode","version":"1.0.0"}}}
```

Resposta (HTTP 200), com o `Mcp-Session-Id` no cabeçalho da resposta:

```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2025-06-18","capabilities":{"logging":{},"tools":{"listChanged":true},"completions":{}},"serverInfo":{"name":"T3 Code","version":"0.1.17"}}}
```

Depois envie `notifications/initialized` (HTTP 202) e `tools/list` (HTTP 200, 67 ferramentas). As chamadas seguintes precisam repetir `Authorization: Bearer ...` e o cabeçalho `Mcp-Session-Id` recebido no `initialize`; sem ele o servidor responde HTTP 400 (`MCP-Session-Id header is required`).

### 7. Verificação de leitura

Chamei `tools/call` para `t3_environment_read` (retornou dados da máquina, versão 0.1.17, plataforma Windows) e `t3_project_list` (retornou `{"projects":[],"nextCursor":null}`, nenhum projeto cadastrado). Exemplo de chamada de ferramenta:

```powershell
$h = @{
  Authorization = "Bearer $($tok.access_token)"
  Accept = "application/json, text/event-stream"
  "Mcp-Session-Id" = $sid   # cabeçalho devolvido pelo initialize
}
$call = @{ jsonrpc = "2.0"; id = 3; method = "tools/call"; params = @{ name = "t3_project_list"; arguments = @{} } } | ConvertTo-Json -Depth 6
(Invoke-WebRequest -Uri $mcpUrl -Method Post -Headers $h -ContentType "application/json" -Body $call -UseBasicParsing).Content
```

A lista de ferramentas traz 67 itens; com o escopo `orchestration:read`, apenas leitura está autorizada.

## Segurança e limpeza

- O código de pareamento e o `access_token` são segredos: não publicar, não colar em issues, logs ou prints. As variáveis `$pairCode` e `$tok` existem só na sessão local.
- A tela `/connect-agent` mostra o nome do cliente e o destino do acesso antes do botão **Approve**; só aprove um login iniciado por você ou pelo seu agente na mesma máquina.
- Revogar o acesso do OpenCode: em Settings → Sharing & access → Authorized clients, ou `t3 auth session revoke <id>`. A sessão OAuth aparece em `t3 auth session list --json` com `client.label: "OpenCode"` e `subject: "mcp-client"`.
- Revogar códigos de pareamento: `t3 auth pairing list --json` e `t3 auth pairing revoke <id>`.
- Não foi criada configuração MCP permanente no OpenCode; a conexão foi validada e revogada em seguida. Para uso contínuo, repetir o fluxo e configurar o servidor MCP remoto com o Bearer token obtido (ou usar a tela oficial no app).
