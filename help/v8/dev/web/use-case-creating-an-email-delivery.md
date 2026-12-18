---
product: campaign
title: 'Caso de uso: criar uma entrega por email'
description: 'Caso de uso: criar uma entrega por email'
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: e2679f12-459b-466d-9c82-60a28363b104
TQID: 'https://experienceleague.adobe.com/5j2bwBpCx4WAyHD4jyypi5EMhw3NS-11-HkoTQ9AnU4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '905'
ht-degree: 74%
---
# Caso de uso: criar uma entrega de email{#use-case-creating-an-email-delivery}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma entrega de email com o Editor de Conteúdo Digital selecionando o conteúdo, criando a mensagem e adicionando um link de mirror page para que seus destinatários possam exibir o conteúdo da entrega em um navegador da Web.

>[!ENDSHADEBOX]

Nesse caso de uso, você aprenderá as etapas para projetar um delivery de email usando o Editor de conteúdo digital (DCE) do Adobe Campaign.

Nosso objetivo final é criar uma entrega com um modelo personalizado que contém:

* Um endereço direto para um destinatário (usando nome e sobrenome)
* Dois tipos de links para uma URL externa
* Uma mirror page
* Um link para uma aplicação web

>[!NOTE]
>
>Antes de começar, você deve ter pelo menos um **modelo HTML** configurado para hospedar o conteúdo de suas entregas futuras.
>
>No **[!UICONTROL Properties]** da entrega, verifique se **[!UICONTROL Content editing mode]** (na guia **[!UICONTROL Advanced]**) está definido como **[!UICONTROL DCE]**. Para garantir a operação ideal do editor, consulte [Práticas recomendadas de edição de conteúdo](content-editing-best-practices.md).

## Etapa 1 - Criação de uma entrega {#step-1---creating-a-delivery}

Para criar uma nova entrega, coloque o cursor na guia **Campaigns** e clique em **Entregas**. Clique no botão **Criar** acima da lista de entregas existentes. Para obter mais informações sobre criação de entregas, consulte [esta página](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/sending-messages/about-email-channel){target="_blank"}.

![Lista de entregas na guia Campanhas com o botão Criar usado para iniciar uma nova entrega.](assets/delivery_step_1.png)

## Etapa 2 - Seleção de um modelo {#step-2---selecting-a-template}

Selecione um modelo da entrega e nomeie a entrega. Esse nome só será visível para os usuários do console do Adobe Campaign e não por seus recipients; no entanto, esse cabeçalho será exibido na lista de deliveries. Clique em **[!UICONTROL Continue]**.

![Caixa de diálogo de criação de entrega com o modelo de entrega de email, um campo Rótulo e o botão Continuar.](assets/dce_delivery_model.png)

## Etapa 3 - Seleção do conteúdo {#step-3---selecting-a-content}

O Editor de conteúdo digital vem com vários modelos prontos para uso com várias estruturas (colunas, áreas de texto, etc.).

Selecione o modelo de conteúdo que deseja usar e clique no botão **[!UICONTROL Start with the selected content]** para exibir o modelo na entrega criada.

![Etapa de conteúdo de entrega listando os modelos de conteúdo com o botão Iniciar com o conteúdo selecionado.](assets/dce_select_model.png)

Você também pode importar o conteúdo do HTML criado fora do Adobe Campaign selecionando **[!UICONTROL From a file]**.

![Modelos de conteúdo disponíveis com a opção De um arquivo realçada.](assets/dce_select_from_file_template.png)

Você pode salvar esse conteúdo como um modelo para uso futuro. Após criar um modelo de conteúdo personalizado, é possível pré-visualizá-lo na lista de modelos. Para saber mais, consulte [Gerenciamento de modelo](template-management.md).

>[!CAUTION]
>
>Se estiver usando a **interface da Web do Adobe Campaign**, você deve importar um arquivo .zip com o conteúdo HTML e imagens relacionadas.

## Etapa 4 — design da mensagem {#step-4---designing-the-message}

* Exiba o nome e o sobrenome dos destinatários

  Para inserir o nome e o sobrenome dos destinatários em um campo de texto na entrega, clique no campo de texto escolhido e coloque o cursor onde deseja exibi-los. Clique no primeiro ícone na barra de ferramentas pop-up e, depois, em **[!UICONTROL Personalization block]**. Selecione **[!UICONTROL Greetings]** e clique em **[!UICONTROL OK]**.

  ![Insira uma caixa de diálogo de elemento com o bloco de personalização Greetings selecionado, aberto no menu da barra de ferramentas.](assets/dce_personalizationblock_greetings.png)

* Inserir um link em uma imagem

  Para levar os destinatários da entrega para um endereço externo por meio de uma imagem, clique na imagem relevante para exibir a barra de ferramentas pop-up, coloque o cursor no primeiro ícone e clique em **[!UICONTROL Link to an external URL]**. Para saber mais, consulte [Adição de um link](editing-content.md#adding-a-link).

  ![Menu da barra de ferramentas Imagem com a opção Vincular a uma URL externa selecionada.](assets/dce_externalpage.png)

  Insira a URL do link no campo **URL** usando o seguinte formato **https://www.myURL.com** e, em seguida, confirme.

  O link pode ser alterado a qualquer momento usando a seção à direita da janela.

* Inserir um link no texto

  Para integrar um link externo ao texto na sua entrega, selecione um texto ou um bloco de texto e clique no primeiro ícone na barra de ferramentas pop-up. Clique em **[!UICONTROL Link to an external URL]** e digite o endereço do link no campo **[!UICONTROL URL]**. Para saber mais, consulte [Adição de um link](editing-content.md#adding-a-link).

  O link pode ser alterado a qualquer momento usando a seção à direita da janela.

  >[!CAUTION]
  >
  >O texto inserido no campo **[!UICONTROL Label]** substitui o texto original.

* Adicionar uma mirror page

  Para permitir que os destinatários vejam o conteúdo da entrega em um navegador da Web, você pode integrar um link a uma mirror page na entrega.

  Clique no campo de texto em que você deseja ver o link publicado. Clique no primeiro ícone na barra de ferramentas pop-up, selecione **[!UICONTROL Personalization block]** e, então, **[!UICONTROL Link to Mirror Page (MirrorPage)]**. Clique em **[!UICONTROL Save]** para confirmar.

  ![Menu da barra de ferramentas no editor de texto com a opção de bloco Personalization selecionada.](assets/dce_mirrorpage.png)

  >[!CAUTION]
  >
  >O rótulo de bloco de personalização substitui automaticamente o texto original na sua entrega.

* Integrar um link a uma aplicação web

  O Editor de conteúdo digital permite integrar links às aplicações web no console do Adobe Campaign, como uma página de destino ou uma página de formulário. Para saber mais, consulte [Vincular a uma aplicação web](editing-content.md#link-to-a-web-application).

  Selecione um campo de texto para seu link para uma aplicação web e clique no primeiro ícone. Escolha **[!UICONTROL Link to a Web application]** e selecione a aplicação desejada clicando no ícone no final do campo **Web Application**.

  ![Insira uma caixa de diálogo de link com os campos Rótulo e Aplicativo Web e um botão OK.](assets/dce_webapp.png)

  Clique em **Salvar** para confirmar.

  >[!NOTE]
  >
  >Esta etapa exige que você salve pelo menos uma aplicação web anteriormente. Essas aplicações podem ser encontradas na guia **[!UICONTROL Campaigns > Web applications]** do console.

## Etapa 5 - Salvar a entrega {#step-5---saving-the-delivery}

Quando o conteúdo for integrado, salve a entrega clicando em **Salvar**. Agora ele será exibido na lista de entregas, encontrada na guia **[!UICONTROL Campaigns > Deliveries]**.
