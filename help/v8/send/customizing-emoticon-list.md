---
product: campaign
title: Personalizar a lista de emoticons
description: Saiba como personalizar a lista de emoticons ao usar o Adobe Campaign
feature: Email, Push
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 8a714eef-ea72-48f3-86d9-5a98b8ddcc6f
TQID: 'https://experienceleague.adobe.com/sCGiJu4peYEbt4i-NnuvOpfQp0WkG-iho-xz-4HNuvg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '568'
ht-degree: 73%
---
# Personalizar a lista de emoticons {#customize-emoticons}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como adicionar um novo emoticon à lista discriminada Emoticon e escolher sua ordem de exibição para disponibilizar emoticons adicionais na janela Inserir emoticon de suas entregas.

>[!ENDSHADEBOX]

A lista de emoticons exibida na janela pop-up é regida por uma enumeração que permite exibir valores em uma lista para restringir as opções que o usuário tem para um determinado campo.
A ordem da lista de emoticons pode ser personalizada. Também é possível adicionar outros emoticons à lista.

Observe que os emoticons só estão disponíveis para email e push. Para obter mais informações, consulte [esta seção](defining-the-email-content.md#inserting-emoticons).


## Adicionar um novo emoticon {#add-new-emoticon}

>[!CAUTION]
>
>A lista de emoticons não pode exibir mais de 81 entradas.

1. Escolha o novo emoticon para adicionar desta [página](https://unicode.org/emoji/charts/full-emoji-list.html). Observe que ele deve ser compatível com as diferentes plataformas, como navegador e SO.

1. Na caixa **[!UICONTROL Explorer]**, selecione **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Enumerations]** e clique na enumeração **[!UICONTROL Emoticon list]** predefinida.

   >[!NOTE]
   >
   >Enumerações predefinidas só podem ser gerenciadas por um administrador do console do Adobe Campaign Classic.

   ![Explorer com Administração, Plataforma e Enumerações selecionadas e a lista discriminada Emoticon destacada](assets/emoticon_1.png)

1. Clique em **[!UICONTROL Add]**.

1. Preencha os campos:

   * **[!UICONTROL U+]**: Código do novo emoticon. Você pode encontrar a lista dos códigos de emoticons nesta [página](https://unicode.org/emoji/charts/full-emoji-list.html).
     Para evitar problemas de compatibilidade, recomendamos que você escolha emoticons compatíveis em navegadores e em todos os sistemas operacionais.

   * **[!UICONTROL Label]**: Rótulo do novo emoticon.

   ![Caixa de diálogo de valor de enumeração com os campos Código U+ e Rótulo para um novo emoticon](assets/emoticon_5.png)

1. Clique em **[!UICONTROL Ok]** e **[!UICONTROL Save]** quando a configuração for concluída.
O novo emoticon será colocado automaticamente na loja.

1. Para exibi-lo na janela **[!UICONTROL Insert emoticon]** das entregas, selecione o emoticon recém-criado clicando duas vezes sobre ele.

1. Escolha na lista suspensa **[!UICONTROL Display order]** em que ordem o novo emoticon será exibido. Observe que ao selecionar uma ordem de exibição já atribuída, o emoticon existente será movido automaticamente para a loja.

   <br>Neste exemplo, escolhemos o número de ordem de exibição 61, o que significa que se uma entrada já tiver esse pedido, ela será movida automaticamente para a loja e nossa nova entrada ocupará seu lugar na enumeração.

   ![Caixa de diálogo de valor de enumeração com código U+, Rótulo e o campo Ordem de exibição definidos como 61](assets/emoticon_2.png)

1. O novo emoticon foi adicionado à enumeração predefinida **[!UICONTROL Insert emoticon list]**. Você pode alterar a **[!UICONTROL Display order]** a qualquer momento ou movê-la para a loja se não precisar mais dela.

1. Para que as alterações sejam levadas em conta, desconecte e reconecte novamente o Adobe Campaign Classic. Se o novo emoticon ainda não aparecer na janela pop-up **[!UICONTROL Insert emoticon]**, talvez seja necessário limpar o cache. Para fazer isso, use o menu **[!UICONTROL File > Clear the local cache]**.

1. O novo emoticon agora pode ser encontrado nas entregas na janela pop-up **[!UICONTROL Insert emoticon]** na posição 61, conforme configurado nas etapas anteriores. Para obter mais informações sobre como usar emoticons nos deliveries, consulte esta [seção](defining-the-email-content.md#inserting-emoticons).

   ![Inserir janela pop-up de emoticon com o novo emoticon adicionado na última posição](assets/emoticon_4.png)

1. Se os emoticons a seguir forem exibidos na janela pop-up **[!UICONTROL Insert emoticon]**, significa que eles não foram configurados corretamente. Verifique se o código **[!UICONTROL U+]** ou **[!UICONTROL Display order]** está correto no **[!UICONTROL Emoticon list]**.

   ![Inserir emoticons na janela pop-up com dois ícones vermelhos cruzados marcando emoticons configurados incorretamente](assets/emoticon_6.png)
