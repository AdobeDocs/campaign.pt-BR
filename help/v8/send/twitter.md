---
title: Postar mensagens no X (Twitter) com o Adobe Campaign
description: Saiba como usar o módulo Adobe Campaign Social Marketing para postar mensagens no X (antigo Twitter) e enviar mensagens diretas aos seus seguidores
role: User
level: Beginner, Intermediate
exl-id: 0783e289-ae8e-4bb7-80f1-f90937a528c1
TQID: 'https://experienceleague.adobe.com/VWrEUKs-J0gBHkhpyqKOQie5DFcweMywIzxq-dhW4AE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '937'
ht-degree: 19%
---
# Postar mensagens no X (Twitter) com o Adobe Campaign {#post-tw-messages}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar e publicar uma publicação X, verificá-la com uma prova, enviar mensagens diretas aos seguidores e acessar dados de rastreamento para obter uma renderização exata em uma página de teste X privada antes de publicar.

>[!ENDSHADEBOX]

O Adobe Campaign vem com um módulo de **Marketing Social** que permite interagir com seus clientes e clientes potenciais via X (anteriormente conhecido como Twitter).

Após configurar a integração, é possível:

* Enviar mensagens diretas aos seus seguidores
* Publicar em sua conta do X
* Colete novos contatos recuperando os dados do perfil, o que permite realizar campanhas de direcionamento e, quando possível, implementar estratégias entre canais. Esta ação requer o consentimento do usuário.


As etapas de configuração para integrar sua conta X ao Adobe Campaign estão descritas em [Trabalhar com o Campaign e X (Twitter)](../connect/ac-tw.md).

## Criar e publicar uma publicação X {#publish-on-tw}

Siga as etapas abaixo para postar uma mensagem em sua conta X:

1. Criar um delivery X

   Crie uma nova entrega com base no modelo de entrega **[!UICONTROL Tweet (twitter)]**.

   ![Nova caixa de diálogo de entrega com o modelo de entrega Tweet (twitter) selecionado na lista de modelos](assets/tw-new-delivery.png)

1. Seleção do público alvo principal

   Select as contas para as quais você deseja enviar publicações.

   ![Caixa de diálogo de destino do Select na guia Destino principal com o destino de conta do Twitter e o botão Adicionar realçado](assets/tw-define-target.png)

   1. Clique no link **[!UICONTROL To]**.
   1. Clique no botão **[!UICONTROL Add]**.
   1. Selecione **[!UICONTROL A Twitter account]**.
   1. No campo **[!UICONTROL Folder]**, selecione a pasta de serviço que contém a conta X. Em seguida, selecione a conta X para a qual deseja enviar o tweet.

1. Selecionar o público alvo da prova

   A guia **[!UICONTROL Target of the proofs]** permite definir a conta X a ser usada para deliveries de teste antes do delivery final.

   Conforme detalhado nas [etapas de configuração](../connect/ac-tw.md#tw-test-account), você deve criar uma conta X de teste privada dedicada ao envio de provas.

   >[!NOTE]
   >
   >Se estiver usando a mesma conta de teste X para todas as entregas, você pode salvar o público alvo de prova no modelo de entrega **[!UICONTROL Tweet]**, acessível através do nó **[!UICONTROL Resources > Templates > Delivery templates]**. O target de prova será preenchido por padrão para cada nova entrega.

1. Definir o conteúdo da publicação

   Insira o conteúdo da sua publicação na guia **[!UICONTROL Content]**.

   ![Guia Conteúdo de uma entrega de Tweet com o texto da publicação e um campo de personalização inserido](assets/tw-delivery-content.png)

   >[!CAUTION]
   >
   >Ao fazer uma contabilização em X, as seguintes limitações se aplicam:
   >
   >* A mensagem não pode exceder 140 caracteres.
   >* O formato HTML não é compatível.
   >

1. Visualizar sua publicação

   Navegue pela guia **[!UICONTROL Preview]** para verificar a renderização da sua publicação.

   ![Guia Visualizar de uma entrega de Tweet mostrando o texto de postagem renderizado com o nome de serviço](assets/tw-delivery-preview.png)

   1. Clique na guia **[!UICONTROL Preview]**.
   1. Clique no menu suspenso **[!UICONTROL Test personalization]** e selecione **[!UICONTROL Service]**.
   1. No campo **[!UICONTROL Folder]**, selecione a pasta de serviço que contém a conta X.

1. Enviar uma prova

   Antes de publicar seu tweet, valide-o enviando uma prova de sua publicação: você pode obter uma renderização exata da publicação em uma página de teste X privada.

1. Postar a mensagem

   1. Depois que o conteúdo for aprovado, clique no botão **[!UICONTROL Send]**.
   1. Selecione **[!UICONTROL Deliver as soon as possible]** e clique no botão **[!UICONTROL Analyze]**.
   1. Quando a análise for concluída, verifique o resultado.
   1. Clique em **[!UICONTROL Confirm delivery]** e depois em **[!UICONTROL Yes]**.

## Enviar mensagens diretas aos seguidores {#direct-tw-messages}

O fluxo de trabalho técnico **[!UICONTROL Synchronize Twitter accounts]** recupera a lista de X seguidores para que você possa enviar mensagens diretas a eles. [Saiba mais](../connect/ac-tw.md#synchro-tw-accounts)

Para enviar mensagens diretas aos seus seguidores, siga as etapas abaixo:

1. Crie uma entrega X com base no modelo de entrega interno **[!UICONTROL Tweet (Direct Message)]**.

1. Seleção do público alvo principal

   ![Caixa de diálogo de destino do Select com mapeamento de assinaturas do visitante e o botão Adicionar destacado para mensagem direta](assets/tw-dm-define-target.png)

   1. Select o link **[!UICONTROL To]** e o botão **[!UICONTROL Add]**.

   1. Escolha um tipo de direcionamento

      * Select **[!UICONTROL Twitter subscribers]** para enviar uma mensagem direta a todos os seus seguidores.

      * Selecione **[!UICONTROL Filter conditions]** para definir uma consulta e visualizar seu resultado. Saiba como criar um filtro em [Filtros avançados](../audiences/create-filters.md#advanced-filters).

1. Select o público alvo da prova da guia **[!UICONTROL Target of the proofs]**: esta conta receberá a prova da sua mensagem direta.

   Conforme detalhado nas [etapas de configuração](../connect/ac-tw.md#tw-test-account), você deve criar uma conta X de teste privada dedicada ao envio de provas.


   >[!NOTE]
   >
   >Se desejar enviar todas as provas de mensagem direta para a mesma conta X, você pode salvar o público alvo de prova no modelo de entrega **[!UICONTROL Tweet (Direct Message)]**, acessível através do nó **[!UICONTROL Resources > Templates > Delivery templates]**.

1. Insira o conteúdo da mensagem na guia **[!UICONTROL Content]**.

   ![Guia Conteúdo de uma entrega de mensagem direta do Twitter com texto de mensagem personalizado](assets/tw-dm-content.png)

   Campos de personalização podem ser usados da mesma forma que para entregas por email, por exemplo, para adicionar o nome do seguidor no corpo da mensagem. Saiba mais em [Introdução à personalização](../send/personalize.md).

1. Visualizar sua mensagem

   Navegue pela guia **[!UICONTROL Preview]** para verificar a renderização da sua publicação.

   ![Guia Visualizar de uma mensagem direta do Twitter mostrando o texto personalizado para um assinante selecionado](assets/tw-dm-preview.png)

   1. Clique na guia **[!UICONTROL Preview]**.
   1. Clique no menu suspenso **[!UICONTROL Test personalization]** e selecione **[!UICONTROL Visitor Subscription]**.
   1. Escolha uma conta X com a qual deseja testar a visualização.

1. Enviar uma prova

   Antes de enviar a mensagem, valide-a [enviando uma prova para uma conta de teste](../send/preview-and-proof.md): você pode obter uma renderização exata da mensagem em uma conta X privada e verificar o conteúdo e a personalização.

1. Enviar a mensagem direta

   1. Depois que o conteúdo for aprovado, clique no botão **[!UICONTROL Send]**.
   1. Selecione **[!UICONTROL Deliver as soon as possible]** e clique no botão **[!UICONTROL Analyze]**.
   1. Quando a análise for concluída, verifique o resultado.
   1. Clique em **[!UICONTROL Confirm delivery]** e depois em **[!UICONTROL Yes]**.

>[!CAUTION]
>
>Não é possível enviar mais de 250 mensagens diretas por dia. Para não exceder esse limite, é possível entregar em ondas. Para obter mais informações, consulte esta [seção](configure-and-send.md#sending-using-multiple-waves).


## Acessar dados de rastreamento {#tw-tracking}

No modelo de entrega **[!UICONTROL Tweet]** interno, o rastreamento é habilitado por padrão.

Os dados de rastreamento podem ser exibidos nos relatórios do delivery e na guia **[!UICONTROL Edit > Tracking]** do delivery e do serviço.

A configuração de rastreamento é a mesma de uma entrega de email. Saiba mais sobre o [rastreamento](tracking.md).

