# Configuração

Acesse as configurações pelo botão de engrenagem no cabeçalho do dashboard.

---

## Azure DevOps

Desde a v1.5.1, a aba **Azure DevOps** reúne tudo numa tela só:

- **À esquerda, a lista de organizações.** Cada cartão mostra o nome, a quantidade de projetos e o status: **conectada**, **token expirou** ou **não verificada**. Clique num cartão para abrir a organização.
- **À direita, a organização selecionada**, com a conexão e os projetos dela.
- **No rodapé, um único botão "Salvar <organização>"**, que grava a conexão e os projetos juntos. Enquanto há mudanças, aparece "N alterações não salvas" e o botão **Descartar**, que volta tudo ao que estava salvo.

A conexão fica recolhida quando está tudo certo ("Conexão ok · N projetos disponíveis · token salvo"). Clique em **Editar conexão** para mudar a URL, o nome de exibição ou o token. Se o token falhar, ela abre sozinha.

| Campo | Descrição | Exemplo |
|-------|-----------|---------|
| **Organização** | Nome da org ou URL completa | `minha-empresa` · `https://empresa.visualstudio.com/` |
| **Nome de exibição** | Opcional. Aparece nos cards quando há mais de uma organização | `Cliente A` |
| **PAT** | Personal Access Token | `xxxxxxxxxxxxxxxxxxxx` |

Por segurança o PAT salvo não volta para a tela. Ao editar uma organização já conectada, deixe o campo em branco para manter o token atual, ou cole um novo para trocar.

### Várias organizações

Desde a v1.5.0 é possível monitorar projetos de mais de uma organização (por exemplo, dois clientes, ou um cliente com dois Azure DevOps).

Em **Configurações → Azure DevOps**:

- **Adicionar organização** (abaixo da lista) abre um passo a passo no painel da direita:
  1. **Conexão:** preencha a URL, o nome de exibição e o PAT e clique em **Testar acesso e carregar projetos**.
  2. **Projetos:** a lista é liberada quando o token passa; marque os que quer monitorar.
  3. **Salvar organização:** grava a organização já com os projetos escolhidos.
- **Clicar numa organização** abre a conexão e os projetos dela. Salvar altera só aquela organização; as outras não são tocadas.
- **Remover** (no topo do painel) pede confirmação e tira a organização e os projetos dela do dashboard.
- **Desconectar Azure DevOps** (no fim da lista de organizações) apaga todas as organizações e projetos deste computador.

No dashboard, cada card mostra um selo com o nome da organização. Se dois projetos tiverem o mesmo nome em organizações diferentes, o segundo aparece com o nome da organização na frente (ex.: `Cliente B / Alpha`).

Cada organização tem o seu PAT. Se o token de uma delas expirar, só os cards dela mostram o aviso, e o aviso no topo do dashboard indica qual organização precisa de um token novo.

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

Os projetos ficam no painel da organização, na seção **Projetos monitorados**:

- O contador mostra quantos estão selecionados ("5 de 249").
- **Só selecionados** (ligado por padrão) mostra apenas os monitorados. Desligue para ver todos.
- A **busca** procura em todos os projetos e times da organização, mesmo com o filtro ligado, para você achar e marcar um novo.

Para cada projeto marcado é possível configurar:

- **Tipo de item principal**: o tipo de work item usado nos indicadores de saúde (veja abaixo)
- **Time**: filtrar por um time específico dentro do projeto (opcional)
- **Alias**: renomear o nome exibido no dashboard sem alterar a configuração

### Tipo de item principal

A lista mostra os tipos do próprio projeto no Azure DevOps:

- **Sugeridos:** o tipo recomendado pelo processo do projeto (User Story no Agile, Product Backlog Item no Scrum, Requirement no CMMI, Issue no Basic) e Task.
- **Outros tipos:** demais tipos do projeto, inclusive os customizados. Bugs, casos de teste e tipos ocultos não aparecem.

Ao salvar um tipo diferente de User Story ou Task, o app descobre no Azure DevOps:

- **o campo de estimativa** do tipo (Story Points, Effort, Size ou horas). Se o tipo não tiver campo de estimativa, o indicador "Sem estimativa" mostra "—" e não afeta a saúde do projeto;
- **os estados** do tipo, agrupados em novo, em andamento e concluído. Assim, um processo com estados como "To Do / Doing / Done" é contado corretamente.

Bugs continuam sendo contados à parte, qualquer que seja o tipo escolhido.

Projetos configurados antes da v1.5.0 como User Story ou Task continuam funcionando como antes, com os mesmos números.

Trocar o tipo de um projeto volta ao padrão as configurações que dependem dos estados: indicadores, estados do burndown e estados de entrega do Review Mensal. As demais configurações do projeto são mantidas.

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

Necessário para o **Review Mensal** incluir dados de incidentes, PRBs e requests, e para o dashboard do Service Now.

Há duas formas de conectar:

| Modo | Quando usar | Campos |
|------|-------------|--------|
| **Login corporativo (SSO/MFA)** | A empresa entra no Service Now pela conta corporativa (Microsoft) | Instância e seu ID do Service Now. Veja [Service Now (SSO)](Service-Now-SSO) |
| **Usuário e senha (API)** | Há um usuário de integração criado pelo administrador | Instância (`empresa.service-now.com`), usuário (`usuario.api`), senha |

No login corporativo não há nada para instalar: o app abre uma janela do Microsoft Edge quando é preciso e mantém a sessão salva.

A aba **Service Now** mostra as instâncias numa lista à esquerda. Ao clicar numa delas, à direita aparecem:
- nome de exibição, instância e forma de login;
- os **Assignment Groups** da instância;
- os **projetos do Azure DevOps** que usam essa instância, com o grupo de cada um.

Os botões **Salvar <instância>** e **Descartar** ficam no rodapé.

### Vários Service Now

Desde a v1.6.0 é possível conectar mais de um Service Now, por exemplo quando cada cliente tem a sua instância.

- **Adicionar:** clique em **Adicionar Service Now**, preencha a instância e a forma de login e salve. A nova instância entra na lista sem substituir as outras.
- **Instância principal:** é a primeira da lista. Projetos sem Service Now escolhido usam a principal. Quem usava um Service Now só antes da v1.6.0 não precisa fazer nada: ele vira a principal.
- **Login:** cada instância tem o seu modo (usuário e senha, ou login corporativo) e, no login corporativo, a sua própria sessão. Sair de uma não desconecta as outras.
- **Remover:** clique em **Remover** no painel da instância. Os projetos que a usavam voltam para a principal, sem grupo. Se a principal for removida, a próxima da lista assume.

### Assignment Groups

Cada instância tem a sua lista de grupos. Os grupos de todas as instâncias aparecem como cards no dashboard do Service Now (o card mostra o nome da instância quando há mais de uma).

- Os grupos são carregados da instância ao abrir o painel dela. No login corporativo, é preciso estar conectado (passo 2 do painel) para a lista carregar
- Digite para filtrar e selecione os grupos desejados — aparecem como chips
- Clique no `×` do chip para remover um grupo
- A lista é salva automaticamente a cada alteração
- No modo SN-only (sem projetos Azure), os grupos são obrigatórios

### Projetos e grupo de cada projeto

No painel de cada instância, o quadro **Projetos do Azure DevOps** lista os projetos que usam aquele Service Now no Review Mensal:

- **Adicionar grupo:** escolhe o Assignment Group que filtra os incidentes, PRBs e requests do projeto.
- **Usar este Service Now em outro projeto:** traz um projeto que hoje usa outra instância (o grupo antigo é limpo, porque era da outra instância).
- **`×` ao lado do projeto:** devolve o projeto para a instância principal, sem grupo.

A escolha de grupo por projeto fica só nesta aba (a aba Azure DevOps não tem mais esse campo).
