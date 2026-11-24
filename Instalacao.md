# Instalação

## Opção 1 — Instalador (recomendado)

1. Baixe o **Backlog Health Setup x.y.z.exe** da [última versão](https://github.com/mauriliosfc/BacklogHealth/releases/latest)
2. Execute o instalador e siga as etapas
3. O app será instalado e um atalho criado no Desktop e no Menu Iniciar
4. Abra o **Backlog Health** pelo atalho

## Opção 2 — Versão portátil

1. Baixe o **Backlog Health x.y.z.exe** da [última versão](https://github.com/mauriliosfc/BacklogHealth/releases/latest)
2. Execute diretamente — sem instalação necessária
3. Ideal para usar em pen drive ou sem permissão de administrador

---

## Primeira execução

Na primeira abertura o app exibe a tela de configuração:

1. Informe a **Organização** do Azure DevOps (nome ou URL completa)
2. Informe o **PAT** (Personal Access Token)
3. Clique em **"Testar conexão e carregar projetos"**
4. Selecione os projetos que deseja monitorar e, para cada um, o **tipo de item principal** (o recomendado já vem selecionado)
5. Clique em **"Salvar"**

O dashboard abre automaticamente após salvar. Para acompanhar projetos de outra organização do Azure DevOps, adicione-a depois em **Configurações → Azure DevOps → + Adicionar organização**.

Para usar o Service Now, veja [Configuração › Service Now](Configuracao#service-now-opcional). No login corporativo (SSO) não há componentes para instalar.

> Para gerar um PAT: Azure DevOps → User Settings → Personal Access Tokens → New Token
> Permissão mínima: `Work Items (Read)`

---

## Desinstalação

Se instalou com o instalador: **Configurações do Windows → Aplicativos → Backlog Health → Desinstalar**

Se usou a versão portátil: basta excluir o `.exe`.

Nos dois casos as configurações e a sessão do Service Now ficam em `%APPDATA%\backlog-health\`. Apague essa pasta para remover tudo.
