---
audience: end-user
title: Criar uma entrega por push avançada para iOS
description: Saiba como criar uma entrega de notificação por push avançada do iOS com o Adobe Campaign Web
feature: Push
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 75a57ddb-558e-4dd2-a684-e63e51545554
TQID: 'https://experienceleague.adobe.com/dsY9ca4rRoixG-P-u6SG4gjfRCcT4xtjST7H7ZEiS70'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1373'
ht-degree: 23%
---
# Criar uma entrega de push avançada para iOS {#rich-push}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir conteúdo de push avançado do iOS com os modelos Padrão, Básico, Carrossel e Timer, além de definir opções avançadas, de som e medalha, para personalizar ainda mais suas notificações por push.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Antes de criar uma Notificação por push avançada, primeiro é necessário configurar o conector V2. Consulte [esta página](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/sending-messages/sending-push-notifications/configure-the-mobile-app/configuring-the-mobile-application) para obter o procedimento detalhado.

## Definir o conteúdo de uma notificação do iOS {#push-message}

Depois que o delivery de push é criado, é possível definir seu conteúdo usando um dos seguintes templates:

* **Padrão** permite enviar notificações com um ícone simples e uma imagem que o acompanha.

* **Básico** pode incluir texto, imagens e botões em suas notificações.

* O **Carrossel** permite enviar notificações com texto e várias imagens pelas quais os usuários podem passar.

Navegue pelas guias abaixo para saber mais sobre como personalizar esses modelos.

>[!BEGINTABS]

>[!TAB Padrão]

1. Escolha **[!UICONTROL General notification (Alert, Sound, Badge)]** como **[!UICONTROL Notification type]**.

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Default]**.

   ![Guia Geral com a lista suspensa Tipo de Notificação Padrão, Básico, Carrossel e Timer](assets/rich_push_ios_default_1.png)

1. No campo **[!UICONTROL Title]**, insira o rótulo do título que deve aparecer na lista de notificações disponível no centro de notificações.

   Este campo permite a definição do valor do parâmetro **title** do conteúdo de notificação do iOS.

1. Opcionalmente, adicione um **[!UICONTROL Subtitle]**, que corresponda ao parâmetro **subtitle** da carga de notificação do iOS.

1. Insira o conteúdo da mensagem na seção **[!UICONTROL Message content]** do assistente.

   ![Guia Geral com Tipo de notificação padrão, título e conteúdo de mensagem preenchido](assets/rich_push_ios_default_2.png)

1. Navegue até a guia **[!UICONTROL Sound and Badge]** para personalizar configurações adicionais, como opções de som e selo, para suas notificações. [Saiba mais](#sound-badge)

   ![Guia Som e Medalha com Limpar Medalha marcada, Modo de Alerta Crítico e configurações de Nome de som](assets/rich_push_ios_default_3.png)

1. Na guia **[!UICONTROL Application variables]**, suas **[!UICONTROL Application variables]** são adicionadas automaticamente. Elas permitem definir o comportamento da notificação: por exemplo, é possível configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

1. Para mais personalizações, explore o **[!UICONTROL Advanced options]** disponível para suas notificações por push. [Saiba mais](#push-advanced)

   ![Guia Avançado com os campos Thread-id, Categoria, ID de Conteúdo de Destino, Imagem de inicialização e Pontuação de relevância](assets/rich_push_ios_default_4.png)

1. Quando a notificação estiver configurada, clique na guia **[!UICONTROL Preview]** para visualizar a notificação.

>[!TAB Básico]

1. Escolha **[!UICONTROL General notification (Alert, Sound, Badge)]** como **[!UICONTROL Notification type]**.

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Basic]**.

   ![Menu suspenso Tipo de Notificação com a opção Básico selecionada, adicionando os campos Título Expandido e Mensagem Expandida](assets/rich_push_ios_basic_1.png)

1. Para redigir a mensagem, digite o texto nos campos **[!UICONTROL Title]**,**[!UICONTROL Expanded message]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação básica com os campos Título, Título Expandido, Mensagem e Mensagem Expandida preenchidos](assets/rich_push_ios_basic_2.png)

1. Opcionalmente, adicione um **[!UICONTROL Subtitle]**, que corresponda ao parâmetro **subtitle** da carga de notificação do iOS.

1. Navegue até a guia **[!UICONTROL Sound and Badge]** para personalizar configurações adicionais, como opções de som e selo, para suas notificações. [Saiba mais](#sound-badge)

1. Na guia **[!UICONTROL Application variables]**, suas **[!UICONTROL Application variables]** são adicionadas automaticamente. Elas permitem definir o comportamento da notificação: por exemplo, é possível configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

1. Para mais personalizações, explore o **[!UICONTROL Advanced options]** disponível para suas notificações por push. [Saiba mais](#push-advanced)

   ![Guia Avançado com os campos Thread-id, Categoria, ID de Conteúdo de Destino, Imagem de inicialização e Pontuação de relevância](assets/rich_push_ios_default_4.png)

1. No menu **[!UICONTROL Color options]**, insira códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

   ![Guia Opções de Cor com os campos Cor do Título, Cor da Mensagem e Cor do Plano de Fundo](assets/rich_push_ios_basic_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Carrossel]

1. Escolha **[!UICONTROL General notification (Alert, Sound, Badge)]** como **[!UICONTROL Notification type]**.

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Carousel]**.

   ![Menu suspenso Tipo de Notificação com Carrossel selecionado, adicionando opções de cor e guias Opções de Carrossel](assets/rich_push_ios_carousel_1.png)

1. Para redigir a mensagem, insira o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Expanded Title]** e **[!UICONTROL Message]**.

   ![Notificação do carrossel com campos Título, Título Expandido e Mensagem preenchidos](assets/rich_push_ios_carousel_2.png)

1. Navegue até a guia **[!UICONTROL Sound and Badge]** para personalizar configurações adicionais, como opções de som e selo, para suas notificações. [Saiba mais](#sound-badge)

1. Na guia **[!UICONTROL Application variables]**, suas **[!UICONTROL Application variables]** são adicionadas automaticamente. Elas permitem definir o comportamento da notificação: por exemplo, é possível configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

   ![Guia Avançado de uma notificação do Carrossel com os campos Thread-id, ID de Conteúdo de Destino e Ação de Clique](assets/rich_push_ios_carousel_4.png)

1. Para mais personalizações, explore o **[!UICONTROL Advanced options]** disponível para suas notificações por push. [Saiba mais](#push-advanced)

1. No menu **[!UICONTROL Color options]**, insira códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

1. Escolha como o **[!UICONTROL Carousel]** opera na guia **[!UICONTROL Carousel options]**:

   * **[!UICONTROL Auto]**: percorre automaticamente imagens como slides, fazendo a transição em intervalos predefinidos.
   * **[!UICONTROL Manual]**: permite que os usuários deslizem manualmente entre slides para navegar pelas imagens.

1. Clique em **[!UICONTROL Add image]** e insira seu **[!UICONTROL Image URL]**, **[!UICONTROL Text]** e **[!UICONTROL Action URL]**.

   Certifique-se de incluir no mínimo três imagens e no máximo cinco imagens.

   ![Guia Opções de Carrossel com modo de operação Manual e uma lista de imagens com URIs de Ação](assets/rich_push_ios_carousel_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!TAB Temporizador]

1. Escolha **[!UICONTROL General notification (Alert, Sound, Badge)]** como **[!UICONTROL Notification type]**.

1. No menu suspenso **[!UICONTROL Notification Type]**, selecione **[!UICONTROL Timer]**.

   ![Menu suspenso Tipo de Notificação com Timer selecionado, adicionando opções de cor e guias Opções de Timer](assets/rich_push_ios_timer_1.png)

1. Para redigir a mensagem, digite o texto nos campos **[!UICONTROL Title]**, **[!UICONTROL Expanded title]**, **[!UICONTROL Message]** e **[!UICONTROL Expanded message]**.

   O texto **[!UICONTROL Message]** aparece no modo de exibição recolhido enquanto **[!UICONTROL Expanded message]** é exibido quando a notificação é expandida.

   ![Notificação de timer com campos Título, Título Expandido e Mensagem preenchidos](assets/rich_push_ios_timer_2.png)

1. Opcionalmente, adicione um **[!UICONTROL Subtitle]**, que corresponda ao parâmetro **subtitle** da carga de notificação do iOS.

1. Navegue até a guia **[!UICONTROL Sound and Badge]** para personalizar configurações adicionais, como opções de som e selo, para suas notificações. [Saiba mais](#sound-badge)

1. Na guia **[!UICONTROL Application variables]**, suas **[!UICONTROL Application variables]** são adicionadas automaticamente. Elas permitem definir o comportamento da notificação: por exemplo, é possível configurar uma tela de aplicativo específica para ser exibida quando o usuário ativar a notificação.

1. Para mais personalizações, explore o **[!UICONTROL Advanced options]** disponível para suas notificações por push. [Saiba mais](#push-advanced)

1. No menu **[!UICONTROL Color options]**, insira códigos de cor hexadecimais para **[!UICONTROL Title]**, **[!UICONTROL Message]** e **[!UICONTROL Background]**.

   ![Guia Opções de Cor com os campos Cor do Título, Cor da Mensagem, Cor do Plano de Fundo e Cor do Timer](assets/rich_push_ios_timer_4.png)

1. Na guia **[!UICONTROL Timer]**, defina seu **[!UICONTROL Timer duration]** em segundos ou o **[!UICONTROL Timer end timestamp]** como um carimbo de data e hora de época específico.

1. Insira o texto e a imagem que serão exibidos depois que o timer expirar nos campos **[!UICONTROL Alternate title]**, **[!UICONTROL Alternate message]** e **[!UICONTROL Alternate image]**.

   ![Guia Opções de Timer com os campos Título Alternativo, Duração do Timer, Imagem Alternativa e Mensagem Alternativa](assets/rich_push_ios_timer_3.png)

Depois de definir o conteúdo da mensagem, você pode usar assinantes de teste para pré-visualizar e testar a mensagem.

>[!ENDTABS]

## Configurações avançadas de notificações por push {#push-advanced}

### Opções de som e selo {#sound-badge}

| Parâmetro | Descrição |
|---------|---------|
| **[!UICONTROL Clean Badge]** | Ative essa opção para atualizar o valor do selo. |
| **[!UICONTROL Value]** | Defina um número que será usado para exibir o número de novas informações não lidas diretamente no ícone do aplicativo. |
| **[!UICONTROL Critical alert mode]** | Ative essa opção para adicionar som à sua notificação, mesmo se o telefone do usuário estiver configurado no modo de foco ou se o iPhone estiver sem áudio. |
| **[!UICONTROL Name]** | Select o som a ser reproduzido pelo terminal móvel quando a notificação for recebida. |
| **[!UICONTROL Volume]** | Defina o volume do seu som de 0 a 100. Os sons devem ser incluídos no aplicativo e definidos quando o serviço é criado. |

### Opções avançadas {#notification-options}

| Parâmetro | Descrição |
|---------|---------|
| **[!UICONTROL Mutable content]** | Habilite esta opção para permitir que o aplicativo móvel baixe conteúdo de mídia. |
| **[!UICONTROL Thread-id]** | Defina o identificador usado para agrupar notificações relacionadas. |
| **[!UICONTROL Category]** | Defina o nome da ID da categoria que exibirá botões de ação. Essas notificações fornecem ao usuário uma maneira mais rápida de realizar tarefas diferentes em resposta a uma notificação sem abrir o aplicativo ou navegar até ele. |
| **[!UICONTROL Target content ID]** | Defina um identificador usado para definir qual janela de aplicativo será apresentada quando a notificação for aberta. |
| **[!UICONTROL Launch image]** | Defina o nome do arquivo de imagem que será exibido na inicialização. Se o usuário optar por iniciar seu aplicativo, a imagem selecionada será exibida em vez da tela de inicialização do aplicativo. |
| **[!UICONTROL Click action]** | Defina a ação associada a um clique do usuário em sua notificação. |
| **[!UICONTROL Interruption level]** | <ul><li>Ativo: definido por padrão, o sistema apresenta a notificação imediatamente, ativa a tela e pode reproduzir um som. As notificações não interrompem os modos de foco.</li><li>Passivo: o sistema adiciona a notificação à lista de notificações sem ativar a tela ou reproduzir um som. As notificações não interrompem os modos de foco.</li><li> Sensível ao tempo: o sistema apresenta a notificação imediatamente, ativa a tela, pode reproduzir um som e interrompe os modos de foco. Esse nível não requer uma permissão especial da Apple.</li><li>Crítico: o sistema apresenta a notificação imediatamente, ativa a tela e ignora os modos de foco e a opção de mudo. Observe que esse nível requer uma permissão especial da Apple.</li></ul> |
| **[!UICONTROL Relevance score]** | Defina uma pontuação de relevância de 0 a 100. O sistema usa essa opção para classificar as notificações no resumo de notificações. |
