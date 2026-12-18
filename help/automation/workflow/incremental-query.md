---
product: campaign
title: Consulta incremental
description: Saiba mais sobre a atividade do fluxo de trabalho de consulta incremental
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3e9f92c3-080f-441b-a15a-2ec9d056d1f9
TQID: 'https://experienceleague.adobe.com/tUbJMqAfHEEm-PBuyCiu4dclE-AsEUxY0nXMTJA1BBE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '443'
ht-degree: 80%
---
# Consulta incremental{#incremental-query}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como agendar uma consulta incremental e definir seu histórico em dias para poder selecionar periodicamente um público-alvo com base em um critério, enquanto exclui as pessoas já direcionadas.

>[!ENDSHADEBOX]

Uma consulta incremental permite selecionar periodicamente um target com base em um critério, enquanto exclui as pessoas já alvos desse critério.

A população que já foi alvo é armazenada na memória pela instância de fluxo de trabalho e por atividade, ou seja, dois fluxos de trabalho iniciados do mesmo modelo não compartilham o mesmo log. Por outro lado, duas tarefas baseadas na mesma consulta incremental para a mesma instância de fluxo de trabalho usarão o mesmo log.

A consulta é definida da mesma forma que as consultas padrão, mas sua execução é agendada.

**Tópicos relacionados:**

* [Caso de uso: atualização da lista trimestral usando uma consulta incremental](quarterly-list-update.md)
* [Criação de consulta](query.md#creating-a-query)

>[!CAUTION]
>
>Se o resultado de uma consulta incremental for igual a **0** durante uma de suas execuções, o fluxo de trabalho será pausado até a próxima execução programada da consulta. As transições e as atividades que seguem a consulta incremental não são, portanto, processadas antes da execução a seguir.

Para fazer isso:

1. Na guia **[!UICONTROL Scheduling & History]**, selecione a opção **[!UICONTROL Schedule execution]**. A atividade permanece ativa após a criação e será acionada somente nos horários especificados pelo agendamento para execução da consulta. No entanto, se a opção estiver desabilitada, a consulta será executada imediatamente, **de uma só vez**.
1. Clique no botão **[!UICONTROL Change]**.

   Na janela **[!UICONTROL Schedule editing wizard]**, você pode configurar o tipo de frequência, a recorrência do evento e o período de validade do evento.

   ![Assistente para edição de agendamento: frequência semanal, quinta-feira selecionada e um período de validade com uma data Válida de e Até.](assets/s_user_segmentation_wizard_11.png)

1. Clique em **[!UICONTROL Finish]** para salvar o cronograma.

   ![Página Resumo do assistente de edição de agendamento com a descrição do agendamento, a lista de horários de inicialização e o botão Concluir.](assets/s_user_segmentation_wizard_valid.png)

1. A seção inferior da guia **[!UICONTROL Scheduling & History]** permite selecionar o número de dias que serão considerados no histórico.

   ![Guia Agendamento e Histórico de consulta incremental com execução do plano selecionada e o campo Histórico em dias definido como 10.](assets/edit_request_inc.png)

   * **[!UICONTROL History in days]**

     Os destinatários já alvos podem ser registrados em um número máximo de dias a partir do dia de envio do target. Se esse valor for zero, os destinatários nunca serão removidos do log.

   * **[!UICONTROL Keep history when starting]**

     Essa opção não permite limpar o log quando a atividade estiver habilitada.

   * **[!UICONTROL SQL table name]**

     Esse parâmetro permite sobrecarregar a tabela SQL padrão que contém os dados do histórico.

## Parâmetros de saída {#output-parameters}

* tableName
* esquema
* recCount

Esse conjunto de três valores identifica a população de destino da consulta. **[!UICONTROL tableName]** é o nome da tabela que registra os identificadores de público-alvo, **[!UICONTROL schema]** é o esquema da população (normalmente, nms:recipient) e **[!UICONTROL recCount]** é o número de elementos na tabela.
