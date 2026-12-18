---
title: Trabalhar com o Campaign e o X (Twitter)
description: Saiba como integrar seu ambiente do Campaign ao X (anteriormente conhecido como Twitter)
role: User, Admin
feature: Social Marketing
level: Beginner, Intermediate
exl-id: 5523217a-b95f-4639-b941-52eb7d5a0203
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/7Vd-T9MF-QnXjdkZJe0m0Z0r5n2HL3uWC3Md2C0lZAU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1206'
ht-degree: 9%
---
# Trabalhar com o Campaign e o X (Twitter) {#tw-ac-ovv}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como configurar uma conta de desenvolvedor e um aplicativo do X, criar um serviço do Twitter no Campaign e sincronizar sua conta do X para poder postar mensagens e enviar mensagens diretas aos seus seguidores.

>[!ENDSHADEBOX]

O módulo **Managing social networks (Social Marketing)** permite interagir com seus clientes via X (anteriormente conhecido como Twitter). Use esse recurso para:

* Postar mensagens e enviar DMs - Use o Adobe Campaign Social Marketing para postar mensagens no X. Você também pode enviar mensagens diretas a todos os seus seguidores.

* Coletar novos contatos - O Adobe Campaign Social Marketing também facilita a aquisição de novos contatos: entre em contato com os usuários e pergunte se desejam compartilhar suas informações de perfil. Se eles aceitarem, o Adobe Campaign recuperará automaticamente os dados, o que permite realizar campanhas de direcionamento e, quando possível, implementar estratégias entre canais.


>[!NOTE]
>
>Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support) para conectar o Campaign com X. O complemento **Gerenciamento de redes sociais (Marketing Social)** deve ser instalado em seu ambiente por meio do pacote dedicado e a Conta Externa do Twitter deve ser configurada.


Para configurar o Adobe Campaign para publicar tweets em suas contas do X, delegue acesso de gravação ao Adobe Campaign para essas contas. Para fazer isso, você deve:

1. Crie uma conta X e cadastre-se em uma conta de desenvolvedor. [Saiba mais](#dev-account)
1. (opcional) Crie uma conta de teste X para enviar provas. [Saiba mais](#tw-test-account)
1. Crie um aplicativo X (um aplicativo por conta X). [Saiba mais](#create-an-app-on-twitter)
1. Crie um novo serviço para **[!UICONTROL Twitter]** (um serviço por conta X). [Saiba mais](#create-tw-service)
1. Sincronize sua conta X com o Campaign. [Saiba mais](#synchro-tw-accounts)

## X conta do desenvolvedor {#dev-account}

Para começar com esta integração, você deve se inscrever em uma [X conta de desenvolvedor](https://developer.twitter.com){target="_blank"}.

O Campaign usa a versão 1.1 da API X. Para usá-lo, você precisa solicitar acesso elevado por meio do Portal do desenvolvedor. Saiba mais sobre o X Elevated Access [nesta página](https://developer.twitter.com/en/portal/products/elevated){target="_blank"}.

## Criar um aplicativo no X {#create-an-app-on-twitter}

Depois de ter sido aprovado com Acesso elevado, crie um aplicativo X para permitir que o Adobe Campaign crie publicações em sua conta X. Para fazer isso, siga as etapas abaixo:

1. Faça logon em sua conta X.
1. Conecte-se ao [X portal do desenvolvedor](https://developer.twitter.com/en/apps){target="_blank"}.
1. Select **Criar um aplicativo**.
1. Deixe o X assistant orientá-lo pelo processo.
1. Para permitir que o Adobe Campaign crie publicações em sua conta, edite as **Permissões do aplicativo** na seção Configuração de autenticação de usuário do seu aplicativo. **Mensagens diretas, de leitura e de gravação** do Select.

   ![Permissões de aplicativo com mensagem direta e de leitura e gravação selecionadas](assets/tw-permissions.png)

1. Na seção **Tipo de aplicativo**, selecione **Aplicativo Web, Aplicativo Automatizado ou Bot**. Você pode deixar o campo **URL de retorno** vazio e salvar sua configuração.

   ![Tipo de aplicativo com Aplicativo Web, Aplicativo Automatizado ou Bot selecionado como cliente confidencial](assets/tw-app-type.png)

1. De volta ao painel do aplicativo, selecione seu aplicativo e navegue até a guia **Chaves e tokens**. Em **Token de Acesso e Segredo**, se a permissão **Ler, Gravar e Mensagens Diretas** não for mencionada, você deverá regenerar o token e o segredo do seu aplicativo. Observe que todas as chaves e tokens devem ser salvas após a criação. Você precisará deles para configurar o serviço Campaign Twitter.

   ![Tokens de Autenticação mostrando o Token de Acesso e o Segredo criados com permissões de Leitura, Gravação e Mensagens Diretas](assets/tw-permissions-check.png)


>[!NOTE]
>
>Você precisa de um aplicativo por conta X. Como consequência, você deve criar outra aplicação de teste para enviar provas para sua conta de teste.
>

## Criar um serviço do Twitter no Campaign {#create-tw-service}

Para vincular a instância do Campaign à conta X, crie um serviço do **Twitter** e delegue acesso de gravação ao Campaign.

>[!CAUTION]
>
>Crie um serviço do **Twitter** por conta X. Como consequência, você deve criar outro serviço de teste para enviar provas para sua [conta de teste](#tw-test-account).
>
>Cada serviço do **Twitter** também deve ser criado pela Adobe na sua instância de mid-sourcing (MID). Entre em contato com seu representante da Adobe para configurar seu ambiente.
>

Para inserir as configurações, você deve acessar o Console do cliente do Adobe Campaign e as permissões do aplicativo X.

1. No **Adobe Campaign**, navegue até a guia **[!UICONTROL Profiles and targets]** e selecione o link **[!UICONTROL Services and Subscriptions]**
1. Crie um novo serviço.
1. Selecione o tipo **[!UICONTROL Twitter]**.
1. Insira o rótulo e o nome interno do serviço.

   >[!CAUTION]
   >
   >O **[!UICONTROL Internal name]** do serviço deve ser exatamente o mesmo nome da sua conta X.
   >

1. Por padrão, os seguidores são salvos na pasta **[!UICONTROL Visitors]**. Você pode selecionar outro local no campo **[!UICONTROL Visitor folder]**. [Saiba mais](../send/twitter.md#direct-tw-messages)

   ![Formulário Novas Ofertas de Serviço Disponíveis com Rótulo, Tipo de Email, Pasta do visitante e os campos de token de consumidor e acesso OAuth](assets/tw-service-in-ac.png)

   >[!NOTE]
   >
   >A opção **[!UICONTROL Synchronize subscriptions]** está habilitada por padrão: essa opção recupera automaticamente a lista de X seguidores para que você possa [enviar mensagens diretas a eles](../send/twitter.md#direct-tw-messages). A sincronização é executada por um [fluxo de trabalho técnico dedicado](#synchro-tw-accounts).

1. No aplicativo X, copie o conteúdo dos campos **Chave da API** e **[Segredo da Chave da API]** e cole-os nos campos **[!UICONTROL Consumer key]** e **[!UICONTROL Consumer secret]** do serviço **Twitter** do Campaign.

1. No aplicativo X, copie o conteúdo dos campos **Token de acesso** e **Segredo do token de acesso** e cole-os nos campos **[!UICONTROL Access token]** e **[!UICONTROL Access token secret]** do serviço **Twitter** do Campaign.

1. No Console do Cliente do Campaign, clique em **[!UICONTROL Save]**. Agora você delegou acesso de gravação ao Adobe Campaign.

Para verificar as configurações, é possível:

* Edite o serviço **Twitter** que acabou de criar.
* Navegue pela guia **[!UICONTROL Twitter page]**: sua conta do Twitter deve ser exibida.
  ![Guia de página do Twitter do Serviço no console do Adobe Campaign exibindo a conta vinculada do Jane Marge](assets/tw-page.png)

## Sincronizar a conta do X {#synchro-tw-accounts}

A sincronização entre o Campaign e o X é gerenciada por meio de workflows técnicos dedicados. Esses fluxos de trabalho são armazenados na pasta **[!UICONTROL Administration > Production > Technical workflows > Managing social networks]**.

Elas são interrompidas por padrão: você deve iniciá-las manualmente quando começar a usar o módulo **Marketing Social**.

O fluxo de trabalho técnico do **[!UICONTROL Synchronization of Twitter accounts]** sincroniza as contas X no Adobe Campaign. Esse workflow recupera a lista de seguidores X para que você possa enviar mensagens diretas a eles. [Saiba mais](../send/twitter.md#direct-tw-messages)

Por padrão, esse workflow é acionado todas as quintas-feiras às 7h30. Você pode usar a opção **[!UICONTROL Execute pending task(s) now]** para iniciar o fluxo de trabalho a qualquer momento enquanto implementa essa integração.  Também é possível editar o scheduler para alterar a frequência de acionamento do fluxo de trabalho. Saiba mais em [Configurando a atividade Scheduler](../../automation/workflow/scheduler.md#configuring-scheduler-activity).

>[!CAUTION]
>
>Para recuperar a lista de assinantes X, a opção **[!UICONTROL Twitter account synchronization]** deve ser marcada para o serviço vinculado à conta. [Saiba mais](#create-tw-service)

Os seguidores são armazenados em uma tabela específica: a tabela de visitantes. Para exibir a lista de X seguidores, navegue até **[!UICONTROL Profiles and Targets > Visitors]**.

Para cada seguidor, o Adobe Campaign armazena as seguintes informações:

* **[!UICONTROL Origin]**: Twitter
* **[!UICONTROL External ID]**: identificador do usuário
* **[!UICONTROL Username]**: nome da conta do usuário
* **[!UICONTROL Full name]**: nome do usuário
* **[!UICONTROL Number of friends]**: número de seguidores
* **[!UICONTROL Checked]**: este campo indica se o usuário tem uma conta verificada do Twitter

Quando essa configuração estiver concluída, você poderá criar publicações em suas contas X e enviar mensagens diretas aos seus seguidores. [Saiba mais](../send/twitter.md)

## Criar uma conta de teste em X {#tw-test-account}

Além de uma conta X, crie uma conta X privada que possa ser usada para enviar [provas de tweet](../send/twitter.md). Para fazer isso, siga as etapas abaixo:

1. Crie uma nova conta X.
1. Acesse as **Configurações** da conta.
1. Navegue até **Privacidade e Segurança** e **Público-alvo e Marcação** e marque a opção **Proteger suas postagens**. Suas publicações e outras informações da conta só estarão visíveis para as pessoas que seguem você.

![X configurações Página de público-alvo, mídia e marcação com a opção Proteger suas postagens selecionada](assets/do-not-localize/social_tw_test_page.png)

Configure seu aplicativo X e o serviço do Campaign para funcionar com essa conta de teste, conforme descrito acima.
