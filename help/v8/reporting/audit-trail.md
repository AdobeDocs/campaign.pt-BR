---
product: campaign
title: Trilha de auditoria
description: Saiba como monitorar sua instância com a Trilha de auditoria do Campaign
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 1%
---
# Trilha de auditoria{#audit-trail}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como acessar a Trilha de auditoria, verificar as últimas modificações feitas em suas entidades e habilitá-la ou desabilitá-la para uma atividade específica, para economizar espaço no banco de dados.

>[!ENDSHADEBOX]

A funcionalidade **[!UICONTROL Audit trail]** no Adobe Campaign oferece um registro granular de todas as modificações feitas em entidades importantes na sua instância, normalmente aquelas que afetam significativamente uma operação suave da instância. Funcionando como um registro em tempo real, captura uma lista detalhada de ações e eventos à medida que ocorrem.

>[!NOTE]
>
>O Adobe Campaign não está auditando alterações feitas em direitos de usuário, modelos, personalização ou campanhas.\
>A trilha de auditoria só pode ser gerenciada por administradores da instância.

+++ Saiba mais sobre entidades disponíveis da Trilha de auditoria

* **Trilha de auditoria do esquema**: permite explorar as alterações feitas em seus esquemas, bem como identificar quem fez essas modificações e quando elas ocorreram.

  Para obter informações detalhadas sobre esquemas, consulte esta [página](../dev/schemas.md).

* A **trilha de auditoria do fluxo de trabalho** rastreia todas as ações relacionadas aos seus fluxos de trabalho, incluindo:

  * Start
  * Pause
  * Parar
  * Restart
  * Limpeza que é igual ao histórico de Expurgação da ação
  * Simular qual é igual ao início da ação no modo de simulação
  * Wakeup que é igual à ação Executar tarefas pendentes agora
  * Interrupção incondicional

  Para obter mais informações sobre fluxos de trabalho, consulte esta [página](../../automation/workflow/about-workflows.md).

  Para obter mais informações sobre como monitorar fluxos de trabalho, consulte a [seção dedicada](../../automation/workflow/monitor-workflow-execution.md).

* **A opção trilha de auditoria** permite que você verifique as atividades e as últimas modificações feitas em suas opções.

  Para obter mais informações sobre opções, consulte esta [página](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options).

* **Trilha de auditoria de entrega** permite que você verifique as atividades e as últimas modificações feitas em suas entregas.

  Para obter mais informações sobre entregas, consulte esta [página](../start/create-message.md).

* **Conta Externa** permite que você verifique modificações feitas em contas externas, usadas por processos técnicos, como fluxos de trabalho técnicos ou fluxos de trabalho de campanha.

  Para obter mais informações sobre contas externas, consulte esta [página](../config/external-accounts.md).

* **Mapeamento de Entrega** permite que você monitore atividades e modificações recentes feitas em seus Mapeamentos de Entrega.

  Para obter mais informações sobre mapeamento de entrega, consulte esta [página](../audiences/target-mappings.md).

* O **Aplicativo Web** permite verificar as modificações feitas em formulários Web no Campaign V8 usados para criar páginas com campos de entrada e seleção e que podem incluir dados do banco de dados.

  Para obter mais informações sobre aplicativos Web, consulte esta [página](../dev/webapps.md).

* A **Oferta** permite que você verifique as atividades e as últimas modificações feitas em suas ofertas.

  Para obter mais informações sobre ofertas, consulte esta [página](../interaction/interaction.md).

* **Operador** permite monitorar atividades e modificações recentes feitas em seus Operadores.

  Para obter mais informações sobre operadores, consulte esta [página](../interaction/interaction-operators.md).

+++

## Acessando a Trilha de auditoria {#accessing-audit-trail}

Para acessar o **[!UICONTROL Audit trail]** da sua instância:

1. Acesse o menu **[!UICONTROL Explorer]** da sua instância.

1. No menu **[!UICONTROL Administration]**, selecione **[!UICONTROL Audit]** e depois **[!UICONTROL Audit Trail]**.

   ![Árvore do Explorer com Administração, Auditoria e, em seguida, Trilha de Auditoria selecionada, além da lista de entidades auditadas](assets/audit-trail-1.png)

1. A janela **[!UICONTROL Audit trail]** é aberta com a lista de suas entidades. O Adobe Campaign auditará as ações de criação, edição e exclusão de suas diferentes entidades.

   Select uma das entidades para saber mais sobre as últimas modificações.

1. A janela **[!UICONTROL Audit entity]** fornece informações mais detalhadas sobre a entidade escolhida, como:

   * **[!UICONTROL Type]**: Fluxo de Trabalho, Opções, Entregas ou Esquemas.
   * **[!UICONTROL Entity]**: nome interno de suas atividades.
   * **[!UICONTROL Modified by]**: Nome de usuário da pessoa que modificou esta entidade pela última vez.
   * **[!UICONTROL Action]**: Última ação executada nesta entidade: Criada, Modificada ou Excluída.
   * **[!UICONTROL Modification date]**: Data da última ação executada nesta entidade.

   ![Detalhes da entidade de auditoria mostrando Tipo, Entidade, Modificado por, Ação e Data de Modificação](assets/audit-trail-2.png)

>[!NOTE]
>
>Por padrão, o período de retenção está definido como 180 dias para **[!UICONTROL Audit logs]**. Esse valor pode ser modificado no assistente de implantação.

## Ativar/desativar trilha de auditoria {#enable-disable-audit-trail}

A trilha de auditoria pode ser facilmente ativada ou desativada para uma atividade específica se, por exemplo, você quiser salvar algum espaço no banco de dados.

Para fazer isso:

1. Acesse o menu **[!UICONTROL Explorer]** da sua instância.

1. No menu **[!UICONTROL Administration]**, selecione **[!UICONTROL Platform]** e depois **[!UICONTROL Options]**.

1. O Select tem uma das seguintes opções, dependendo da entidade que você deseja ativar/desativar:

   * Para Fluxo de Trabalho: **[!UICONTROL XtkAudit_Workflows]**
   * Para esquemas: **[!UICONTROL XtkAudit_DataSchema]**
   * Para Opções: **[!UICONTROL XtkAudit_Option]**
   * Para Entregas: **[!UICONTROL XtkAudit_Delivery]**
   * Para Conta Externa: **[!UICONTROL XtkAudit_ExtAccount]**
   * Para Mapeamento de Entrega: **[!UICONTROL XtkAudit_DeliveryMapping]**
   * Para Aplicativo Web: **[!UICONTROL XtkAudit_WebApp]**
   * Para a oferta: **[!UICONTROL XtkAudit_Offer]**
   * Para Operador: **[!UICONTROL XtkAudit_Operator]**
   * Para cada entidade: **[!UICONTROL XtkAudit_Enable_All]**

   ![Lista de opções em Administração, Plataforma filtrada em XtkAudit_ com a opção XtkAudit_Delivery selecionada](assets/audit-trail-3.png)

1. Altere o **[!UICONTROL Value]** para 1 se quiser habilitar a entidade ou para 0 se quiser desabilitá-la.

   ![Opção XtkAudit_Delivery com o campo Valor (inteiro) definido como 1 para habilitar a Trilha de auditoria](assets/audit-trail-4.png)

1. Clique em **[!UICONTROL Save]**.
