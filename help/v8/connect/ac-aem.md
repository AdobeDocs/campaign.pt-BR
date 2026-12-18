---
title: Trabalhar com o Campaign e o Adobe Experience Manager
description: Saiba como trabalhar com o Campaign e o Adobe Experience Manager
feature: Experience Manager Integration
role: Admin, User
level: Beginner
exl-id: e83893f7-a8be-48a3-a7a6-aced7b4d4f69
TQID: 'https://experienceleague.adobe.com/LM635Kjl7bucy1SMcEPuhCElUI7MNrO4B3fwo9fpyFQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1018'
ht-degree: 11%
---
# Trabalhar com o Campaign e o Adobe Experience Manager {#ac-aem}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como conectar o Adobe Experience Manager as a Cloud Service, importar conteúdo de email e importar ativos para poder gerenciar o conteúdo de seus emails diretamente no Adobe Experience Manager.

>[!ENDSHADEBOX]

A integração entre o Adobe Campaign e o Adobe Experience Manager (AEM) permite gerenciar o conteúdo das entregas de email, bem como seus formulários diretamente no Adobe Experience Manager.

## Usar o Adobe Experience Manager as a Cloud Service com a interface da Web do Campaign {#aem-cs-web-ui}

Com a interface de usuário da Web do Campaign, você pode conectar seu ambiente do Adobe Experience Manager as a Cloud Service para centralizar seu conteúdo. Uma única fonte da verdade para ativos e modelos mantém seus emails consistentes em todos os canais e evita a duplicação do conteúdo entre as duas soluções.

* **Assets**: gerencie seus ativos no Adobe Experience Manager Assets e reutilize-os diretamente em seu conteúdo de email. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/campaign-web/v8/integrations/aem-assets){target="_blank"}
* **Modelos**: crie e aprove modelos de email no Adobe Experience Manager as a Cloud Service e, em seguida, use-os como modelos de conteúdo em suas entregas. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/campaign-web/v8/integrations/aem-content){target="_blank"}

A conexão depende de uma conta externa **[!UICONTROL AEM]** configurada no console do cliente. Consulte [Contas externas](../config/external-accounts.md).

## Usar o Adobe Experience Manager com o console do cliente {#aem-console}

As seções abaixo descrevem a integração no console do cliente do Campaign.

[Saiba mais sobre o Adobe Experience Manager neste documento](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html?lang=pt-BR#aem-and-adobe-campaign-integration-workflow){target="_blank"}.


>[!NOTE]
>
>Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support) para integrar o Adobe Experience Manager ao Campaign.

## Importar conteúdo do Adobe Experience Manager {#integrating-with-aem}

Essa integração pode ser usada para criar um boletim informativo no Adobe Experience Manager que será usado no Adobe Campaign como parte de uma campanha de email.

**No Adobe Experience Manager:**

1. Navegue até a instância do autor [!DNL Adobe Experience Manager] e clique em Adobe Experience no canto superior esquerdo da página. Escolha **[!UICONTROL Sites]** no menu.

   ![Menu Navegação do Adobe Experience Manager com a opção Sites realçada](assets/aem_authoring_1.png)

1. Acessar **[!UICONTROL Campaigns > Name of your brand (here we.Shopping) > Main Area > Email]**.

1. Clique em **[!UICONTROL Create]** e selecione **[!UICONTROL Page]** no menu suspenso.

   ![Pasta Email do AEM Sites com o menu Criar aberto e Página selecionada](assets/aem_authoring_2.png)

1. Selecione o modelo **[!UICONTROL Adobe Campaign Email]** e nomeie o informativo.

1. Depois de criar sua página, acesse o menu **[!UICONTROL Page information]** e clique em **[!UICONTROL Open Properties]**.

   ![Editor de página do informativo com o menu Informações da página aberto e Propriedades para abrir realçado](assets/aem_authoring_3.png)

1. Personalize seu conteúdo de email adicionando componentes, como campos de personalização do Adobe Campaign. Saiba mais em [documentação do Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/authoring/aem-adobe-campaign/campaign.html?lang=pt-BR#editing-email-content){target="_blank"}.

1. Quando o email estiver pronto, navegue até o menu **[!UICONTROL Page information]** e clique em **[!UICONTROL Start workflow]**.

   ![Editor de página do informativo com o menu Informações da página aberto e Iniciar fluxo de trabalho realçado](assets/aem_authoring_4.png)

1. Na primeira lista suspensa, selecione **[!UICONTROL Approve Adobe Campaign]** como modelo de fluxo de trabalho e clique em **[!UICONTROL Start workflow]**.

   ![Iniciar caixa de diálogo de Fluxo de Trabalho com Aprovar para Adobe Campaign selecionado como o modelo de fluxo de trabalho](assets/aem_authoring_5.png)

1. Um aviso de isenção de responsabilidade será exibido na parte superior da página informando, `This page is subject to the workflow Approve for Adobe Campaign`. Clique em **[!UICONTROL Complete]** ao lado do aviso de isenção de responsabilidade para confirmar a revisão e clique em **[!UICONTROL Ok]**.

1. Clique novamente em **[!UICONTROL Complete]** e selecione **[!UICONTROL Newsletter approval]** no menu suspenso **[!UICONTROL Next Step]**.

   ![Caixa de diálogo Concluir Item de Trabalho com Aprovação de Informativo selecionada na lista Próxima Etapa e no botão Ok](assets/aem_authoring_6.png)

Seu boletim informativo agora está pronto e sincronizado no Adobe Campaign.

**No Adobe Campaign:**

1. Na guia **[!UICONTROL Campaigns]**, clique em **[!UICONTROL Deliveries]** e em **[!UICONTROL Create]**.

1. Escolha o modelo **[!UICONTROL Email delivery with AEM content (mailAEMContent)]** no menu suspenso **[!UICONTROL Delivery template]**.

   ![Lista de modelos de entrega de campanha com Entrega de email com conteúdo do AEM (mailAEMContent) selecionado](assets/aem_authoring_7.png)

1. Adicione um **[!UICONTROL Label]** à entrega e clique em **[!UICONTROL Continue]**.

1. Clique em **[!UICONTROL Synchronize]** para acessar suas entregas do AEM.

   Se o botão não estiver visível na interface, navegue até o botão **[!UICONTROL Properties]** e acesse a guia **[!UICONTROL Advanced]**. Verifique se o campo **[!UICONTROL Content editing mode]** está configurado para **[!UICONTROL AEM]** e insira os detalhes da instância do AEM no campo **[!UICONTROL AEM account]**.

   ![Barra de ferramentas de entrega de email da campanha com o botão Sincronizar realçado](assets/aem_authoring_8.png)

1. Select a entrega do AEM criada anteriormente em [!DNL Adobe Experience Manager] e confirme clicando em **[!UICONTROL Ok]**.

   ![Sincronizar com a caixa de diálogo de conteúdo do AEM listando emails aprovados do AEM com a linha de informativo selecionada](assets/aem_authoring_11.png)

1. Certifique-se de clicar no botão **[!UICONTROL Refresh content]** sempre que forem feitas modificações na entrega do AEM.

   ![Entrega de email sincronizada com o botão Atualizar conteúdo realçado e o botão Dessincronizar](assets/aem_authoring_12.png)

1. Para remover a vinculação entre o Experience Manager e o Campaign, clique em **[!UICONTROL Desynchronize]**.

Seu email agora está pronto para ser enviado ao seu público-alvo.

## Importar ativos da biblioteca do Adobe Experience Manager Assets {#assets-library}

Você também pode inserir ativos diretamente do [!DNL Adobe Experience Manager Assets Library] ao editar um email ou uma página de aterrissagem no Adobe Campaign. Esta funcionalidade é detalhada na [documentação do Adobe Experience Manager Assets](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=pt-BR){target="_blank"}.

**No Adobe Experience Manager:**

1. Navegue até a instância do autor [!DNL Adobe Experience Manager] e clique em Adobe Experience no canto superior esquerdo da página. Escolha **[!UICONTROL Assets]** `>` **[!UICONTROL Files]** no menu.

   ![menu de navegação do AEM Assets com a opção Arquivos realçada](assets/aem_assets_1.png)

1. Clique em **Criar** e depois em **Arquivos** para importar seu ativo para a **Biblioteca da Adobe Experience Manager Assets**. Saiba mais em [documentação do Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=pt-BR#uploading-assets){target="_blank"}.

   ![exibição Arquivos do AEM Assets com o menu Criar aberto e Arquivos selecionados para carregar um ativo](assets/aem_assets_2.png)

1. Renomeie o ativo, se necessário, e selecione **Carregar**.

Seu ativo foi carregado para sua **Biblioteca da Adobe Experience Manager Assets**.

**No Adobe Campaign:**

1. No Adobe Campaign, crie uma nova entrega navegando até a guia **Campanhas**, clique em **Entregas** e no botão **Criar** acima da lista de entregas existentes.

   ![Lista de deliveries do Campaign na guia Campanhas com o botão Criar realçado](assets/aem_assets_3.png)

1. Selecione um **Modelo de entrega** e nomeie a entrega.

1. Defina e personalize o conteúdo da mensagem. [Saiba mais](../send/email.md)

1. Para usar sua **biblioteca Adobe Experience Manager Assets**, acesse o **[!UICONTROL Properties]** da entrega do AEM e selecione a guia **[!UICONTROL Advanced]**.

   Escolha sua **conta do AEM** e habilite a opção **[!UICONTROL Use above AEM instance as shared asset library]**.

   ![Guia Avançado de propriedades de entrega com o conjunto de contas da AEM e a opção de biblioteca de ativos compartilhados habilitada](assets/aem_authoring_9.png)

1. No ícone **Imagem**, acesse o menu **[!UICONTROL Select a shared asset]**.

   ![Menu de imagens do editor de email do Campaign com o destaque Selecionar um ativo compartilhado](assets/aem_assets_4.png)

1. Na janela de seleção, selecione uma imagem da sua **biblioteca Adobe Experience Manager Assets** e **Selecione**.

   ![Selecione uma janela de ativo compartilhado listando os arquivos da biblioteca AEM Assets com jogging-newsletter.jpg selecionado](assets/aem_assets_5.png)

Seu ativo agora é carregado para o delivery de email. Agora você pode especificar o público-alvo, confirmar o delivery e continuar com o envio.
