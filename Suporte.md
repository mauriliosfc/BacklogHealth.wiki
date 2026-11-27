# Suporte

Guia para quem atende usuários do Backlog Health. Para detalhes de código e manutenção, veja
`docs/sn-sso.md` no repositório.

---

## Onde ficam os arquivos do usuário

Tudo fica em `%APPDATA%\backlog-health\` (cole no Explorer).

| Caminho | O que é |
|---|---|
| `config.json` | Configurações e credenciais (PAT, IA, Service Now) |
| `cache\` | Cache do Review Mensal (6 h) |
| `sn-mcp\session-edge\` | Sessão e perfil do Edge do login corporativo do Service Now |
| `sn-mcp\logs\backlog-health.log` | Passo a passo do login do Service Now |
| `sn-mcp\venv`, `runtime`, `uv`, `python` … | Sobras da v1.3.x (componentes Python). Podem ser apagadas. |

> O `config.json` tem credenciais. Nunca peça ao usuário para enviá-lo.

---

## Service Now (login corporativo): checklist de diagnóstico

1. **Versão do app**: v1.4.0 ou superior não tem "Instalar componentes". Se o usuário vê esse botão, está numa versão antiga: peça para atualizar.
2. **Microsoft Edge instalado?** Sem ele o painel mostra "O Microsoft Edge não foi encontrado".
3. **Instância e ID corretos?** O ID é o mesmo que a página de SSO da empresa pede. Na dúvida, peça para o usuário entrar no Service Now pelo navegador e conferir.
4. **Rede e VPN:** "Não foi possível acessar a página de login" indica rede, VPN ou proxy.
5. **Política da empresa:** o app usa o Edge do Windows. Se o login é bloqueado lá (Conditional Access), também é bloqueado no app.
6. **Log:** peça o arquivo `%APPDATA%\backlog-health\sn-mcp\logs\backlog-health.log`. Ele tem só o passo a passo (URLs sem parâmetros, nomes de cookies) e não tem senhas nem tokens.

### Como ler o log

| Linha | Significa |
|---|---|
| `saved session ok` | Conectou com a sessão salva, sem navegador |
| `login start (headless)` / `login start (window)` | Tentou sem janela / abriu a janela |
| `sso id submitted` | Preencheu o ID na página de SSO da empresa |
| `microsoft account picked` | Escolheu a conta na tela da Microsoft |
| `page asks for input (input[type="password"])` | A Microsoft pediu senha: vai abrir a janela (normal) |
| `network error page, retry` | Rede instável até a Microsoft; o app tentou de novo |
| `edge exited at start (profile busy)` | Havia um Edge antigo preso no perfil; o app fechou e tentou de novo |
| `session ready` | Login concluído e aceito |
| `session failed (SN_LOGIN_CANCELLED)` | O usuário fechou a janela antes de terminar |
| `session failed (SN_LOGIN_COOLDOWN)` | Logins seguidos; esperar e tentar de novo |
| `session failed (SN_LOGIN_TIMEOUT)` | Janela aberta por 5 min sem concluir |
| `session failed (SN_LOGIN_BORN_DEAD)` | Login concluído, mas o Service Now recusou a sessão: zerar a sessão (abaixo) e entrar de novo |
| `session failed (SN_LOGIN_PROFILE_BUSY)` | Perfil preso mesmo depois de 3 tentativas: reiniciar o Windows ou zerar a sessão |
| `keep-alive: session expired` | A sessão caiu; o próximo uso faz o login de novo |

### Como zerar a sessão

1. No app: **Configurações → Service Now → Sair / trocar conta**, e depois **Entrar** de novo.
2. Se não resolver: feche o app, apague a pasta `%APPDATA%\backlog-health\sn-mcp` e abra o app de novo.

### Erros conhecidos

| Sintoma | Solução |
|---|---|
| Gráficos do Service Now zerados ou vazios | Atualizar a página. Se persistir, zerar a sessão e enviar o log. |
| Janela do Edge abre e fecha sozinha | Perfil preso por um Edge antigo; o app trata sozinho na v1.4.0+. Se persistir, reiniciar o Windows. |
| Login pede MFA toda vez | Normal se a empresa não lembra o dispositivo. Marcar "Manter conectado" na tela da Microsoft ajuda. |
| "Aguarde alguns segundos" | Proteção contra logins seguidos. Esperar 1 minuto. |

---

## Azure DevOps

| Sintoma | Solução |
|---|---|
| "Unauthorized" | PAT expirado ou sem `Work Items (Read)`: gerar outro |
| Aviso "token expirou ou é inválido" no dashboard | PAT da organização indicada vencido ou revogado: gerar outro e atualizar em Configurações → Azure DevOps → organização → Editar conexão |
| Cartão da organização "não verificada" | O dashboard ainda não carregou essa organização desde que o app abriu. Abrir a organização testa a conexão |
| "HTTP 404: organização ou projeto não encontrado" | Organização com nome/URL errado, ou projeto renomeado/excluído |
| Nenhum projeto | PAT sem `Project and Team (Read)` ou organização errada |
| Sem dados de sprint | Projeto sem iterações ou time sem sprint ativo |
| Números zerados num projeto que não usa User Story | Tipo de item principal errado: ajustar em Configurações → Azure DevOps → organização → projeto |
| "Sem estimativa" mostra "—" | O tipo escolhido não tem campo de estimativa: comportamento esperado |
| Projeto aparece como `Organização / Nome` | Nome repetido em duas organizações: comportamento esperado |

Com várias organizações, o `config.json` guarda uma lista `organizations` (cada uma com o seu PAT) e cada projeto aponta para a sua com `orgId`. Configs anteriores à v1.5.0 são migradas automaticamente na abertura.

Com vários Service Now (v1.6.0), o `config.json` guarda uma lista `snInstances`; a primeira é a principal e continua copiada em `servicenow`. Cada projeto aponta para a sua instância com `servicenow.instanceId` (sem o campo, usa a principal). Configs anteriores são migradas automaticamente na abertura.

---

## Para quem mantém o app

- **Manutenção do login SSO:** `docs/sn-sso.md` (arquitetura, estados, log, `scripts/sn-sso-debug.js`).
- **Atualizações do projeto original** (`mfa-servicenow-mcp`): `docs/sn-sso-upstream.md`, com `npm run check:sn-upstream`.
- **Decisões de arquitetura:** `docs/decisions.md` (#177–#184 para o SSO; #204–#212 para vários Service Now, P4 e arraste na visão SN).
