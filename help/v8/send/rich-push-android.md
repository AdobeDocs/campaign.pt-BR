---
audience: end-user
title: Criar uma entrega de push avançada para Android
description: Saiba como criar um delivery de notificação por push avançado com o Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 42e3623b-b401-4fcc-80a7-ea38347fddc6
TQID: 'https://experienceleague.adobe.com/yZINVQNRrdNsPn3LZAoHK2STIsDDOMFH1AWKQ1eRKUw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '2521'
ht-degree: 8%
---
# Criar uma entrega de push avançada para Android {#rich-push}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir conteúdo de push avançado do Android com modelos como Carrossel, Caixa de entrada e Timer, além de definir opções de Notificação e opções adicionais de HTTPv1 para personalizar ainda mais sua notificação de push.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Antes de criar uma Notificação por push avançada, primeiro é necessário configurar o conector V2. Consulte [esta página](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application-android#configuring-external-account-android) para obter o procedimento detalhado.

Com o Firebase Cloud Messaging, você pode escolher entre dois tipos de mensagens:

* O **[!UICONTROL Data message]** é manipulado pelo aplicativo cliente. Essas mensagens são enviadas diretamente para o aplicativo móvel, que gera e exibe uma notificação do Android no dispositivo. As mensagens de dados contêm somente as variáveis personalizadas do aplicativo.

* O **[!UICONTROL Notification message]**, manipulado automaticamente pelo FCM SDK. O FCM exibe automaticamente a mensagem nos dispositivos dos usuários em nome do aplicativo do cliente. As mensagens de notificação contêm um conjunto predefinido de parâmetros e opções, mas ainda podem ser personalizadas com variáveis de aplicativo personalizadas.

Se a barra de rolagem estiver desabilitada na interface, acesse **[!UICONTROL Administration]** `>` **[!UICONTROL Platform]** `>` **[!UICONTROL Options]** e defina a opção **[!UICONTROL XtkUseScrollBar]** como 1.

## Definir o conteúdo de uma notificação do Android {#push-message}

Depois que o delivery de push é criado, é possível definir seu conteúdo usando um dos seguintes templates:

* **Padrão** permite enviar notificações com um ícone simples e uma imagem que o acompanha.

* **Básico** pode incluir texto, imagens e botões em suas notificações.

* O **Carrossel** permite enviar notificações com texto e várias imagens pelas quais os usuários podem passar.

* **Botões de ícone** permitem enviar notificações com um ícone e uma imagem correspondente.

* A **caixa de entrada** reúne os comentários e as entradas de usuário diretamente por meio da notificação.

* O **Catálogo de produtos** exibe uma variedade de imagens de produtos.

* **A classificação de produto** permite que os usuários forneçam comentários e classifiquem os produtos.

* **Timer** inclui um timer de contagem regressiva ativo em suas notificações.

* O **Painel sem Formatação** usa a superfície de plano de fundo inteira para uma imagem, com o texto sobreposto perfeitamente.

Navegue pelas guias abaixo para saber mais sobre como personalizar esses modelos.

>[!BEGINTABS]

>[!TAB Padrão]

1. No menu suspenso **[!UICONTROL Notification type]**, selecione **[!UICONTROL Default]**.

   ![Lista de Tipos de Notificação com o Padrão selecionado na guia Conteúdo do Android](assets/rich_push_default.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]** e **[!UICONTROL Message]**.

   ![Notificação padrão com campos de Título e Mensagem preenchidos em uma oferta de código promocional](assets/rich_push_default_2.png)

1. Use campos de personalização dinâmicos para definir conteúdo, personalizar dados e adicionar conteúdo dinâmico. [Saiba mais](../send/personalize.md)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação padrão](assets/rich_push_default_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Básico]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Basic]**.

   ![Lista de Tipos de Notificação com Básico selecionado na guia Conteúdo do Android](assets/rich_push_basic.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação básica com os campos Título, Mensagem e Mensagem Expandida preenchidos](assets/rich_push_basic_2.png)

1. Use campos de personalização dinâmicos para definir conteúdo, personalizar dados e adicionar conteúdo dinâmico. [Saiba mais](../send/personalize.md)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. Adicione um **[!UICONTROL Remind later button]**, se necessário. Digite sua **[!UICONTROL Reminder Text]** e **Data** nos campos correspondentes.

   O campo **[!UICONTROL Reminder Date]** espera um valor que representa uma época em segundos.

1. Clique em **[!UICONTROL Add button]** e preencha os seguintes campos:

   * **[!UICONTROL Label]**: Texto exibido no botão.
   * **[!UICONTROL Link URI]**: especifique o URI a ser executado ao clicar no botão.

   Você tem a opção de incluir até três botões na sua notificação por push. Se você optar por **[!UICONTROL Remind later button]**, poderá incluir apenas um máximo de dois botões.

1. Select o **[!UICONTROL Link type]** da URL vinculada do seu botão:

   * **[!UICONTROL Web URL]**: as URLs da Web direcionam os usuários para o conteúdo online. Ao clicar em, eles solicitam que o navegador da Web padrão do dispositivo abra e navegue até o URL designado.

   * **[!UICONTROL Deeplink]**: deep links são URLs que direcionam os usuários para seções específicas em um aplicativo, mesmo que ele esteja fechado. Quando clicada, uma caixa de diálogo pode ser exibida, permitindo que os usuários escolham entre vários aplicativos capazes de manipular o link.

   * **[!UICONTROL Open App]**: as URLs de aplicativos abertos permitem que você se conecte diretamente ao conteúdo em um aplicativo. Ela permite que o aplicativo se estabeleça como o manipulador padrão para um tipo específico de link, ignorando a caixa de diálogo de desambiguação.

   Para obter mais informações sobre como lidar com Links de aplicativos da Android, consulte a [documentação de Desenvolvedores da Android](https://developer.android.com/training/app-links).

   ![Tabela de botões de notificação básica com um botão de URL da Web rotulado Comprar agora! e Lembrar campos preenchidos posteriormente](assets/rich_push_basic_3.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação básica](assets/rich_push_basic_4.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Carrossel]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Carousel]**.

   ![Lista de Tipos de Notificação com Carrossel selecionado na guia Conteúdo do Android](assets/rich_push_carousel.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação do carrossel com campos Título, Mensagem e Mensagem expandida preenchidos](assets/rich_push_carousel_1.png)

1. Use o Editor de expressão para definir o conteúdo, personalizar os dados e adicionar conteúdo dinâmico. [Saiba mais](../send/personalize.md)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. Escolha como o **[!UICONTROL Carousel]** é operado:

   * **[!UICONTROL Auto]**: percorre automaticamente imagens como slides, fazendo a transição em intervalos predefinidos.
   * **[!UICONTROL Manual]**: permite que os usuários deslizem manualmente entre slides para navegar pelas imagens.

1. No menu suspenso **[!UICONTROL Layout]**, selecione a opção **[!UICONTROL Filmstrip]** para incluir visualizações das imagens anteriores e seguintes ao lado do slide principal.

1. Clique em **[!UICONTROL Add image]** e insira a URL da imagem, a URL do Texto e da Ação.

   Certifique-se de incluir no mínimo três imagens e no máximo cinco imagens.

   ![Opções de carrossel definidas como Manual com o layout Filmstrip e três imagens com URIs de ação na tabela Imagens](assets/rich_push_carousel_2.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação do Carrossel](assets/rich_push_carousel_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Botões de ícone]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Icon buttons]**.

   ![Lista de Tipos de Notificação com botões de Ícone selecionados na guia Conteúdo do Android](assets/rich_push_icon.png)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para o seu **[!UICONTROL Background]**.

   ![Notificação de botões de ícone com um valor hexadecimal inserido na Cor do Plano de Fundo](assets/rich_push_icon_2.png)

1. Forneça a URL para o **[!UICONTROL Cancel button image]**.

1. Em **[!UICONTROL Icon image buttons]**, clique em **[!UICONTROL Add image]**. Em seguida, insira o **URL da imagem**, **Tipo de link** e **URI do link**.

   Certifique-se de incluir um mínimo de três imagens e um máximo de cinco botões.

   ![Cancelar a URL da Imagem do Botão e a tabela de Botões da Imagem do Ícone com três botões da URL da Web](assets/rich_push_icon_3.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação de botões de ícone](assets/rich_push_icon_5.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Caixa de entrada]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Input box]**.

   ![Lista Tipo de Notificação com a caixa Entrada selecionada na guia Conteúdo do Android](assets/rich_push_input.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação da caixa de entrada com campos Título, Mensagem e Mensagem Expandida preenchidos](assets/rich_push_input_2.png)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimal para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. No menu **[!UICONTROL Input box options]**, preencha as seguintes opções:

   * **[!UICONTROL Input receiver name]**: insira o nome ou identificador do receptor da entrada.
   * **[!UICONTROL Input text]**: Digite o texto para a **Caixa de entrada**.
   * **[!UICONTROL Feedback text]**: insira o texto a ser exibido após uma resposta.
   * **[!UICONTROL Feedback image]**: Adicionar a URL para a imagem exibida após uma resposta.

   ![Opções da caixa de entrada: Nome do Destinatário de Entrada, Texto de Entrada, Texto de Comentários e Imagem de Comentários preenchidos](assets/rich_push_input_3.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação da caixa de Entrada](assets/rich_push_input_4.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Catálogo de Produtos]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Product catalog]**.

   ![Lista de Tipos de Notificação com Catálogo de Produtos selecionado na guia Conteúdo do Android](assets/rich_push_catalog.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação do catálogo de produtos com campos Título e Mensagem preenchidos](assets/rich_push_catalog_2.png)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. No menu **[!UICONTROL Product catalog options]**, preencha as seguintes opções:

   * **[!UICONTROL Action button text]**: Texto exibido no botão.
   * **[!UICONTROL Action button text color]**: Cor do texto do botão de Ação.
   * **[!UICONTROL Action button color]**: Cor do botão de Ação.
   * **[!UICONTROL Action button URI]**: especifique o URI a ser executado ao clicar no botão.
   * **[!UICONTROL Display type]**: escolha entre exibição vertical ou horizontal.

   ![Opções do Catálogo de Produtos: Texto do Botão de Ação, Cor do Botão de Ação, URI do Botão de Ação e Tipo de Exibição](assets/rich_push_catalog_3.png)

1. No menu **[!UICONTROL Product catalog items]**, clique em **[!UICONTROL Add]** e insira os seguintes detalhes para cada item:

   * **[!UICONTROL Title]**
   * **[!UICONTROL Description]**
   * **[!UICONTROL Image URL]**
   * **[!UICONTROL Price]**
   * **[!UICONTROL URI]**

   Certifique-se de incluir no máximo três itens.

   ![Tabela Itens do Catálogo de Produtos com três itens mostrando o Título, a Imagem, o Preço e o URI](assets/rich_push_catalog_4.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Classificação do produto]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Product rating]**.

   ![Lista de Tipos de Notificação com Classificação de produto selecionada na guia Conteúdo do Android](assets/rich_push_rating.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação de classificação de produto com campos de Título e Mensagem preenchidos](assets/rich_push_rating_2.png)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. No menu **[!UICONTROL Product rating options]**, insira as URLs de **[!UICONTROL Rating icon in unselected state]** e **[!UICONTROL Rating icon in selected state]**.

   ![Opções de classificação de produto com URLs de imagem para o ícone Classificação no estado não selecionado e no estado selecionado](assets/rich_push_rating_3.png)

1. No menu **[!UICONTROL Product rating items]**, clique em **[!UICONTROL Add]**, insira **[!UICONTROL Link URI]** e escolha **[!UICONTROL Link type]**.

   * **[!UICONTROL Web URL]**: as URLs da Web direcionam os usuários para o conteúdo online. Ao clicar em, eles solicitam que o navegador da Web padrão do dispositivo abra e navegue até o URL designado.

   * **[!UICONTROL Deeplink]**: deep links são URLs que direcionam os usuários para seções específicas em um aplicativo, mesmo que ele esteja fechado. Quando clicada, uma caixa de diálogo pode ser exibida, permitindo que os usuários escolham entre vários aplicativos capazes de manipular o link.

   * **[!UICONTROL Open App]**: as URLs de aplicativos abertos permitem que você se conecte diretamente ao conteúdo em um aplicativo. Ela permite que o aplicativo se estabeleça como o manipulador padrão para um tipo específico de link, ignorando a caixa de diálogo de desambiguação.

   * **[!UICONTROL Dismiss]**: Nenhuma URL está associada ao botão; clicar simplesmente fecha a caixa de diálogo ou interface.

   Certifique-se de incluir no mínimo três valores e no máximo cinco valores.

   ![Tabela de Itens de Classificação de Produto com três entradas de URI de Link do tipo URL da Web](assets/rich_push_rating_4.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

   ![Opções de notificação e opções adicionais de HTTPv1 preenchidas para uma notificação do Carrossel](assets/rich_push_carousel_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Temporizador]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Timer]**.

   ![Lista de Tipos de Notificação com Timer selecionado na guia Conteúdo do Android](assets/rich_push_timer.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação de timer com campos Título e Mensagem preenchidos, além dos campos de mensagem Alternativa](assets/rich_push_timer_2.png)

1. Insira o texto a ser exibido depois que o timer expirar nos campos **[!UICONTROL Alternate title]**, **[!UICONTROL Alternate message]** e **[!UICONTROL Alternate expanded message]**.

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para seus **[!UICONTROL Title]**, **[!UICONTROL Message]**, **[!UICONTROL Background]** e **[!UICONTROL Timer]**.

   ![Opções de cor de notificação do timer: Cor do Título, Cor da Mensagem, Cor do Plano de Fundo e Cor do Timer](assets/rich_push_timer_3.png)

1. Defina o **[!UICONTROL Timer duration]** em segundos ou o **[!UICONTROL Timer end timestamp]** com um carimbo de data/hora de época específico e adicione a URL **[!UICONTROL Alternate image]** que será exibida após a expiração do cronômetro.

   ![Opções de Timer com Duração de Timer definida como 3600 e uma URL de Imagem Alternativa](assets/rich_push_timer_4.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Sem painel]

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Zero bezel]**.

   ![Lista de Tipos de Notificação com Painel Zero selecionado na guia Conteúdo do Android](assets/rich_push_bezel.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Nenhuma notificação do painel frontal com campos Título e Mensagem preenchidos](assets/rich_push_zero_2.png)

1. No menu **[!UICONTROL Color options]**, insira os códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. No menu **[!UICONTROL Zero bezel options]**, adicione a URL da imagem no campo **[!UICONTROL Collapsed notification style]**.

   ![Nenhuma opção de painel com uma URL de imagem no estilo de notificação Recolhido](assets/rich_push_zero_3.png)

1. Para personalizar ainda mais sua notificação por push, configure o **[!UICONTROL Notification options]** e o **[!UICONTROL HTTPv1 additional options]** de sua notificação por push. [Saiba mais](#push-advanced)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!ENDTABS]

## Configurações avançadas de notificações por push {#push-advanced}

### Opções de notificação {#notification-options}

| Parâmetro | Descrição |
|---------|---------|
| **[!UICONTROL Channel ID]** | Defina a ID do canal da sua notificação. O aplicativo deve criar um canal com essa ID de canal antes que qualquer notificação com essa ID de canal seja recebida. |
| **[!UICONTROL Icon]** | Defina o ícone da notificação que será exibido em seus dispositivos de perfis. |
| **[!UICONTROL Sound]** | Defina o som que será reproduzido quando o dispositivo receber sua notificação. |
| **[!UICONTROL Tag]** | Defina um identificador usado para substituir notificações existentes na gaveta de notificações. Isso ajuda a evitar o acúmulo de várias notificações e garante que somente a notificação relevante mais recente seja exibida. |
| **[!UICONTROL Color]** | Defina a cor do ícone da sua notificação com código de cor hexadecimal. |
| **[!UICONTROL Click action]** | Defina a ação associada a um clique do usuário em sua notificação. |
| **[!UICONTROL Notification background color]** | Defina a cor do plano de fundo da Notificação com os códigos de cor hexadecimal. |
| **[!UICONTROL Link type]** | <ul><li>URL da Web: os URLs da Web direcionam os usuários para conteúdo online. Ao clicar em, eles solicitam que o navegador da Web padrão do dispositivo abra e navegue até o URL designado.</li><li>Deeplink: deep links são URLs que orientam os usuários para seções específicas em um aplicativo, mesmo que ele esteja fechado. Quando clicada, uma caixa de diálogo pode ser exibida, permitindo que os usuários escolham entre vários aplicativos capazes de manipular o link.</li><li> Abrir aplicativo: as URLs abertas do aplicativo permitem que você se conecte diretamente ao conteúdo em um aplicativo. Ela permite que o aplicativo se estabeleça como o manipulador padrão para um tipo específico de link, ignorando a caixa de diálogo de desambiguação.</li></ul> |

### Opções adicionais do HTTPv1 {#additional-options}

| Parâmetro | Descrição |
|---------|---------|
| **[!UICONTROL Ticker]** | Defina o texto do ticker da sua notificação. Disponível somente para dispositivos definidos como Android 5.0 Lollipop. |
| **[!UICONTROL Sticky]** | Quando ativada, a notificação permanece visível mesmo depois que o usuário clica nela. <br>Se desativada, a notificação é automaticamente descartada quando o usuário interage com ela. O comportamento fixo permite que notificações importantes persistam na tela por períodos mais longos. |
| **[!UICONTROL Image]** | Defina o URL da imagem que será exibido na sua notificação. |
| **[!UICONTROL Notification Priority]** | Defina o nível de prioridade da sua notificação, que pode ser padrão, mínimo, baixo ou alto. O nível de prioridade determina a importância e a urgência da notificação, influenciando como ela é exibida e se pode ignorar determinadas configurações do sistema. Para obter mais informações, consulte a [documentação do FCM](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages#notificationpriority). |
| **[!UICONTROL Notification Count]** | Defina o número de novas informações não lidas a serem exibidas diretamente no ícone do aplicativo. Isso permite que o usuário veja rapidamente o número de notificações pendentes. |
| **[!UICONTROL Visibility]** | Defina o nível de visibilidade de sua notificação, que pode ser público, privado ou secreto. O nível de visibilidade determina quanto do conteúdo da notificação é exibido na tela de bloqueio e em outras áreas confidenciais. Para obter mais informações, consulte a [documentação do FCM](https://firebase.google.com/docs/reference/fcm/rest/v1/projects.messages#visibility). |
| **[!UICONTROL Application variables]** | Permite definir o comportamento da notificação. Essas variáveis são totalmente personalizáveis e incluídas com parte do conteúdo da mensagem enviada para o dispositivo móvel. |
