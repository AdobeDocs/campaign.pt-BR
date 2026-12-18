---
product: campaign
title: Fluxo de trabalho de entrega entre canais
description: Saiba mais sobre os fluxos de trabalho de entrega entre canais
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 67%
---
# Fluxo de trabalho de entrega entre canais{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um público-alvo, criar um email com uma oferta e segmentar os destinatários por comportamento, para poder enviar um email para um grupo e uma mensagem SMS para outro grupo.

>[!ENDSHADEBOX]

Esse caso de uso apresenta um exemplo envolvendo um fluxo de trabalho de entrega entre canais. O conceito geral de entregas entre canais é apresentado [nesta seção](cross-channel-deliveries.md).

O objetivo é segmentar um público-alvo dos destinatários do banco de dados em diferentes grupos com o objetivo de enviar um e-mail para um grupo e uma mensagem SMS para outro grupo.

As principais etapas de implementação para este caso de uso são as seguintes:

1. Criação de uma atividade **[!UICONTROL Query]** para segmentar seu público-alvo.
1. Criação de uma atividade **[!UICONTROL Email delivery]** contendo um link para uma oferta.
1. Usar uma atividade **[!UICONTROL Split]** para:

   * Enviar outro e-mail para os destinatários que não abriram o primeiro e-mail.
   * Enviar um SMS para os destinatários que abriram o e-mail, mas não clicaram no link da oferta.
   * Adicionar ao banco de dados os destinatários que abriram o e-mail e clicaram no link.

![Fluxo de trabalho de um email e uma consulta de membros Gold, por meio da opção Wait and Split, para email de Lembrete, SMS e List update](assets/wkf_cross-channel_7.png)

## Etapa 1: criar o público {#step-1--build-the-audience}

Para definir seu target, crie uma consulta para identificar os destinatários.

1. Crie uma campanha. Saiba mais em [Criar campanhas de marketing](../campaigns/marketing-campaign-create.md).
1. Na guia **[!UICONTROL Targeting and workflows]** da campanha, adicione uma atividade de **Query** ao fluxo de trabalho. Para obter mais informações sobre o uso dessa atividade, consulte [esta seção](query.md).
1. Defina os destinatários que receberão suas entregas. Por exemplo, selecione os membros &quot;Ouro&quot; como a target dimension.
1. Adicione as condições do filtro à sua consulta. Neste exemplo, selecione destinatários que tenham um endereço de e-mail e um número de celular.

   ![A janela de filtro para membros List Gold com condições Email não está vazia e Mobile não está vazia](assets/wkf_cross-channel_3.png)

1. Salve as alterações.

## Etapa 2: Criar um email incluindo uma oferta {#step-2--create-an-email-including-an-offer}

1. Crie uma entrega de email
1. Crie a mensagem e insira um link incluindo uma oferta no conteúdo.

   ![Janela de gerenciamento de ofertas com as opções de Seleção de oferta, Campo de espaço de oferta e Excluir destinatários não qualificados](assets/wkf_cross-channel_1.png)

   Para obter mais informações sobre como integrar uma oferta ao corpo de uma mensagem, consulte [Enviar emails com o Adobe Campaign](../../v8/send/email.md).

1. Salve as alterações.
1. Clique com o botão direito do mouse na atividade **[!UICONTROL Email delivery]** para abri-la.
1. Selecione a opção **[!UICONTROL Generate an outbound transition]** para recuperar a população e os logs de rastreamento.

   ![Atividade de entrega de email com a opção Gerar uma transição de saída selecionada](assets/wkf_cross-channel_2.png)

   Isso permitirá usar essas informações para enviar outra entrega dependendo dos comportamentos dos destinatários ao receberem o primeiro e-mail.

1. Adicione uma atividade **[!UICONTROL Wait]** para dar alguns dias para os destinatários abrirem o email.

   ![Atividade de espera com o campo Duração definido como 3d](assets/wkf_cross-channel_4.png)

## Etapa 3: Segmentar o público resultante {#step-3--segment-the-resulting-audience}

Depois que seu target for identificado e sua primeira entrega for criada, será necessário segmentar o target em diferentes populações usando condições de filtro.

1. Adicione uma atividade **Split** ao fluxo de trabalho e abra-a. Para obter mais informações sobre o uso dessa atividade, consulte [esta seção](split.md).
1. Crie três segmentos a partir da população upstream processado na consulta.

   ![Guia Dividir Subconjuntos de atividades com três subconjuntos: não abriu o email, foi aberto, mas não clicou no link, clicou](assets/wkf_cross-channel_6.png)

1. Para o primeiro subconjunto, selecione a opção **[!UICONTROL Add a filtering condition on the inbound population]** e clique em **[!UICONTROL Edit]**.

   ![Subconjunto dividido Não abriu o email com Adicionar uma condição de filtragem na população de entrada e o link Editar](assets/wkf_cross-channel_8.png)

1. Selecione **[!UICONTROL Recipients of a delivery]** como o filtro de restrição e clique em **[!UICONTROL Next]**.

   ![Janela de dimensão de filtragem e direcionamento com Destinatários de uma entrega selecionada na lista de filtros de restrição](assets/wkf_cross-channel_9.png)

1. Nas configurações de filtro, selecione **[!UICONTROL Recipients who have not opened or clicked (email)]** na lista suspensa **[!UICONTROL Behavior]** e selecione o email, incluindo a oferta que você deseja enviar na lista de entrega. Clique em **[!UICONTROL Finish]**.

   ![Janela do elemento de destino com comportamento definido para destinatários que não abriram ou clicaram (email) e uma entrega selecionada](assets/wkf_cross-channel_10.png)

1. Continue de forma semelhante no segundo subconjunto e selecione **[!UICONTROL Recipients who have not clicked (email)]** na lista suspensa **[!UICONTROL Behavior]**.

   ![Lista de comportamentos aberta com destinatários que não clicaram (email) selecionada](assets/wkf_cross-channel_11.png)

1. Para o terceiro subconjunto, depois de selecionar o **[!UICONTROL Add a filtering condition on the inbound population]** e clicar em **[!UICONTROL Edit]**, selecione a opção **[!UICONTROL Use a specific filtering dimension]**.
1. Selecione **[!UICONTROL Recipient tracking log]** na lista suspensa **[!UICONTROL Filtering dimension]**, destaque **[!UICONTROL Filtering conditions]** na **[!UICONTROL List of restriction filters]** e clique em **[!UICONTROL Next]**.

   ![Usar uma dimensão de filtragem específica selecionada com dimensão de Filtragem definida como Log de rastreamento de destinatário](assets/wkf_cross-channel_12.png)

1. Selecione as condições do filtro como mostrado a seguir:

   ![Condições de filtro: Tipo igual a clique de email, Rótulo de entrega igual a Email com oferta de inverno e oferta de inverno](assets/wkf_cross-channel_13.png)

1. Clique em **[!UICONTROL Finish]** para salvar as alterações.

## Etapa 4: Finalizar o fluxo de trabalho {#step-4--finalize-the-workflow}

1. Adicione as atividades relevantes ao fluxo de trabalho após os três subconjuntos resultantes da atividade **[!UICONTROL Split]**:

   * Adicione uma atividade **[!UICONTROL Email delivery]** para enviar um email de lembrete para o primeiro subconjunto.
   * Adicione uma atividade **[!UICONTROL Mobile delivery]** para enviar uma mensagem SMS ao segundo subconjunto.
   * Adicione uma atividade **[!UICONTROL List update]** para adicionar os destinatários correspondentes ao banco de dados.

1. Clique duas vezes nas atividades de entrega no seu fluxo de trabalho para editá-las.
1. Clique duas vezes na atividade **[!UICONTROL List update]** e selecione a opção **[!UICONTROL Generate an outbound transition]**.
1. Clique no botão **Start** na barra de ações para executar o fluxo de trabalho.

A população direcionada pela atividade **Consulta** será segmentada para receber um e-mail ou uma entrega SMS de acordo com os comportamentos dos destinatários. A população restante será adicionada ao banco de dados usando a atividade **[!UICONTROL List update]**.
