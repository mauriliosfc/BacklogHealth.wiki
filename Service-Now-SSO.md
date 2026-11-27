# Service Now com login corporativo (SSO)

Use o modo **Login corporativo (SSO/MFA)** quando a sua empresa entra no Service Now pela conta corporativa (Microsoft, com MFA) e você não tem um usuário e senha de API.

| | Login corporativo (SSO/MFA) | Usuário e senha (API) |
|---|---|---|
| Quando usar | Sua empresa entra no Service Now pela conta corporativa | O administrador do Service Now criou um usuário de integração para você |
| O que pede | Seu ID do Service Now | Usuário e senha |
| Requisito | Microsoft Edge (já vem no Windows) | — |

A partir da **v1.4.0** não há nada para instalar: o app usa o Microsoft Edge do próprio Windows. Até a v1.3.x era preciso clicar em "Instalar componentes" antes, e isso não existe mais.

---

## Como ativar

1. Abra **Configurações** (engrenagem) → aba **Service Now**.
2. Informe a **Instância**, por exemplo `empresa.service-now.com`.
3. Escolha **Login corporativo (SSO/MFA)**.
4. Em **Seu usuário do Service Now**, informe o mesmo ID que a página de SSO da empresa pede (por exemplo `C0733221` ou `nome.sobrenome@empresa.com`). Com ele preenchido, o app pula essa página e segue direto para a Microsoft.
5. Clique em **Entrar com o Service Now**.

### O que acontece ao clicar em Entrar

- **Primeira vez:** abre uma janela do Microsoft Edge com a página de login da empresa. Escolha a sua conta e conclua a senha e o MFA, se pedirem. A janela fecha sozinha e o painel mostra **Conectado como <seu nome>**.
- **Conta já conectada ao Windows:** muitas vezes o login sai sem você digitar nada, e às vezes sem nem abrir janela.
- **Próximas vezes:** a sessão fica salva. Ao abrir o app, ele confere a sessão em 1 ou 2 segundos, sem abrir navegador.
- **Sessão expirada:** o app tenta entrar de novo sem janela. Só abre a janela do Edge se a empresa pedir senha ou MFA outra vez.

### Opções avançadas

- **URL de login do SSO:** opcional. Use só se o administrador do Service Now informar uma URL direta do provedor de SSO, por exemplo `https://empresa.service-now.com/login_with_sso.do?glide_sso_id=...`.

---

## O que é normal

- **Janelas do Edge:** a janela que abre é um Edge separado, com um perfil só para o Backlog Health. Ela não mexe nas suas abas nem nas suas contas do Edge do dia a dia.
- **Escolha de conta:** se você tem várias contas no Windows (empresa, cliente…), o app escolhe sozinho a conta do ID que você informou.
- **Aviso "Conectando ao Service Now…":** aparece enquanto a sessão é conferida ou o login é feito.
- **"Aguarde alguns segundos antes de tentar de novo":** proteção contra logins seguidos, que o Service Now pode bloquear. Espere e clique de novo.

## Sair ou trocar de conta

No painel da instância, clique em **Sair / trocar conta**. A sessão salva e o perfil do Edge daquela instância são apagados, e o próximo login nela começa do zero.

Com vários Service Now (v1.6.0), cada instância tem a sua sessão: sair de uma não desconecta as outras. Se uma cair, o aviso no dashboard diz qual é, e **Reconectar** reconecta só ela.

## Problemas

Veja [FAQ › Service Now (login corporativo)](FAQ#service-now-login-corporativo) e, para quem dá suporte, a página [Suporte](Suporte).
