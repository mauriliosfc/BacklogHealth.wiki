# FAQ — Perguntas Frequentes

---

## Instalação e execução

**O app não abre após instalar.**
Verifique se o Windows está na versão 10 ou superior. Se o problema persistir, tente a versão portátil.

**Aparece aviso de "aplicativo não reconhecido" do Windows Defender.**
O app não possui assinatura de código. Clique em **"Mais informações" → "Executar assim mesmo"** para prosseguir.

**Onde as configurações são salvas?**
Em `%APPDATA%\backlog-health\config.json`. O arquivo não contém dados de projetos, apenas configurações e credenciais de acesso. Não compartilhe esse arquivo.

---

## Azure DevOps

**Erro "Unauthorized" ao testar a conexão.**
O PAT pode estar expirado ou sem as permissões necessárias. Gere um novo token com `Work Items (Read)`.

**Nenhum projeto aparece na lista.**
Confirme que o PAT tem permissão `Project and Team (Read)`. Se usar URL do VisualStudio, certifique-se de incluir a URL completa (ex: `https://empresa.visualstudio.com/`).

**O dashboard não mostra dados de sprint.**
O projeto pode não ter iterações configuradas no Azure DevOps, ou o time selecionado não possui sprints ativos.

**Aparece "Seu token do Azure DevOps expirou ou é inválido".**
O PAT daquela organização venceu ou foi revogado. Clique em **Atualizar token**, gere um novo PAT no Azure DevOps e cole no campo PAT da organização. Com várias organizações, o aviso indica qual delas precisa de token novo.

**Aparece "HTTP 404: organização ou projeto não encontrado".**
O nome ou a URL da organização está errado, ou o projeto foi renomeado ou excluído no Azure DevOps. Confira em Configurações.

**Meu projeto não usa User Story (usa Issue, Product Backlog Item ou um tipo próprio).**
Em **Configurações → Azure DevOps**, clique na organização e, no projeto marcado, escolha o tipo em **Tipo de item principal**. Veja [Configuração › Tipo de item principal](Configuracao#tipo-de-item-principal).

**Como acompanho projetos de duas organizações?**
Em **Configurações → Azure DevOps**, clique em **Adicionar organização** e siga os 3 passos. Veja [Configuração › Várias organizações](Configuracao#várias-organizações).

**Onde foi parar a aba "Projetos"?**
Desde a v1.5.1 os projetos ficam dentro da aba **Azure DevOps**, no painel de cada organização, junto com a conexão.

**Não acho um projeto que quero adicionar.**
Com **Só selecionados** ligado, a lista mostra só os monitorados. Use a busca, que procura em todos, ou desligue o filtro.

**Ao editar uma organização, o campo PAT aparece vazio.**
É proposital: o token salvo não volta para a tela. Deixe em branco para manter o atual.

---

## Dashboard

**Os indicadores de saúde estão sempre como "Crítico".**
Os indicadores são calculados apenas sobre os **itens principais abertos** (o tipo escolhido no projeto, por padrão User Story). Verifique se esses itens têm estimativa e responsável. Se o tipo escolhido não for o que o time usa, ajuste em Configurações.

**O indicador "Sem estimativa" mostra "—".**
O tipo de item escolhido não tem campo de estimativa no Azure DevOps. Nesse caso o indicador não se aplica e não afeta a saúde do projeto.

**O Delivery Plan não mostra todos os projetos.**
Apenas projetos com sprints configurados e datas definidas aparecem na timeline.

**O Copilot não responde.**
Verifique as credenciais de IA nas configurações. Teste a conexão pelo botão "Testar" antes de usar o chat.

---

## Service Now (login corporativo)

**A janela de login não abre.**
Confira se o Microsoft Edge está instalado (o painel avisa se não estiver). Às vezes o login sai sem janela, quando a conta já está conectada ao Windows; nesse caso o painel mostra "Conectado".

**Aparece "Aguarde alguns segundos antes de tentar de novo".**
É uma proteção contra logins seguidos, que o Service Now pode bloquear. Espere cerca de 1 minuto e clique em **Entrar** de novo.

**Fechei a janela sem querer.**
Clique em **Tentar de novo** no painel ou no aviso do dashboard.

**O login pede MFA toda vez.**
Depende da política da empresa. Marcar "Manter conectado" na tela da Microsoft costuma reduzir os pedidos.

**Tenho clientes com Service Now diferentes. Dá para usar os dois?**
Sim, desde a v1.6.0. Em **Configurações → Service Now**, clique em **Adicionar Service Now**. Depois, no painel de cada instância, escolha os projetos que usam aquele Service Now e o grupo de cada um. Veja [Configuração](Configuracao#vários-service-now).

**Onde escolho o grupo do Service Now de um projeto?**
Desde a v1.6.0, em **Configurações → Service Now**, no painel da instância que o projeto usa, no quadro **Projetos do Azure DevOps**.

**A lista de grupos diz "Entre neste Service Now para carregar os grupos".**
A instância usa login corporativo e a sessão não está conectada. Clique em **Entrar** no passo 2 do painel; a lista carrega sozinha quando a sessão conectar.

**Os gráficos do Service Now aparecem zerados ou vazios.**
Atualize a página. Se continuar, em **Configurações → Service Now** clique em **Sair / trocar conta** e entre de novo. Persistindo, veja [Suporte](Suporte).

**Ainda aparece "Instalar componentes".**
Você está numa versão anterior à v1.4.0. Atualize o app: na versão nova não há nada para instalar.

---

## Atualização

**O banner de atualização não aparece.**
O app verifica atualizações somente ao abrir. Feche e abra novamente. Verifique também se há acesso à internet.

**A instalação da atualização falhou.**
Feche o app e baixe o instalador manualmente na página de [Releases](https://github.com/mauriliosfc/BacklogHealth/releases).

---

## Outros

**Como reportar um problema?**
Use o botão de **Feedback** no dashboard — ele cria uma issue diretamente no GitHub com as informações necessárias.
