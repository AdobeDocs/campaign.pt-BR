---
title: Enviar notificação por push com o Adobe Campaign
description: Introdução à notificação por push no Campaign
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f04c6e0c-f2b9-496a-9697-04ef4c3411ee
TQID: 'https://experienceleague.adobe.com/p2PfMRhMJi7WEDptyTEzpSp6u6WVFjqSvaC9g8Qaq9g'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1192'
ht-degree: 45%
---
# Criar e enviar notificações por push{#push-notifications-create}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar notificações por push do iOS e do Android a partir de modelos de entrega e inserir valores de variável do aplicativo para que você possa definir o comportamento da notificação e, em seguida, testar, enviar e monitorar suas entregas.

>[!ENDSHADEBOX]

Os deliveries por aplicativos móveis permitem enviar notificações para dispositivos iOS e Android.

Antes de começar a enviar notificações por push com o Adobe Campaign, certifique-se de que as configurações e integrações estejam definidas no aplicativo móvel e nas tags da Adobe Experience Platform. [Saiba mais sobre a configuração de push.](push-settings.md).

>[!CAUTION]
>
>Algumas alterações importantes no serviço Android Firebase Cloud Messaging (FCM) serão lançadas em 2024 e podem afetar sua implementação do Adobe Campaign. A configuração dos serviços de assinatura para mensagens por push no Android pode precisar ser atualizada para oferecer suporte a essa alteração. É recomendado verificar isso antecipadamente e tomar as devidas ações.

## Criar sua primeira notificação por push {#push-create}

Esta seção detalha os elementos específicos para o delivery de notificações iOS e Android.

>[!IMPORTANT]
>
>No contexto de uma [implantação corporativa (FFDA)](../architecture/enterprise-deployment.md), o registro móvel agora é **assíncrono**. [Saiba mais](../architecture/staging.md)


Para criar uma nova entrega, navegue até a guia **[!UICONTROL Campaigns]**, clique em **[!UICONTROL Deliveries]** e no botão **[!UICONTROL Create]** acima da lista de entregas existentes.

![Lista de entregas na guia Campanhas com o link Entregas realçado e uma seta no botão Criar](assets/delivery_step_1.png)


Por padrão, o Adobe Campaign vem com dois templates de delivery: um para o iOS, um para o Android. É possível duplicá-los para definir suas próprias configurações. As etapas para configurar um delivery por push com base nesses modelos estão detalhadas abaixo.

>[!BEGINTABS]

>[!TAB iOS]

Para enviar notificações em dispositivos iOS, siga estas etapas:

1. Selecione o modelo de entrega **[!UICONTROL Deliver on iOS]**.

   ![Lista de modelos de entrega com Deliver on iOS (ios) selecionada antes de clicar em Continuar](assets/push_ios_1.png)

1. Para definir o target da notificação, clique no link **[!UICONTROL To]** e, em seguida, clique em **[!UICONTROL Add]**.

   ![Caixa de diálogo de destino do Select com mapeamento de aplicativos do assinante e o botão Adicionar na população do destino de entrega](assets/push_ios_2.png)

1. Select **[!UICONTROL Subscribers of an iOS mobile application (iPhone, iPad)]**, selecione o serviço relevante para seu aplicativo móvel e selecione a versão iOS do aplicativo.

   ![Etapa de Tipo de Destino com Assinantes de um aplicativo iOS para dispositivos móveis (iPhone, iPad) selecionada](assets/push_ios_3.png)

1. Escolha seu **[!UICONTROL Notification type]**: **[!UICONTROL General notification (Alert, Sound, Badge)]** ou **[!UICONTROL Silent notification]**.

   ![Guia Geral com Tipo de Notificação: Notificação Geral (Alerta, Som, Medalha) ou Notificação Silenciosa](assets/push_ios_4.png)

   >[!NOTE]
   >
   >O modo **Push silencioso** permite que uma notificação &quot;silenciosa&quot; seja enviada a um aplicativo móvel. O usuário não está ciente da chegada da notificação. Ele é transferido diretamente para o aplicativo.

1. No campo **[!UICONTROL Title]**, insira o rótulo do título que deve aparecer na lista de notificações disponível no centro de notificações.

   Este campo permite a definição do valor do parâmetro **title** do conteúdo de notificação do iOS.

1. Você pode adicionar um **[!UICONTROL Subtitle]**, valor do parâmetro **subtitle** da carga de notificação do iOS.

1. Insira o conteúdo da mensagem na seção **[!UICONTROL Message content]** do assistente.

1. Na guia **[!UICONTROL Sound and Badge]**, é possível editar as seguintes opções:

   * **[!UICONTROL Clean Badge]**: habilite esta opção para atualizar o valor do selo.

   * **[!UICONTROL Value]**: defina um número que será usado para exibir o número de novas informações não lidas diretamente no ícone do aplicativo.

   * **[!UICONTROL Critical alert mode]**: habilite esta opção para adicionar som à sua notificação mesmo se o telefone do usuário estiver configurado no modo de foco ou se o iPhone estiver sem áudio.

   * **[!UICONTROL Name]**: selecione o som a ser reproduzido pelo terminal móvel quando a notificação for recebida.

   * **[!UICONTROL Volume]**: volume do som, de 0 a 100.

     >[!NOTE]
     > 
     >Os sons devem ser incluídos no aplicativo e definidos quando o serviço for criado.
     >

   ![Guia Som e Medalha com valor de Medalha, Medalha Limpa, Modo de Alerta Crítico e configurações de Nome de som](assets/push_ios_5.png)

1. Na guia **[!UICONTROL Application variables]**, suas **[!UICONTROL Application variables]** são adicionadas automaticamente. Elas permitem definir o comportamento da notificação: por exemplo, é possível configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

1. Na guia **[!UICONTROL Advanced]**, é possível editar as seguintes opções gerais:

   * **[!UICONTROL Mutable content]**: habilite essa opção para permitir que o aplicativo móvel baixe conteúdo de mídia.

   * **[!UICONTROL Thread-id]**: identificador usado para agrupar notificações relacionadas.

   * **[!UICONTROL Category]**: nome da ID da categoria que exibirá botões de ação. Essas notificações fornecem ao usuário uma maneira mais rápida de realizar tarefas diferentes em resposta a uma notificação sem abrir o aplicativo ou navegar até ele.

   ![Guia Avançado com campos Conteúdo mutável, Thread-id e Categoria realçados](assets/push_ios_6.png)

1. Para notificações sensíveis ao tempo, é possível especificar as seguintes opções:

   * **[!UICONTROL Target content ID]**: identificador usado para definir qual janela de aplicativo será apresentada quando a notificação for aberta.

   * **[!UICONTROL Launch image]**: nome do arquivo de imagem que será exibido na inicialização. Se o usuário optar por iniciar seu aplicativo, a imagem selecionada será exibida em vez da tela de inicialização do aplicativo.

   * **[!UICONTROL Interruption level]**:

     * **[!UICONTROL Active]**: selecionado por padrão; o sistema apresenta a notificação imediatamente, ativa a tela e pode reproduzir um som. As notificações não interrompem os modos de foco.

     * **[!UICONTROL Passive]**: o sistema adiciona a notificação à lista de notificações sem ativar a tela ou reproduzir um som. As notificações não interrompem os modos de foco.

     * **[!UICONTROL Time sensitive]** O sistema apresenta a notificação imediatamente, ativa a tela, pode reproduzir um som e interrompe os modos de foco. Esse nível não requer uma permissão especial da Apple.

     * **[!UICONTROL Critical]** O sistema apresenta a notificação imediatamente, ativa a tela e ignora os modos de foco e a opção de mudo. Observe que esse nível requer uma permissão especial da Apple.

   * **[!UICONTROL Relevance score]**: defina uma pontuação de relevância de 0 a 100. O sistema usa essa opção para classificar as notificações no resumo de notificações.

   ![Guia Avançado com ID de Conteúdo do Target, imagem de Inicialização, nível de Interrupção e pontuação de Relevância preenchida](assets/push_ios_7.png)

1. Quando a notificação estiver configurada, clique na guia **[!UICONTROL Preview]** para visualizar a notificação.

   ![Guia Visualização mostrando o título e a mensagem da notificação por push do iOS em um modelo de telefone](assets/push-ios-preview.png)


>[!TAB Android]

Para enviar notificações em dispositivos Android, siga estas etapas:

1. Selecione o modelo de entrega **[!UICONTROL Deliver on Android (android)]**.

   ![Lista de modelos de entrega com Deliver on Android (android) selecionado antes de clicar em Continuar](assets/push-template-android.png)

   >[!NOTE]
   > 
   >Com as APIs do FCM mais recentes (HTTP v1), você deve atualizar os **modelos de entrega** para as notificações por push do Android a fim de aumentar o número de mensagens em lote. Para fazer isso, navegue até as propriedades do modelo de entrega do Android e, na guia **Entrega**, defina a [Quantidade do lote de mensagens](../../v8/send/configure-and-send.md#delivery-batch-quantity) como **256**. Aplique essa alteração a todos os templates de delivery usados para seus deliveries do Android e a todos os deliveries existentes do Android.


1. Para definir o target da notificação, clique no link **[!UICONTROL To]** e, em seguida, clique em **[!UICONTROL Add]**.

   ![Caixa de diálogo de destino do Select com mapeamento de aplicativos do assinante e o botão Adicionar para entrega do Android](assets/push-android-select-target.png)

1. Selecione **[!UICONTROL Subscribers of an Android mobile application]**, escolha o serviço relevante para seu aplicativo móvel (Neotrips, neste caso) e selecione a versão Android do aplicativo.

   ![Etapa de Tipo de Destino com Assinantes de um aplicativo Android para dispositivos móveis selecionada](assets/push-android-subscribers.png)

1. Em seguida, insira o conteúdo da notificação.

   ![Guia Conteúdo de entrega do Android com opções de Tipo de Mensagem, texto de mensagem e tabela Variáveis de aplicativo](assets/push-android-content.png)

1. Clique no ícone **[!UICONTROL Insert emoticon]** para inserir emoticons à notificação via push.

1. No campo **[!UICONTROL Application variables]**, insira o valor de cada variável. Por exemplo, você pode configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

1. Quando a notificação estiver configurada, clique na guia **[!UICONTROL Preview]** para visualizar a notificação.

   <!--![](assets/push-android-preview.png)-->

>[!ENDTABS]


## Testar, enviar e monitorar as notificações por push {#push-test}

Para enviar uma prova e o delivery final, use o mesmo processo dos outros deliveries.

Saiba como validar uma entrega no [Pré-visualizar e testar seu email](preview-and-proof.md).

Saiba como confirmar e enviar o delivery no [Enviar e monitorar seus emails](send.md)

Após enviar as mensagens, você pode monitorar e rastrear suas entregas. Saiba mais sobre os motivos de falha na entrega de notificação por push em [Tipos de erro de notificações por push](delivery-failures.md#push-error-types).

