---
title: Selecionar público por SMS
description: Saiba como configurar o público-alvo de uma entrega de SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '563'
ht-degree: 14%
---
# Select o público-alvo da entrega de SMS {#sms-audience}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como selecionar um destino do banco de dados do Adobe Campaign e adicionar filtros de restrição, ou usar um arquivo externo para enviar uma entrega em um público que não esteja no banco de dados.

>[!ENDSHADEBOX]

Antes de selecionar seu público-alvo, [saiba mais sobre o público-alvo aqui](../../audiences/gs-audiences.md).

Na maioria dos casos, o target principal de um delivery é extraído do banco de dados do Adobe Campaign (modo padrão). No entanto, o público-alvo também pode ser armazenado em um arquivo externo. [Saiba mais nesta seção](#external-audience).

## Público-alvo no Adobe Campaign

Para selecionar o público do seu delivery, siga as etapas abaixo:

1. No editor de entrega, clique no link **[!UICONTROL To]**. Você terá uma janela **[!UICONTROL Select target]** aberta

1. Como o público é armazenado no banco de dados do Adobe Campaign, na guia **[!UICONTROL Main target]**, escolha a opção **[!UICONTROL Defined in the database]**.

   ![Caixa de diálogo de destino do Select com a opção Definido no banco de dados selecionada, aberta no link Para](assets/audience_to.png){zoomable="yes"}

1. Select o **[!UICONTROL Target mapping]** na lista suspensa. O target mapping padrão do Adobe Campaign é Destinatários, com base no esquema **[!UICONTROL nms:recipient]**.

   Outros target mappings estão disponíveis e alguns podem ser relacionados à sua configuração específica. Para obter mais informações sobre target mappings, consulte [Trabalhar com target mappings](../../audiences/target-mappings.md).

1. Clique no botão **[!UICONTROL Add]** para definir os filtros de restrição.

   Em seguida, é possível selecionar o tipo de filtragem a ser aplicado:

   ![Caixa de diálogo do elemento de destino do Select listando os tipos de destino e filtros de usuário a serem escolhidos](assets/audience_filters.png){zoomable="yes"}

   Para usar um tipo de destino, selecione-o e clique no botão **[!UICONTROL Next]**.

   Estes são os tipos de target oferecidos por padrão:

   * **[!UICONTROL Filtering conditions]**: permite que você defina uma consulta e exiba o resultado.
   * **[!UICONTROL A list of recipients]**: permite selecionar uma lista preparada contendo seu público
   * **[!UICONTROL A recipient]**: permite selecionar diretamente um destinatário na tabela.
   * **[!UICONTROL Recipients included in a folder]**: permite selecionar uma pasta na árvore de navegação do explorador
   * **[!UICONTROL Recipients of a delivery]**: permite selecionar a audiência de uma entrega anterior
   * **[!UICONTROL Recipients of deliveries belonging to a folder]**: permite selecionar a audiência de todas as entregas em uma determinada pasta
   * **[!UICONTROL Subscribers of an information service]**: esta opção permite que você selecione um boletim informativo ao qual os destinatários devem ser inscritos para receberem a entrega que está sendo criada.
   * **[!UICONTROL User filters]**: permite usar os filtros predefinidos.

   A opção **[!UICONTROL Exclude recipients from this segment]** permite apontar os destinatários que não atendem aos critérios de target definidos. Para usar essa opção, selecione a caixa apropriada e, em seguida, aplique o direcionamento, conforme definido anteriormente, para excluir os perfis resultantes.

1. Insira o nome do público no campo de rótulo e clique no botão **[!UICONTROL Finish]** para validar o público.

   ![A definição do elemento de destino com o rótulo móvel não está vazia, um filtro em Móvel e Término está realçado](assets/audience_finish.png){zoomable="yes"}

   Você pode adicionar quantos públicos-alvo forem necessários clicando novamente no botão **[!UICONTROL Add]**. Você também pode excluir alguns deles clicando na cruz localizada depois de seu rótulo.

## Público-alvo em um arquivo externo {#external-audience}

Você pode usar o Adobe Campaign para enviar uma entrega em um público-alvo que não esteja no banco de dados, mas em um arquivo externo.

Estas são as etapas:

1. No editor de entrega, clique no link **[!UICONTROL To]**. Você terá uma janela **[!UICONTROL Select target]** aberta

1. Escolha a opção **[!UICONTROL Defined in an external file]**.

   ![Caixa de diálogo de destino do Select com a opção Definido em um arquivo externo selecionada e link de definição de formato de arquivo](assets/audience_externalfile.png){zoomable="yes"}

1. Por padrão, os destinatários são importados do banco de dados. Nesse caso, você precisa selecionar o **[!UICONTROL Target mapping]**. Para obter mais informações sobre target mappings, consulte [Trabalhar com target mappings](../../audiences/target-mappings.md).

   Caso contrário, você também pode escolher **[!UICONTROL Do not import the recipients into the database]**.

1. Ao importar o arquivo, clique no link **[!UICONTROL File format definition…]** para selecionar e configurar o arquivo externo.

1. Clique no botão **[!UICONTROL Finish]** para validar o público-alvo.
