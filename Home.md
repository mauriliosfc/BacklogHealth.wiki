# Backlog Health — Wiki

Dashboard para monitoramento de saúde de backlogs no **Azure DevOps**, distribuído como app Windows nativo via Electron.

---

## Navegação

| Página | Descrição |
|--------|-----------|
| [Instalação](Instalacao) | Como baixar e instalar o app |
| [Configuração](Configuracao) | PAT, organização, projetos e integrações opcionais |
| [Atualização](Atualizacao) | Como funciona o sistema de atualização no app |
| [Service Now (SSO)](Service-Now-SSO) | Login corporativo (SSO/MFA) no Service Now |
| [FAQ](FAQ) | Perguntas frequentes e solução de problemas |
| [Suporte](Suporte) | Diagnóstico, logs e erros conhecidos (para quem atende usuários) |

---

## Download rápido

**Versão atual: v1.6.0**

| | Link | Indicado para |
|---|---|---|
| **Instalador** | [Backlog Health Setup 1.6.0.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.6.0/Backlog.Health.Setup.1.6.0.exe) | Uso diário — cria atalho no Desktop |
| **Portátil** | [Backlog Health 1.6.0.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.6.0/Backlog.Health.1.6.0.exe) | Sem instalar — execute direto |

**Novidades da v1.6.0:**
- Vários Service Now: cada projeto usa o Service Now do seu cliente no Review Mensal, e o dashboard do Service Now mostra os grupos de todas as instâncias. Veja [Configuração](Configuracao#vários-service-now).
- Incidentes P4 nos indicadores do Review Mensal (card, gráficos, SLA e MTTR).
- Cards da visão SN do dashboard podem ser arrastados para reordenar.
- Janela de carregamento ao abrir o app, abertura única (clicar de novo no atalho só traz a janela para frente) e reabertura automática depois de atualizar.

**Novidades da v1.5.1:** configurações do Azure DevOps numa tela só, com organizações à esquerda e conexão e projetos da organização selecionada à direita.

**Novidades da v1.5.0:** projetos com qualquer tipo de item (Issue, Product Backlog Item, Requirement ou tipos customizados) e várias organizações do Azure DevOps no mesmo dashboard. Veja [Configuração](Configuracao).

Todas as versões: [Releases](https://github.com/mauriliosfc/BacklogHealth/releases)

---

## Requisitos

- Windows 10 ou superior
- Conta no **Azure DevOps** com acesso aos projetos desejados
- **Personal Access Token (PAT)** com permissão `Work Items (Read)`
- Para o Service Now com login corporativo: **Microsoft Edge** (já vem no Windows)
