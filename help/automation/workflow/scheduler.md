---
product: campaign
title: Scheduler
description: Saiba mais sobre a atividade de fluxo de trabalho Agendador
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ed70d2d3-251e-4ee8-84d4-73ad03e8dd35
TQID: 'https://experienceleague.adobe.com/QFp1owJ-ko4nfjjyAyc0pBWsWpMzSmjULhLziXQzWR0'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '509'
ht-degree: 33%
---
# Scheduler {#scheduler}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como aplicar as práticas recomendadas do Agendador, como limitar a frequência para evitar desempenho degradado do sistema e congestionamento do banco de dados, e configurar a frequência de ativação e o período de validade da atividade do Agendador.

>[!ENDSHADEBOX]

O **Scheduler** é uma tarefa persistente que ativa a transição nos momentos especificados por seu cronograma.

A atividade **[!UICONTROL Scheduler]** deve ser considerada como um início agendado. As regras de posicionamento de atividades no gráfico são iguais para a atividade **[!UICONTROL Start]**. Esta atividade não deve ter uma transição de entrada.

## Práticas recomendadas {#best-practices}

**Reiniciar o fluxo de trabalho depois de alterar o tempo do agendador** - Ao alterar o tempo agendado da atividade **[!UICONTROL Scheduler]**, é importante reiniciar o fluxo de trabalho. Isso garante que o workflow seja executado nos horários atualizados. Sem reiniciar, o workflow continuará a ser executado de acordo com o agendamento antigo.

**Limitar frequência do Agendador** - Evite agendar fluxos de trabalho para execução com mais frequência do que a cada 15 minutos. Executá-los com mais frequência pode prejudicar o desempenho do sistema e resultar em congestionamento do banco de dados.

**Usar um Agendador por ramificação** - Cada ramificação do fluxo de trabalho deve ter apenas uma atividade **[!UICONTROL Scheduler]**. Para obter mais informações sobre as práticas recomendadas para o uso de atividades em fluxos de trabalho, consulte a [página de práticas recomendadas de fluxo de trabalho](workflow-best-practices.md#using-activities).

**Impedir execuções simultâneas de fluxo de trabalho** - Se um fluxo de trabalho for acionado por um agendador, lembre-se de que várias instâncias do fluxo de trabalho podem estar em execução ao mesmo tempo. Por exemplo, se um scheduler aciona o workflow a cada hora, mas a execução do workflow leva mais de uma hora, você pode acabar com execuções sobrepostas.Para evitar isso, considere configurar verificações para impedir várias execuções simultâneas. [Saiba como evitar várias execuções simultâneas de fluxo de trabalho](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions).

**Conta para transições atrasadas** - As transições acionadas pelo agendador poderão ser atrasadas se o fluxo de trabalho estiver executando tarefas de longa duração (como importações) ou se o módulo wfserver tiver sido interrompido temporariamente. Para atenuar isso, restrinja os tempos de ativação do scheduler para garantir que as tarefas sejam executadas dentro de uma janela de tempo definida.

## Configuração de atividade do Scheduler {#configuring-scheduler-activity}

O scheduler define o agendamento de ativação da transição. Para configurá-lo, clique duas vezes no objeto gráfico e clique em **[!UICONTROL Change...]**

![Caixa de diálogo da atividade Scheduler com o botão Alterar usado para definir a frequência de execução](assets/s_user_segmentation_scheduler.png)

Um assistente permite definir a frequência e o período de validade da atividade. As etapas de configuração são as seguintes:

1. Selecione a frequência de ativação e clique em **[!UICONTROL Next]**.

   ![Assistente para edição de agendamento, Selecione o tipo de frequência: várias vezes por dia, diariamente, semanalmente, mensalmente, uma vez](assets/s_user_segmentation_scheduler2.png)

1. Forneça os dias e horas de ativação. Os parâmetros desta etapa dependem da frequência selecionada na etapa anterior. Se optar iniciar a atividade várias vezes por dia, as opções de configuração serão as seguintes:

   ![Agendar assistente de edição, Muitas vezes ao dia: Seleção de hora nas horas selecionadas e Seleção de dia com dias da semana](assets/s_user_segmentation_scheduler3.png)

1. Defina o período de validade do agendamento ou especifique quantas vezes será executado.

   ![Assistente de edição de agendamento, Período de validade: validade permanente, datas Válido de e Até ou número máximo de iterações](assets/s_user_segmentation_scheduler4.png)

1. Verifique a configuração e clique em **[!UICONTROL Finish]** para salvar.

   ![Assistente para edição de agendamento, Resumo: descrição do agendamento e lista dos próximos horários de inicialização, com o botão Concluir](assets/s_user_segmentation_scheduler5.png)
