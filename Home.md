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

**Versão atual: v1.5.1**

| | Link | Indicado para |
|---|---|---|
| **Instalador** | [Backlog Health Setup 1.5.1.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.5.1/Backlog.Health.Setup.1.5.1.exe) | Uso diário — cria atalho no Desktop |
| **Portátil** | [Backlog Health 1.5.1.exe](https://github.com/mauriliosfc/BacklogHealth/releases/download/v1.5.1/Backlog.Health.1.5.1.exe) | Sem instalar — execute direto |

**Novidades da v1.5.1:** configurações do Azure DevOps numa tela só, com organizações à esquerda e conexão e projetos da organização selecionada à direita.

**Novidades da v1.5.0:** projetos com qualquer tipo de item (Issue, Product Backlog Item, Requirement ou tipos customizados) e várias organizações do Azure DevOps no mesmo dashboard. Veja [Configuração](Configuracao).

Todas as versões: [Releases](https://github.com/mauriliosfc/BacklogHealth/releases)

---

## Requisitos

- Windows 10 ou superior
- Conta no **Azure DevOps** com acesso aos projetos desejados
- **Personal Access Token (PAT)** com permissão `Work Items (Read)`
- Para o Service Now com login corporativo: **Microsoft Edge** (já vem no Windows)
