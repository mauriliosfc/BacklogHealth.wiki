# Instalação

## Opção 1 — Instalador (recomendado)

1. Baixe o **[Backlog Health Setup 1.1.1.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.1.1/Backlog.Health.Setup.1.1.1.exe)**
2. Execute o instalador e siga as etapas
3. O app será instalado e um atalho criado no Desktop e no Menu Iniciar
4. Abra o **Backlog Health** pelo atalho

## Opção 2 — Versão portátil

1. Baixe o **[Backlog Health 1.1.1.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.1.1/Backlog.Health.1.1.1.exe)**
2. Execute diretamente — sem instalação necessária
3. Ideal para usar em pen drive ou sem permissão de administrador

---

## Primeira execução

Na primeira abertura o app exibe a tela de configuração:

1. Informe a **Organização** do Azure DevOps (nome ou URL completa)
2. Informe o **PAT** (Personal Access Token)
3. Clique em **"Testar conexão e carregar projetos"**
4. Selecione os projetos que deseja monitorar
5. Clique em **"Salvar"**

O dashboard abre automaticamente após salvar.

> Para gerar um PAT: Azure DevOps → User Settings → Personal Access Tokens → New Token
> Permissão mínima: `Work Items (Read)`

---

## Desinstalação

Se instalou com o instalador: **Configurações do Windows → Aplicativos → Backlog Health → Desinstalar**

Se usou a versão portátil: basta excluir o `.exe`. As configurações ficam em `%APPDATA%\Backlog Health\`.
