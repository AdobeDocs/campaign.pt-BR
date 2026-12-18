---
product: campaign
title: Aprovação local
description: Aprovação local
feature: Workflows, Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 172b6827-ddfc-4c6e-87c9-eb49e73ab3ab
TQID: 'https://experienceleague.adobe.com/wVcQzhDcvinh3rooWklkMsf-KQvWepqYcgcgrHlbdXg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '861'
ht-degree: 69%
---
# Aprovação local{#local-approval}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como configurar a atividade de aprovação Local para notificações de aprovação de público-alvo e relatórios de feedback de entrega e aprovar uma entrega de fluxo de trabalho, para que você possa configurar um processo de aprovação de destinatário antes que a entrega seja enviada.

>[!ENDSHADEBOX]

Quando integrado em um fluxo de trabalho de segmentação, a atividade **[!UICONTROL Local approval]** permite configurar um processo de aprovação de destinatário antes do envio da entrega.

![Atividade de aprovação local com ação de notificação de aprovação de público-alvo, gerenciamento de aprovação e opção Gerar complemento.](assets/local_validation_0.png)

>[!CAUTION]
>
>Para usar essa atividade, você precisa ter adquirido o módulo Marketing distribuído, que é uma opção do Campaign. Verifique o contrato de licença.

Para obter um exemplo da atividade **[!UICONTROL Local approval]** com um modelo de distribuição, consulte [Uso da atividade de aprovação local](local-approval-activity.md).

Comece inserindo um rótulo para a atividade e o campo **[!UICONTROL Action to execute]**:

![Rótulo e ação a serem executados da atividade de aprovação local: notificação de aprovação de público alvo ou relatório de feedback de entrega.](assets/local_validation_1.png)

* Selecione a opção **[!UICONTROL Target approval notification]** para enviar um email de notificação para supervisores locais antes da entrega, pedindo sua aprovação dos destinatários atribuídos a eles.

* **Consulta incremental**: permite executar um query e planejar sua execução. Consulte a seção [Consulta incremental](incremental-query.md).

  ![Página da Web de validação local com uma lista de comentários de entrega de destinatários por gênero e seu status: enviado, aberto, clicado](assets/local_validation_intro_3.png)

## Notificação de aprovação de target {#target-approval-notification}

Nesse caso, a atividade **[!UICONTROL Local approval]** é colocada entre o direcionamento e a entrega upstream:

![Fluxo de trabalho com a atividade de validação Local colocada entre a Consulta 1 e a Entrega.](assets/local_validation_2.png)

Os campos a serem inseridos no caso de uma notificação para aprovação de target são:

![Campos de aprovação local para uma notificação de aprovação de destino: contexto de distribuição, tipo de aprovação, modelo, lembrete.](assets/local_validation_3.png)

* **[!UICONTROL Distribution context]**: selecione a opção **[!UICONTROL Specified in the transition]** se estiver usando uma atividade do tipo **[!UICONTROL Split]** para limitar a população de destino. Nesse caso, o modelo de distribuição é inserido na atividade de Split. Se você não estiver limitando a população de destino, selecione a opção **[!UICONTROL Explicit]** aqui e insira o modelo de distribuição no campo **[!UICONTROL Data distribution]**.

  Para obter mais informações sobre como criar um modelo de distribuição de dados, consulte [Limitação do número de registros de subconjunto por distribuição de dados](split.md#limit-the-number-of-subset-records-per-data-distribution).

* **[!UICONTROL Approval management]**

  * Selecione o modelo de entrega e o assunto que será usado para a notificação por email. Um modelo padrão está disponível: **[!UICONTROL Local approval notification]**. Você também pode adicionar uma descrição que aparecerá acima das listas de destinatários nas notificações de aprovação e de feedback.
  * Especifique o **[!UICONTROL Approval type]** que corresponda ao prazo final de aprovação (data ou prazo final do início da aprovação). Nesta data, o fluxo de trabalho começa novamente e os destinatários que não foram aprovados não serão considerados na segmentação. Depois que as notificações forem enviadas, a atividade será colocada em fila para que os supervisores locais possam aprovar seus contatos.

    >[!NOTE]
    >
    >Por padrão, quando o processo de aprovação é iniciado, a atividade fica pendente por três dias.

    Você também pode adicionar um ou mais lembretes para informar aos supervisores locais que o prazo final está se aproximando. Para fazer isso, clique em **[!UICONTROL Add a reminder]**.

* **[!UICONTROL Complementary set]**: a opção **[!UICONTROL Generate complement]** permite gerar um segundo conjunto que inclui todos os targets não aprovados.

  >[!NOTE]
  >
  >Essa opção está desabilitada por padrão.

## Relatório de feedback de entrega {#delivery-feedback-report}

Nesse caso, a atividade **[!UICONTROL Local approval]** é disponibilizada após a entrega:

![Fluxo de trabalho com uma atividade Wait and a Local validation 2 colocada após a atividade Delivery.](assets/local_validation_4.png)

No caso de um relatório de feedback de entrega, os seguintes campos devem ser inseridos:

![Aprovação local definida como Relatório de feedback de entrega, com a opção Especificado na entrega de transição e o modelo.](assets/local_validation_workflow_4.png)

* Selecione a opção **[!UICONTROL Specified in the transition]** se a entrega foi inserida durante uma atividade anterior. Selecione **[!UICONTROL Explicit]** para especificar a entrega na atividade de aprovação local.
* Selecione o modelo de entrega e o objeto do email de notificação. Há um modelo padrão: **[!UICONTROL Local approval notification]**.

## Exemplo: aprovação de uma entrega de fluxo de trabalho {#example--approving-a-workflow-delivery}

Este exemplo mostra como configurar um processo de aprovação para uma entrega de fluxo de trabalho. Para obter mais informações sobre como criar fluxos de trabalho de entrega, consulte a seção [Exemplo: fluxo de trabalho de entrega](delivery.md#example--delivery-workflow).

Um operador pode aprovar um delivery de duas maneiras: usando a página da Web vinculada na mensagem de email ou por meio do Console do cliente.

* Aprovação da Web

  O email enviado para operadores do grupo Administrador permite aprovar o target da entrega. A mensagem usa o texto definido e a expressão JavaScript é substituída pelo valor calculado (neste caso, &#39;574&#39;)

  Para aprovar o delivery, clique no link relevante e faça logon no Console do cliente do Adobe Campaign.

  ![Email de solicitação de aprovação perguntando se os 574 recipients devem ser aprovados, com um link Click here to reply.](assets/new-workflow-valid-webaccess.png)

  Escolha e clique no botão **[!UICONTROL Submit]**.

  ![Página da Web de aprovação com um campo Comentários, as opções Sim e Não e o botão Enviar.](assets/new-workflow-valid-webaccess-confirm.png)

* Aprovação através do console do cliente

  Na estrutura de árvore, o nó **[!UICONTROL Administration > Production > Objects created automatically > Approvals pending]** contém a lista de tarefas a serem aprovadas pelo operador conectado atualmente. A lista deve exibir uma linha. Clique duas vezes na linha para responder. A janela a seguir é exibida:

![Nó de aprovações pendentes no Console do Cliente e a janela de aprovação de tarefas com Sim selecionado e o botão Aprovar.](assets/new-workflow-7.png)

Selecione **Yes** e depois clique em **[!UICONTROL Approve]**. Uma mensagem informará que a resposta foi registrada.

Volte para a tela fluxo de trabalho. Após aproximadamente dez segundos, o diagrama é exibido da seguinte maneira:

![Diagrama de fluxo de trabalho após a aprovação: Entrega, Aprovação, Controle de entrega e Fim, seguido da ramificação Sim.](assets/new-workflow-8.png)

O fluxo de trabalho executou a tarefa **[!UICONTROL Delivery control]**, que nesse caso significa iniciar a entrega criada anteriormente. O fluxo de trabalho foi concluído sem erros.
