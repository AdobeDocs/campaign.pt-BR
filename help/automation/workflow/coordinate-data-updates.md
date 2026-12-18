---
product: campaign
title: Coordenar atualizações de dados
description: Coordenar atualizações de dados
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 9faf7ee7-07c1-415b-b234-a945994792c7
TQID: 'https://experienceleague.adobe.com/DmafsXGIr-CWPruj9mDR-XmcnWHeMk75-Sm-70-aCk4'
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
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 76%
---
# Coordenar atualizações de dados{#coordinating-data-updates}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um fluxo de trabalho com um Agendador, uma atividade de Teste e uma variável de instância, para poder verificar se o processo de atualização terminou antes de executar outra operação de atualização.

>[!ENDSHADEBOX]

Esse caso de uso detalha a criação de um fluxo de trabalho que permite gerenciar atualizações relacionadas ao usar várias execuções de um fluxo de trabalho.

O objetivo é verificar se o processo de atualização terminou antes de executar outra operação de atualização. Para fazer isso, vamos configurar uma variável de instância e permitir que o fluxo de trabalho teste, se a instância estiver em execução, decidir se continua ou não a execução do fluxo de trabalho e realizar a atualização.

![Fluxo de trabalho: Scheduler, Está em execução? teste terminando em Fim em Sim, ou Consulta, Atualização de Dados e Fim 2 em Não.](assets/uc_dataupdate_wkf.png)

Este fluxo de trabalho é composto por:

* Uma atividade do **Scheduler**, que executa o fluxo de trabalho em uma frequência específica.
* Uma atividade **Test** que verifica se o fluxo de trabalho já está em execução.
* Atividades **Query** e **Update data** caso o fluxo de trabalho ainda não estiver em execução, seguido por uma atividade **End** que reinicializa a variável de instância do fluxo de trabalho para falso.
* Uma atividade **End** se o fluxo de trabalho já estiver em execução.

Para criar o fluxo de trabalho, siga as etapas abaixo:

1. Adicione uma atividade do **Scheduler** e configure sua frequência de acordo com suas necessidades.
1. Adicione uma atividade **Test** para verificar se o fluxo de trabalho já está em execução, depois a configure como apresentado abaixo.

   >[!NOTE]
   >
   >&quot;isRunning&quot; é o nome da variável de instância que escolhemos para este exemplo. Essa não é uma variável interna.

   ![Está em execução? atividade de teste com a condição Yes instance.vars.isRunning e a ramificação padrão rotulada como No.](assets/uc_dataupdate_test.png)

1. Adicione uma atividade **End** à bifurcação **No.** Dessa forma, nada será executado se o fluxo de trabalho já estiver em execução.
1. Adicione as atividades desejadas à bifurcação **Yes.** Em nosso caso, as atividades **Query** e **Update Data**.
1. Abra a primeira atividade e adicione o comando **instance.vars.isRunning = true** na guia **[!UICONTROL Advanced]**. Dessa forma, a variável de instância é definida como em execução.

   ![Guia Avançado da atividade Consulta com o script de inicialização instance.vars.isRunning = true.](assets/uc_dataupdate_query.png)

1. Adicione uma atividade **End** ao final da bifurcação **[!UICONTROL Yes]** e adicione o comando **instance.vars.isRunning = false** na guia **[!UICONTROL Advanced]**.

   Desta maneira, nenhuma ação será executada enquanto o fluxo de trabalho estiver em execução.

   ![Guia Avançado da atividade End 2 com o script de inicialização instance.vars.isRunning = false.](assets/uc_dataupdate_end.png)

**Tópicos relacionados:**

* [Evitar várias execuções simultâneas](monitor-workflow-execution.md#preventing-simultaneous-multiple-executions)
* [Atividade Atualizar dados](update-data.md)
