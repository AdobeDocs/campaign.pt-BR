---
product: campaign
title: Gerenciar relatórios
description: Gerenciar relatórios
feature: Reporting, Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 68908664-3cf6-4a6c-a327-c7f059c27aa3
TQID: 'https://experienceleague.adobe.com/LA4v5oODC9n5K2Ttox9SF7lwcGQOU7IDEvL1P4Sls-4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: a7d19cbea494f72fbde74a2de74edd1598ed1a05
workflow-type: tm+mt
source-wordcount: '152'
ht-degree: 3%
---
# Gerenciar relatórios{#managing-reports}



Os relatórios baseados em um esquema específico dos recipients padrão do Adobe Campaign (nm:recipient ou esquema vinculado) devem ser recriados para levar em conta os dados da tabela personalizada e suas tabelas vinculadas pelo target mapping (consulte a seção [Target mapping](target-mapping.md)).

Para criar novos relatórios, consulte [Etapas principais para criar um relatório personalizado](../reporting/custom-reports.md).

Em alguns casos, você também deve colocar novos cubos específicos para essas tabelas em vigor. Os cubos são detalhados em [Introdução aos cubos](../reporting/gs-cubes.md).

Os seguintes relatórios estão relacionados:

* **[!UICONTROL Recent proposition tracking]** (recentPropositions): rastreamento de propostas em tempo real.
* **[!UICONTROL Breakdown of opens]** (opensByUserAgent): abertura detalhada de acordo com o software do usuário.
* **[!UICONTROL Statistics of the sharing activities]** (forwardActivities): análise de atividades de compartilhamento, aberturas e assinaturas por período de tempo.
* **[!UICONTROL Tracking indicators]** (mobileAppDeliveryFeedback): rastreamento de indicadores para uma entrega em um aplicativo móvel.
* **[!UICONTROL Offer analysis]** (offerAnalysis): análise de oferta por data e canal.
* **[!UICONTROL Reactivity rate]** (mobileAppDistribution): taxa de reatividade para as entregas mais recentes.
* **[!UICONTROL Breakdown of subscriptions]** (mobileAppDistribution): detalhamento de assinaturas ativas por aplicativo móvel.
