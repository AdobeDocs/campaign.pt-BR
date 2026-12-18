---
product: campaign
title: Definir a entrega final
description: Saiba como executar testes A/B por meio de um caso de uso dedicado
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: bc23a444-a872-48fb-8bba-64b301541089
TQID: 'https://experienceleague.adobe.com/P0oI4PhLZB-iBFDrEJ2Qy7eIOPYWSWYu5s6j3yCN6j0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '144'
ht-degree: 76%
---
# Teste A/B: definir a entrega final {#step-6--defining-the-final-delivery}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como conectar a atividade de código JavaScript à atividade de Entrega restante e finalizar o fluxo de trabalho com ela para poder aprovar a entrega preparada e iniciar o envio.

>[!ENDSHADEBOX]

Depois que o script for criado para selecionar o vencedor do teste A/B, será possível definir os parâmetros da entrega final.

1. Conecte a atividade **[!UICONTROL JavaScript code]** à atividade restante **[!UICONTROL Delivery]**.
1. Abra a atividade **[!UICONTROL Delivery]**.
1. Desmarque a opção **[!UICONTROL Generate an outbound transition]** para finalizar o fluxo de trabalho com esta atividade.
1. Deixe as outras opções em seus valores padrão.

   ![](assets/ab_test_final_delivery.png)

Ao preparar a entrega especificada na transição (definido por meio da atividade **[!UICONTROL Javascript Code]**), é possível aprovar e iniciar o envio, conforme descrito na próxima etapa.

Agora, você pode iniciar o fluxo de trabalho. [Saiba mais](a-b-testing-uc-start-workflow.md).
