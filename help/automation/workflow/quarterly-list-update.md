---
product: campaign
title: Atualização da lista trimestral usando uma consulta incremental
description: Neste caso de uso, uma consulta incremental é usada para atualizar automaticamente uma lista de destinatários.
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: eedc796a-865f-47a8-8807-5980546b8adf
TQID: 'https://experienceleague.adobe.com/0C-z3NZX9SMcI4Zl2dxUKwf4l3welUfwGQijq3H5K6A'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '326'
ht-degree: 85%
---
# Atualização da lista trimestral usando uma consulta incremental {#quarterly-list-update}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir um histórico em uma consulta incremental, agendar sua execução recorrente e atualizar uma lista para poder espaçar a frequência de qualificação dos destinatários.

>[!ENDSHADEBOX]

No exemplo a seguir, uma [consulta incremental](incremental-query.md) é usada para atualizar automaticamente uma lista de destinatários. Esses destinatários são alvos como parte das campanhas de marketing sazonais.

Como essas campanhas são iniciadas no início de cada temporada para oferecer atividades esportivas relevantes, essas listas são atualizadas a cada trimestre. No entanto, um destinatário só deve ser alvo dessa campanha uma vez a cada 9 meses. Isso permite espaçar a frequência de elegibilidade do destinatário e oferecer atividades para diferentes estações ao longo dos anos.

![Fluxo de trabalho com uma atividade de Query incremental vinculada pela sua transição de Resultado para uma atividade de atualização de Lista](assets/incremental_query_example.png)

1. Adicione uma consulta incremental, bem como uma atividade de atualização da lista em um novo fluxo de trabalho.
1. Configure a guia **[!UICONTROL Incremental query]** da atividade, conforme especificado em [Criar uma consulta](query.md#creating-a-query).
1. Selecione a guia **[!UICONTROL Scheduling & History]** e especifique um histórico de 270 dias. Um destinatário que já foi direcionado não será direcionado novamente por um período de 270 dias ou aproximadamente 9 meses.

   Clique no botão **[!UICONTROL Change...]**

1. Para garantir que a lista seja atualizada antes do início de cada estação, selecione **[!UICONTROL Monthly]**.
1. Na próxima tela, selecione março, junho, setembro e dezembro. Escolha o dia 20 do mês e escolha o horário que deseja iniciar o fluxo de trabalho.
1. Em seguida, selecione o período de validade da consulta. Por exemplo, se você quiser que essa atividade fique ativa permanentemente, selecione **[!UICONTROL Permanent validity]**.

1. Após a aprovação da consulta incremental, configure a atividade de atualização da lista como explicado em [List update](list-update.md).

O fluxo de trabalho será iniciado automaticamente e imediatamente antes do início de cada estação. A lista será atualizada com os novos destinatários qualificados para receber as ofertas.
