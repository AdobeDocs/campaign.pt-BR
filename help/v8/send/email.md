---
title: Enviar emails com o Adobe Campaign
description: Introdução aos emails no Adobe Campaign. Envie emails personalizados para uma população de público alvo.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '740'
ht-degree: 21%
---
# Criar e enviar emails

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma entrega de email com dados personalizados, um link rastreado e uma mirror page e, em seguida, testá-la e validá-la para poder enviar emails personalizados para a população do público-alvo.

>[!ENDSHADEBOX]

Com o Adobe Campaign, é possível criar entregas de email para enviar emails personalizados para a população do público-alvo. [Saiba mais](../send/send.md)

>[!NOTE]
>
>Para criar emails atraentes e personalizados individualmente, navegue até a [interface de usuário da Web](../start/campaign-ui.md#ac-web-ui). O Adobe Campaign vem com o Email Designer, uma interface intuitiva de arrastar e soltar, que permite projetar e refinar todo o conteúdo de cada email.


Saiba mais sobre as principais etapas para criar e configurar uma entrega no [Criar a primeira entrega](../start/create-message.md).

## Crie uma entrega por email

Crie emails personalizados e contextualmente relevantes que sejam consistentes com o restante da experiência do cliente.

![Editor de entrega de email com um assunto, conteúdo do HTML e a lista de URLs rastreadas exibida abaixo](assets/new-email-content.png)


No exemplo a seguir, você aprenderá as etapas para criar um delivery de email no Adobe Campaign que contenha dados personalizados, links para um URL externo e um link para a mirror page.

1. **Criar a entrega**

   Para criar uma nova entrega, navegue até a guia **Campanhas**, clique em **Entregas** e clique no botão **Criar** acima da lista de entregas existentes.

   ![Lista de entregas na guia Campanhas com o nó Entregas e o botão Criar realçado](assets/delivery_step_1.png)

1. **Select o modelo**

   Selecione um modelo da entrega e nomeie a entrega. Esse nome só será visível para os usuários do console do Adobe Campaign e não por seus destinatários, no entanto, esse título será exibido na lista de entregas. Clique em **[!UICONTROL Continue]**.

   ![Nova caixa de diálogo de entrega com o modelo de entrega de email selecionado e um rótulo inserido, em seguida, Continuar](assets/dce_delivery_model.png)

1. **Importar seu conteúdo**

   Clique na guia **Source** para colar o conteúdo do HTML.

   ![Editor de entrega de email com a guia Source aberta mostrando o código HTML a ser colado](assets/paste-content.png)

   >[!NOTE]
   >
   >Para evitar problemas de desempenho, as imagens incluídas nos emails não podem exceder 100 KB.

1. **Personalizar sua mensagem**

   * Adicione o nome e o sobrenome dos recipients

     Para inserir o nome e o sobrenome dos perfis direcionados no conteúdo da mensagem, coloque o cursor onde deseja inseri-los, clique no último ícone na barra de ferramentas, clique em **[!UICONTROL Include]** e selecione **[!UICONTROL Greetings]**.

     ![Menu do Personalization com Incluir e, em seguida, com Saudações selecionadas no conteúdo do HTML de email](assets/include-greetings.png)

     Navegue até a guia de visualização para verificar a personalização selecionando um recipient.

     ![Guia Visualizar com um destinatário selecionado e a saudação personalizada destacada no texto do email](assets/perso-check.png)

     Saiba mais sobre as opções de personalização em [Introdução à personalização](personalize.md).

   * Inserir um link rastreado

     Para levar os destinatários do delivery para um endereço externo por meio de uma imagem ou texto, selecione-o e clique no ícone **[!UICONTROL Add a link]** na barra de ferramentas.

     Insira a URL do link no campo **URL** usando o seguinte formato **https://www.myURL.com** e, em seguida, confirme.

     ![Caixa de diálogo Adicionar link de hipertexto com uma URL inserida e o botão Adicionar sobre o texto selecionado](assets/add-a-link.png)

   * Adicionar uma mirror page

     Para permitir que seus destinatários exibam o conteúdo da entrega em um navegador da Web, adicione um link à [mirror page](mirror-page.md) de sua mensagem.

     Coloque o cursor onde deseja inserir este link, clique no último ícone na barra de ferramentas, clique em **[!UICONTROL Include]** e selecione **[!UICONTROL link to mirror page]**.

     Saiba mais sobre como gerenciar a mirror page em [Adicionar um link à mirror page](mirror-page.md#link-to-mirror-page).

1. Você pode definir parâmetros adicionais para o email, como enviar uma cópia das mensagens para um endereço CCo, alterar o formato da mensagem, definir uma codificação específica etc. Saiba mais em [Parâmetros de email no Adobe Campaign](email-parameters.md).

1. Quando o conteúdo estiver pronto, clique em **Salvar**: ele será exibido na lista de entregas, na guia **[!UICONTROL Campaigns > Deliveries]**.

Seu primeiro delivery de email está pronto. Agora é necessário definir o público-alvo, validar o delivery e enviá-lo.

Saiba como criar um fluxo de trabalho para importar um conteúdo de email neste [caso de uso](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=pt-BR){target="_blank"}.

>[!MORELIKETHIS]
>
>* [Criar uma entrega](../start/create-message.md)
>* [Criar e usar um modelo de email](create-templates.md)
>* [Select a audiência do seu email](../audiences/gs-audiences.md)
>* [Validar uma entrega e enviar provas](preview-and-proof.md)
>* [Configurar e enviar a entrega](configure-and-send.md)
>* [Práticas recomendadas de entrega](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=pt-BR){target="_blank"}

## Testar e validar seus emails

O Campaign oferece várias maneiras de testar e validar seus emails antes de enviá-los para seus públicos. Saiba como visualizar e testar seu conteúdo de email no [Visualizar e testar seu email](../send/preview-and-proof.md).

Você pode:

* [Enviar provas](preview-and-proof.md)
* [Adicionar seed addresses](../audiences/test-profiles.md)
* [Verificar logs de análise de entrega](delivery-analysis.md)

