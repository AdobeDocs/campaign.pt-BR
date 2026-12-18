---
product: campaign
title: Entregas entre canais
description: Saiba mais sobre entregas entre canais
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fedcffcd-cf9b-4c3d-bd25-cb87dda30192
TQID: 'https://experienceleague.adobe.com/hD15kwTxO1uHeIQjrozZmONmVWI5ZrMn40ORMwrGbf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 50%
---
# Entregas entre canais{#cross-channel-deliveries}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um fluxo de trabalho de campanha que segmente recipients com uma atividade de Query, os divide com uma atividade Split e seleciona deliveries, com uma atividade Wait, para que os recipients não recebam muitos deliveries de uma vez.

>[!ENDSHADEBOX]

Entregas entre canais estão disponíveis na guia **[!UICONTROL Deliveries]** de [atividades do fluxo de trabalho da campanha](campaign-workflows.md).

Selecionar o modelo no qual deseja basear a entrega e definir seu conteúdo.

Você pode especificar um target para o upstream de entrega de fluxo de trabalho usando as diferentes atividades de direcionamento.

No exemplo abaixo, saiba como criar um fluxo de trabalho para enviar um email ou SMS a assinantes de notificação por push e, em seguida, uma notificação por push uma semana depois. Para fazer isso:

1. Crie uma campanha.
1. Na guia **[!UICONTROL Targeting and workflows]** da campanha, adicione uma atividade **[!UICONTROL Query]**.
1. Configurar sua query: selecione os recipients que assinaram notificações por push como o target dimension.

   >[!NOTE]
   >
   >Para as notificações por push, use a dimensão de direcionamento dos **aplicativos de assinante**.

   ![Atividade de consulta com o esquema de aplicativos do Assinante selecionado como o documento no qual filtrar.](assets/cross_channel_delivery_1.png)

1. Adicione as condições de filtro à sua consulta. Nesse caso, selecionamos destinatários com um número de celular ou endereço de email.

   ![O filtro de consulta com dispositivo móvel não está vazio e uma condição ou para email não está vazia.](assets/cross_channel_delivery_2.png)

1. Adicione uma atividade **[!UICONTROL Split]** ao fluxo de trabalho para dividir destinatários com um número de celular e aqueles com um endereço de email.
1. Na guia **[!UICONTROL Delivery]**, selecione um workflow para cada target.

   Crie seu delivery da mesma forma que com um assistente de delivery comum clicando duas vezes na atividade de delivery no seu workflow.

   ![Fluxo de trabalho de campanha com uma consulta e uma divisão que leva a uma entrega por dispositivo móvel e uma entrega por email.](assets/cross_channel_delivery_3.png)

1. Adicione e configure uma atividade **[!UICONTROL Wait]** para os destinatários não receberem muitas entregas de uma vez.
1. Adicione uma atividade **[!UICONTROL Split]** para dividir os assinantes de aplicativos móveis iOS ou Android.

   Selecione um serviço para cada um dos sistemas operacionais.

   ![Caixa de diálogo de consulta com aplicativos do assinante como targeting dimension e Assinantes de um aplicativo móvel Android selecionados.](assets/cross_channel_delivery_4.png)

1. Selecione e configure uma entrega de aplicativo móvel para cada um dos sistemas operacionais.

   ![Fluxo de trabalho com entregas de email e SMS ingressando em uma atividade de espera e, em seguida, em entregas Split to Push iOS e Push Android.](assets/cross_channel_delivery_5.png)
