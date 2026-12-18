---
title: Catálogo de ofertas de interação de campanha
description: Saiba como criar um catálogo de ofertas
feature: Interaction, Offers
role: Developer
level: Beginner
exl-id: 911096e2-0307-46a8-873c-ee2248b8e3e8
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/mEif2EAPpb8XtjHY-eWxEfnRS-zdx5ezYI1Td9JPbG0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '500'
ht-degree: 24%
---
# Criar um catálogo de oferta

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar categorias de ofertas com datas de qualificação e adicionar uma categoria de fallback para que o recipient receba pelo menos uma oferta desta categoria se nenhuma oferta de peso mais alto estiver disponível.

>[!ENDSHADEBOX]

Como um **Gerente de ofertas**, você é responsável pela criação do catálogo de ofertas.

Um catálogo de ofertas está associado a um único ambiente pré-existente. As ofertas neste catálogo só podem ser associadas aos espaços especificados neste mesmo ambiente.

Antes de criar suas ofertas, você deve primeiro especificar um [ambiente](interaction-env.md) que contenha todas as características (qualificação, restrições no destino, regras de apresentação) de um conjunto de ofertas, classificadas em categorias, bem como a lista de seus espaços.

## Criar categorias de ofertas{#creating-offer-categories}

As ofertas são organizadas em categorias/subcategorias. As categorias são criadas no ambiente **[!UICONTROL Design]** e implantadas automaticamente no ambiente **[!UICONTROL Live]** (ou seja, são disponibilizadas) quando as ofertas que elas contêm são aprovadas. O ambiente **[!UICONTROL Design]** contém uma categoria padrão para receber todas as ofertas. Subcategorias pode ser criado para adicionar hierarquia às ofertas de catálogo.

Para cada categoria, você pode definir **datas de qualificação**, que é o período durante o qual as ofertas contidas na categoria podem ser apresentadas ao público-alvo. Você também pode ajustar o peso de uma categoria para priorizar a apresentação de ofertas.

Para criar uma nova categoria, siga as etapas abaixo:

1. Navegue até a pasta **[!UICONTROL Offer catalog]**.

   ![Árvore do Explorer com a pasta de catálogo Oferta selecionada em Ofertas - Design e Ambiente - Destinatário](assets/offer_cat_create_001.png)

1. Clique com o botão direito e selecione **[!UICONTROL Create a new "Offer category" folder]** na lista suspensa.

   ![Menu de contexto no Catálogo de oferta com a opção Create a new Offer category folder realçada](assets/offer_cat_create_002.png)

1. Renomeie a categoria. É possível editar o rótulo posteriormente usando a guia **[!UICONTROL General]**.

   ![Nova pasta de categoria chamada Neobank - Personal banking na árvore de catálogo Oferta, pronta para renomear](assets/offer_cat_create_003.png)

   >[!NOTE]
   >
   >Repita essas etapas para criar quantas categorias forem necessárias.

   Logo, conforme necessário:

   * Atribuir datas de elegibilidade pela guia **[!UICONTROL Eligibility]**.

     ![Guia de qualificação com campos de data de início e data de término, um calendário aberto e o link Editar consulta para filtros de destino](assets/offer_cat_create_004.png)

   * **[!UICONTROL Edit query]** para aplicar filtros ao destino da oferta.

   * Um resumo das regras de qualificação. Para visualizá-las, clique no link **[!UICONTROL Schedule and eligibility rules of the offer]**.

## Adicionar uma categoria substituta

Para garantir que todos os recipients recebam uma apresentação de oferta, é possível adicionar sistematicamente uma ou várias categorias de ofertas nas recomendações.

Essas ofertas de fallback devem ter um peso baixo (mas não nulo), para que sejam consideradas somente se nenhuma oferta de peso maior for qualificada.

Além disso, não deve haver uma regra de apresentação aplicada a essas ofertas para garantir que elas estejam sempre incluídas nas recomendações. Isso significa que, durante uma apresentação, se nenhuma oferta de peso mais alto estiver disponível, o recipient receberá pelo menos uma oferta desta categoria.

Para incluir uma categoria de fallback nas recomendações, siga as etapas abaixo:

1. Navegue até o catálogo de ofertas.
1. Clique na guia **[!UICONTROL Eligibility]** e selecione a opção **[!UICONTROL Always include this category in the recommendations]**.
1. Clique em **[!UICONTROL Save]**.

   ![Guia Qualificação da Categoria com Sempre incluir esta categoria nas recomendações selecionadas](assets/offer_cat_default_001.png)
