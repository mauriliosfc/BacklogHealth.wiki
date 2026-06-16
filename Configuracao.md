# Configuração

Acesse as configurações pelo botão de engrenagem no cabeçalho do dashboard.

---

## Azure DevOps

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Organização** | Nome da org ou URL completa | `minha-empresa` · `https://empresa.visualstudio.com/` |
| **PAT** | Personal Access Token | `xxxxxxxxxxxxxxxxxxxx` |

### Como gerar o PAT

1. Acesse o Azure DevOps
2. Clique no seu avatar → **User Settings → Personal Access Tokens**
3. Clique em **New Token**
4. Defina um nome, data de expiração e as permissões abaixo
5. Copie o token gerado (ele não será exibido novamente)

**Permissões necessárias:**

| Permissão | Nível |
|-----------|-------|
| Work Items | Read |
| Project and Team | Read (recomendado) |

---

## Projetos

Após salvar as credenciais, selecione os projetos a monitorar. Para cada projeto é possível configurar:

- **Modo**: User Story (Story Points) ou Task (Horas)
- **Time**: filtrar por um time específico dentro do projeto (opcional)
- **Alias**: renomear o nome exibido no dashboard sem alterar a configuração

---

## Copilot IA (opcional)

Assistente integrado que analisa os projetos e responde perguntas em linguagem natural.

| Campo | Exemplo |
|-------|---------|
| Endpoint | `https://sua-org.openai.azure.com/` |
| API Key | `sk-...` ou chave Azure |
| Model / Deployment | `gpt-4o` |
| API Version (Azure OAI) | `2024-02-01` |

**Provedores suportados:** Azure AI Foundry · Azure OpenAI · OpenAI

---

## Service Now (opcional)

Necessário para o **Review Mensal** incluir dados de incidentes e PRBs.

| Campo | Exemplo |
|-------|---------|
| Instância | `empresa.service-now.com` |
| Usuário | `usuario.api` |
| Senha | `********` |

### Assignment Groups (modo SN-only)

Quando o app opera sem projetos Azure configurados, a aba **Service Now** em Configurações exibe um campo de seleção múltipla de grupos:

- Os grupos são carregados automaticamente da sua instância SN ao abrir a aba
- Digite para filtrar e selecione os grupos desejados — aparecem como chips
- Clique no `×` do chip para remover um grupo
- A lista é salva automaticamente a cada alteração

### Assignment Group por projeto

Quando há projetos Azure configurados, acesse **Configurações → Service Now → aba do projeto** para definir o Assignment Group que filtra os incidentes daquele time no Review Mensal.
