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

---

## Dashboard

**Os indicadores de saúde estão sempre como "Crítico".**
Os indicadores são calculados apenas sobre **User Stories abertas**. Verifique se o projeto tem User Stories com Story Points e responsáveis atribuídos.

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
