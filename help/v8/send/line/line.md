---
title: Enviar mensagens LINE diretas com o Adobe Campaign
description: Introdução a mensagens LINE
feature: Line App
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 4de3b2c2-7eb7-4fd9-9350-64a6e9e2b7f8
TQID: 'https://experienceleague.adobe.com/urm8-2koO46hRe8XeCDoKYVU-WDqxM7tq0TwqDC8Sc0'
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
  - id: d9d413df-4e9e-4906-bbbc-28c06c2ccf59
    internal-label: LINE App
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1613'
ht-degree: 64%
---
# Criar entregas LINE

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a configurar o canal LINE, criar uma entrega, definir o tipo de conteúdo e acessar relatórios para enviar mensagens LINE e medir a eficácia da sua entrega.

>[!ENDSHADEBOX]

O LINE é um aplicativo para mensagens instantâneas, chamadas de voz e vídeo gratuitas, disponível em todos os dispositivos móveis e para PC. Você pode usar o Adobe Campaign para enviar mensagens LINE.

O [!DNL LINE] também pode ser combinado com o módulo de mensagem transacional para enviar mensagens em tempo real no aplicativo [!DNL LINE] instalado nos dispositivos móveis do consumidor. Para obter mais informações, consulte esta [página](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/transactional-messaging-architecture#transactional-messaging-and-line) na documentação do Campaign Classic v7.

![Conversação com o aplicativo LINE mostrando uma mensagem de texto recebida de uma conta de loja](assets/line_message.png)

As etapas para usar o canal [!DNL LINE] são:

1. [Configurar o canal LINE](#setting-up-line-channel)
1. [Criar uma entrega](#creating-the-delivery)
1. [Configurar o tipo de conteúdo](#defining-the-content)
1. [Monitoramento da entrega (rastreamento, quarentena, relatórios etc.)](#accessing-reports)

## Configurar o canal LINE {#setting-up-line-channel}

Antes de criar uma conta [!DNL LINE] e uma conta externa, o pacote LINE precisa ser instalado em sua instância. Entre em contato com seu representante da Adobe.

Primeiro, é necessário criar uma conta [!DNL LINE] para depois vinculá-la ao Adobe Campaign. Em seguida, é possível enviar mensagens [!DNL LINE] aos usuários que adicionaram a conta [!DNL LINE] em seus aplicativos para dispositivos móveis. As contas externas e a conta do [!DNL LINE] podem ser gerenciadas somente pelo administrador funcional da plataforma.

Para criar e configurar uma conta [!DNL LINE], consulte a [documentação de desenvolvedores do LINE](https://developers.line.me/).

### Criar e configurar o serviço LINE {#configure-line-service}

Para criar o serviço [!DNL LINE]:

1. Na página inicial do Adobe Campaign Classic, selecione a guia **[!UICONTROL Profiles and Targets]**.

1. No menu à esquerda, selecione **[!UICONTROL Services and Subscriptions]** e clique em **[!UICONTROL Create]**.

   ![Lista de Serviços e Assinaturas com o botão Criar realçado](assets/line_service_1.png)

1. Adicione um **[!UICONTROL Label]** e **[!UICONTROL Internal name]** ao novo serviço.

1. Selecione **[!UICONTROL LINE]** na lista suspensa **[!UICONTROL Type]**.

   ![Caixa de diálogo de criação de serviço com LINE selecionada no menu suspenso Tipo](assets/line_service_2.png)

1. Clique em **[!UICONTROL Save]**.

Para obter mais informações sobre assinaturas e serviços, consulte [Gerenciamento de assinaturas](../../start/subscriptions.md).

### Configurar conta externa LINE {#configure-line-external}

Depois de criar o serviço [!DNL LINE], é necessário configurar a conta externa [!DNL LINE] no Adobe Campaign:

1. Na estrutura da árvore **[!UICONTROL Administration]** > **[!UICONTROL Platform]**, clique na guia **[!UICONTROL External Accounts]**.

1. Selecione a conta externa do **[!UICONTROL LINE V2 routing]** incorporada.

   ![Lista de Contas Externas com a conta de roteamento LINE V2 interna selecionada](assets/line_config.png)

1. Clique na guia **[!UICONTROL LINE]** da conta externa para começar a configurá-la. Preencha os seguintes campos:

   ![Guia LINE da conta externa com ID de canal, chave secreta, token de acesso e campos de serviço de assinatura LINE](assets/line_config_2.png)

   * **[!UICONTROL Channel Alias]**: é fornecido por meio da conta [!DNL LINE] na guia **[!UICONTROL Channels]** > **[!UICONTROL Technical configuration]**.
   * **[!UICONTROL Channel ID]**: é fornecido por meio da conta [!DNL LINE] na guia **[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]**.
   * **[!UICONTROL Channel secret key]**: é fornecido por meio da conta [!DNL LINE] na guia **[!UICONTROL Channels]** > **[!UICONTROL Basic Information panel]**.
   * **[!UICONTROL Access token]**: é fornecido por meio da conta [!DNL LINE] no portal do desenvolvedor ou clicando no botão **[!UICONTROL Get access token]**.
   * **[!UICONTROL Access token expiration date]**: permite especificar a data de expiração do token de acesso.
   * **[!UICONTROL LINE subscription service]**: permite especificar os serviços aos quais os usuários serão inscritos.

1. Quando a configuração estiver concluída, clique em **[!UICONTROL Save]**.

1. No **[!UICONTROL Explorer]**, selecione **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL LINE workflows]** para verificar se os fluxos de trabalho **[!UICONTROL LINE V2 access token update (updateLineAccessToken)]** e **[!UICONTROL Delete blocked LINE users (deleteBlockedLineUsers)]** foram iniciados.

O [!DNL LINE] agora está configurado no Adobe Campaign. Você pode começar a criar e enviar entregas LINE aos assinantes.

## Criar entrega LINE {#creating-the-delivery}

>[!NOTE]
>
>Ao enviar uma entrega [!DNL LINE] a um novo destinatário pela primeira vez, você deve adicionar a mensagem oficial do LINE sobre os termos de uso e consentimento em relação a entregas. A mensagem oficial está disponível no [link a seguir](https://terms.line.me/OA_privacy/).

Para criar uma entrega [!DNL LINE], é necessário seguir estas etapas:

1. Na guia **[!UICONTROL Campaigns]** selecione **[!UICONTROL Deliveries]** e clique no botão **[!UICONTROL Create]**.

   ![Lista de entregas na guia Campanhas com o botão Criar realçado](assets/line_message_07.png)

1. Selecione o modelo de entrega **[!UICONTROL LINE V2 delivery]**.

   ![Caixa de diálogo de nova entrega com o modelo de entrega LINE V2 selecionado](assets/line_message_01.png)

1. Identifique a entrega com um **[!UICONTROL Label]**, **[!UICONTROL Delivery code]** e **[!UICONTROL Description]**. Para obter mais informações, consulte [Criar o delivery](../../start/create-message.md#create-the-delivery).

1. Clique em **[!UICONTROL Continue]** para criar a entrega de

1. No editor de entrega, selecione **[!UICONTROL To]** para direcionar os destinatários da entrega [!DNL LINE]. O direcionamento foi realizado em **[!UICONTROL Visitor subscriptions (nms:visitorSub)]**.

   Para obter mais informações, consulte [Trabalhar com mapeamentos de destino](../../audiences/target-mappings.md).

   ![Entrega LINE V2 com o link Para realçado e uma lista LINE Message vazia](assets/line_message_08.png)

1. Clique em **[!UICONTROL Add]** para selecionar **[!UICONTROL Delivery target population]**.

   ![Caixa de diálogo de destino do Select, guia Destino principal, com o botão Adicionar para a população do destino de entrega](assets/line_message_09.png)

1. Escolha se deseja direcionar assinantes [!DNL LINE] diretamente ou se deseja direcionar usuários dependendo da subscrição [!DNL LINE] e clique em **[!UICONTROL Next]**. Neste exemplo, selecionamos **[!UICONTROL By LINE V2 subscription]**.

1. Selecione **[!UICONTROL Line-V2]** no menu suspenso **[!UICONTROL Folder]** e depois escolha o serviço [!DNL LINE]. Clique em **[!UICONTROL Finish]** e em **[!UICONTROL Ok]** para começar a personalizar a entrega.

   ![Caixa de diálogo do elemento de destino com a pasta LINE-V2 e o serviço LINESVC selecionado](assets/line_message_10.png)

1. No editor de entrega, clique em **[!UICONTROL Add]** para adicionar uma ou várias mensagens e selecione a **[!UICONTROL Content type]**.

   Para obter mais informações sobre os diferentes **[!UICONTROL Content type]** disponíveis, consulte [Definir o tipo de conteúdo](#defining-the-content).

   ![Entrega LINE V2 direcionada aos assinantes de serviço com o botão Adicionar realçado na seção Mensagem LINE](assets/line_message_11.png)

1. Quando a entrega é criada e configurada corretamente, é possível enviá-lo para o target definido anteriormente.

   Para obter mais informações sobre o envio de uma entrega, consulte [Enviar mensagens](../configure-and-send.md).

1. Após enviar a mensagem, acesse o relatório para medir a eficiência da entrega.

   Para obter mais informações sobre relatórios [!DNL LINE], consulte [Acessar relatórios](#accessing-reports).

## Definir o tipo de conteúdo {#defining-the-content}

Para definir o conteúdo de uma entrega [!DNL LINE], primeiro adicione um tipo de mensagem à entrega. Cada entrega [!DNL LINE] pode conter até 5 mensagens.

É possível escolher entre dois tipos de mensagem:

* [Mensagem de texto.](#configuring-a-text-message-delivery)
* [Imagem e link.](#configuring-an-image-and-link-delivery)
* [Mensagem de vídeo](#configuring-a-video-message-delivery)

### Configuração de uma entrega de mensagem de texto {#configuring-a-text-message-delivery}

>[!NOTE]
>
>A sintaxe `<%@ include option='NmsServer_URL' %>/webApp/APP3?id=<%=escapeUrl(cryptString(visitor.id))%>` permite incluir um link para um aplicativo web em uma mensagem LINE.

Uma entrega **[!UICONTROL Text message]** [!DNL LINE] é uma mensagem enviada aos recipients em forma de texto.

![Editor de mensagens do LINE com tipo de mensagem de texto e um texto promocional de três parágrafos na guia Conteúdo](assets/line_message_02.png)

A configuração desse tipo de mensagem é semelhante à configuração do **[!UICONTROL Text]** em um email. Para obter mais informações, consulte esta [página](../defining-the-email-content.md#message-content).

### Configuração de uma entrega de imagem e link {#configuring-an-image-and-link-delivery}

Uma entrega **[!UICONTROL Image and link]**&#x200B;[!DNL LINE] é uma mensagem enviada aos recipients no formato de uma imagem que pode conter um ou vários URLs.

É possível usar:

* uma **[!UICONTROL Personalized image]**,

  >[!NOTE]
  >
  >É possível usar a variável **%SIZE%** para otimizar a exibição da imagem de acordo com o tamanho da tela do dispositivo móvel do destinatário.

  ![Mensagem de imagem e link com imagem personalizada selecionada, URL da imagem e campos de texto alternativo realçados](assets/line_message_04.png)

* um **[!UICONTROL Image URL]** por tamanho de tela do dispositivo,

  ![Mensagem de imagem e link com a opção Definir imagens por tamanho de tela do dispositivo selecionada e quatro campos de URL de imagem por resolução](assets/line_message_03.png)

  A opção **[!UICONTROL Define images per device screen size]** permite usar diferentes resoluções de imagem para otimizar a visibilidade da entrega em dispositivos móveis. Somente imagens com altura e largura são suportadas.

  As imagens podem ser definidas de acordo com o tamanho da tela:

  * 1040px
  * 700px
  * 460px
  * 300px
  * 240px

  >[!CAUTION]
  >
  >O tamanho 1040x1040 px é obrigatório para cada imagem LINE com link.

  Depois, é preciso adicionar um texto alternativo que será exibido no dispositivo móvel do destinatário.

* e **[!UICONTROL Links]**.

  A seção **[!UICONTROL Links]** permite escolher entre diferentes layouts que dividirão a imagem em várias regiões clicáveis. Depois, é possível atribuir um **[!UICONTROL Link URL]** dedicado a cada uma delas.

  ![Seção Links com um layout de três regiões selecionado e um campo URL do Link para cada uma das regiões A, B e C](assets/line_message_05.png)

### Configuração de uma entrega de mensagem de vídeo {#configuring-a-video-message-delivery}

Uma entrega **[!UICONTROL Video message]** [!DNL LINE] é uma mensagem enviada aos destinatários no formato de vídeo que pode conter uma URL.

O campo **[!UICONTROL Preview Image URL]** permite adicionar o URL de uma imagem de pré-visualização com um limite de 1000 caracteres. JPEG e PNG são compatíveis com um limite de tamanho de arquivo de 1 MB.

O campo **[!UICONTROL Video Image URL]** permite adicionar o URL do arquivo de vídeo com um limite de 1000 caracteres. Somente o formato mp4 é compatível com um limite de tamanho de arquivo de 200 MB.

Observe que vídeos largos ou altos podem ser cortados quando reproduzidos em alguns dispositivos.

![Conteúdo da mensagem de vídeo com campos de URL da Imagem de Visualização e URL da Imagem de Vídeo](assets/line_message_06.png)

## Acesso a relatórios {#accessing-reports}

Após enviar a entrega, você poderá visualizar os [!DNL LINE] relatórios por meio do menu **[!UICONTROL Campaign Management]** > **[!UICONTROL Deliveries]** no **[!UICONTROL Explorer]**.

>[!NOTE]
>
>Os relatórios de rastreamento indicam o índice de click-through. O [!DNL LINE] não leva a taxa de abertura em consideração.

![Resumo da entrega LINE com a guia Relatórios realçada ao lado de Geral](assets/line_reports_01.png)

Para relatórios de serviço [!DNL LINE], acesse o menu **[!UICONTROL Profiles and Targets]** > **[!UICONTROL Services and Subscriptions]** > **[!UICONTROL LINE-V2]** na guia **[!UICONTROL Explorer]**. Em seguida, clique no ícone **[!UICONTROL Reports]** no serviço [!DNL LINE].

Painel de serviços ![LINESVC com a guia Relatórios realçada ao lado de Geral](assets/line_reports.png)

## Exemplo: criar e enviar uma mensagem LINE personalizada {#example--create-and-send-a-personalized-line-message}

Neste exemplo, vamos criar e configurar uma mensagem de texto e uma imagem contendo dados que serão personalizados de acordo com o destinatário.

1. Crie a entrega [!DNL LINE] clicando no botão **[!UICONTROL Create]** na guia **[!UICONTROL Campaign]**.

   ![Lista de entregas na guia Campanhas com o botão Criar realçado](assets/line_usecase.png)

1. Selecione o modelo da entrega **[!UICONTROL LINE V2 delivery]** e dê um nome à entrega.

   ![Caixa de diálogo de nova entrega com o modelo de entrega LINE V2 selecionado no menu suspenso](assets/line_usecase_01.png)

1. Na janela de configuração da entrega, selecione a população do target.

   Para obter mais informações, consulte [Identificação das populações de destino](../../start/create-message.md#target-population).

   ![Entrega com o link Para e a caixa de diálogo de destino do Select mostrando o botão Adicionar para definir a população de destino](assets/line_usecase_02.png)

1. Clique em **[!UICONTROL Add]** para criar a mensagem e selecione o **[!UICONTROL Content type]**.

   Primeiro, devemos criar uma mensagem de texto **[!UICONTROL Text message]**.

   ![Editor de mensagens do LINE com o tipo de mensagem definido como Mensagem de texto e um texto de boas-vindas com um código promocional](assets/line_usecase_03.png)

1. Coloque o cursor onde deseja inserir o texto personalizado, clique no ícone suspenso e selecione **[!UICONTROL Visitor]** > **[!UICONTROL First name]**.

   ![Menu do Personalization com Visitante e Nome selecionado para inserir o nome no texto](assets/line_usecase_05.png)

1. Siga o mesmo procedimento para adicionar uma imagem, selecionando **[!UICONTROL Image and links]** no menu suspenso **[!UICONTROL Message type]**.

   Adicione o **[!UICONTROL Image URL]**.

   ![Imagem e mensagem de link com o tipo de mensagem, URL da imagem e texto alternativo 20% DESATIVADO preenchidos](assets/line_usecase_07.png)

1. Na seção **[!UICONTROL Links]**, selecione o layout que dividirá a imagem em várias regiões clicáveis.

1. Atribua um URL para cada região da imagem.

   ![Mensagem de imagem e link com duas regiões, A e B, cada uma com sua própria URL de link destacada](assets/line_usecase_08.png)

1. Salve a entrega e clique em **[!UICONTROL Send]** para analisar e enviá-la para o target.

   A entrega é enviada para o target.

   ![Mensagem LINE recebida com uma saudação personalizada, texto de código promocional e uma imagem de sapatos com 20% de desconto](assets/line_usecase_06.png)

