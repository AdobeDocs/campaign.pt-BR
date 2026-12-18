---
product: campaign
title: Mecanismo de oferta
description: Mecanismo de oferta
feature: Workflows, Interaction
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: d77858e1-3cd5-4372-b1bc-ea4b518c958d
TQID: 'https://experienceleague.adobe.com/1ZdqlgFBd-cmAQ-B--443wvLhmUXZ9YD4l-A9enANhY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '213'
ht-degree: 64%
---
# Mecanismo de oferta{#offer-engine}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir uma chamada para o mecanismo de oferta com o espaço de oferta, a data de contato e o número de ofertas a serem mantidas para poder enriquecer os dados da população de entrada com uma oferta calculada pelo mecanismo antes de uma entrega.

>[!ENDSHADEBOX]

A atividade **[!UICONTROL Offer engine]** permite definir uma chamada para o mecanismo de oferta antes de uma entrega.

Essa atividade funciona de acordo com o mesmo princípio que a atividade de enriquecimento com uma chamada de mecanismo, enriquecendo os dados da população de entrada com uma oferta calculada pelo mecanismo, antes de uma entrega.

![Diagrama de fluxo de trabalho com a atividade de Offer engine colocada entre uma Consulta e uma Entrega de correspondência direta.](assets/int_offerengine_activity2.png)

Após configurar sua consulta (consulte esta [seção](query.md)):

1. Adicione e abra uma atividade de **[!UICONTROL Offer engine]**.
1. Preencha os vários campos disponíveis para especificar a chamada para oferecer parâmetros de mecanismo (espaço de oferta, categoria ou tema(s), data de contato, número de ofertas a serem mantidas). O mecanismo calculará automaticamente as ofertas para adicionar de acordo com esses parâmetros.

   >[!CAUTION]
   >
   >Se usar essa atividade, somente as propostas de oferta usadas na entrega serão armazenadas.

   ![Atividade do mecanismo de oferta com Espaço de ofertas, Categoria de oferta, Temas, Número de propostas a serem calculadas e Data de contato.](assets/int_offerengine_activity1.png)

1. Em seguida, configure uma atividade de entrega que corresponda ao canal escolhido. Consulte [Entregas entre canais](cross-channel-deliveries.md).
