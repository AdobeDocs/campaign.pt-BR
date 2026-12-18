---
product: campaign
title: Monitorar fluxos de trabalho técnicos
description: Monitorar fluxos de trabalho técnicos
feature: Workflows
role: Admin
version: Campaign v8, Campaign Classic v7
exl-id: 8524d916-8af7-4641-b047-9c348f1017fd
TQID: 'https://experienceleague.adobe.com/xGSqzmm1kxKvSViuqdN0a-AwIuDxnNjWBHwH1bwAXtU'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '546'
ht-degree: 77%
---
# Monitorar fluxos de trabalho técnicos {#monitoring-technical-workflows}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar o painel de monitoramento da instância, verificar fluxos de trabalho técnicos, configurar a supervisão do fluxo de trabalho e planejar e automatizar o monitoramento para que você possa melhorar a eficiência e reduzir a sobrecarga dos recursos.

>[!ENDSHADEBOX]

Os fluxos de trabalho técnicos precisam ser monitorados e ações precisam ser realizas quando falharem.

## Painel de monitoramento de instância {#instance-monitoring-dashboard}

O painel de monitoramento da instância pode ser acessado por meio da guia **[!UICONTROL Monitoring]**.

![Painel de monitoramento de instância com a lista de processos, fluxos de trabalho e entregas com falha e links de indicadores do sistema](assets/monitoring_technical_workflows1.png)

Em Indicadores do sistema e arquivos principais, verifique se nenhum indicador está realçado em vermelho. Se esse for o caso, e alguns são, você deve:

* Verifique se os processos necessários estão sempre em execução,
* Verifique se nenhum dos processos é muito antigo,
* Verifique se os arquivos de log de diferentes processos não contêm erros recorrentes e alarmantes.

## Fluxos de trabalho técnicos {#technical-workflows}

Os fluxos de trabalho técnicos estão disponíveis em **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]**.

Dependendo do fluxo de trabalho técnico, siga as etapas detalhadas abaixo para garantir que tudo funcione conforme esperado.

Para entender melhor o que cada fluxo de trabalho técnico deve realizar, consulte esta [seção](technical-workflows.md).

Para **[!UICONTROL Database Cleanup workflow ('cleanup')]**:

Verifique o journal para verificar se o tempo decorrido é relativamente constante ao longo do tempo e não interfere em outros workflows.

Para **[!UICONTROL Tracking workflow ('tracking')]**:

Verifique se o fluxo de trabalho de rastreamento é executado como agendado (a cada hora por padrão) e se o journal não realça erros recorrentes. Para obter mais informações, consulte esta [seção](delivery.md).

Para **[!UICONTROL Deliverability update ('deliverabilityUpdate')]**:

1. Verifique se o fluxo de trabalho **[!UICONTROL Deliverability update]** é executado e finalizado com êxito todos os dias.
1. Verifique no journal se as regras estão sendo atualizadas regularmente.

Para **[!UICONTROL Campaign process ('operationMgt', 'deliveryMgt', ...)]**:

1. Examine todos os fluxos de trabalho localizados na pasta **[!UICONTROL Campaign process]**. Para obter mais informações, consulte esta [página](technical-workflows.md).
1. Verifique se os fluxos de trabalho são executados como agendados e se o journal não realça erros recorrentes.

## Supervisão de fluxo de trabalho {#workflow-supervision}

O grupo **[!UICONTROL Workflow supervisors]** deve conter operadores que precisam ser informados sobre falhas e quem pode realizar uma ação a tempo.

![Guia Geral de propriedades do fluxo de trabalho com supervisores de fluxo de trabalho selecionados no campo Supervisor(es)](assets/monitoring_technical_workflows3.png)

Um alerta deve ser gerado e enviado ao grupo correto no caso de problema.

Verifique se cada operador tem um endereço de email válido.

Qualquer workflow que deve ser executado para manter o funcionamento da plataforma, como importações diárias de dados, deve ser declarado como &quot;Produção&quot; (caixa de seleção) e aparecer em negrito.

## Lista de manutenção de fluxo de trabalho {#workflow-maintenance-list}

Todos os fluxos de trabalho técnicos personalizados devem ser documentados em uma planilha que contém:

* Nome e local do fluxo de trabalho.
* Finalidade.
* Agendamento e dependências.
* Operador responsável pelo monitoramento.
* Instruções sobre o que fazer em caso de erro.

![Planilha de manutenção listando cada frequência, início, duração, pasta, nome, crítica e dependências do fluxo de trabalho](assets/monitoring_technical_workflows4.png)

## Planejamento e automação do monitoramento {#planning-and-automation-of-monitoring}

O monitoramento do fluxo de trabalho de planejamento aumenta sua eficiência. Algumas tarefas precisam ocorrer diariamente enquanto outras podem ser realizadas semanalmente ou mensalmente.

A definição de fluxos de trabalho em pastas chamadas por recorrência e classificadas por agendamento de execução melhora a eficiência do monitoramento.

A automação do monitoramento reduz a sobrecarga dos recursos e garante que as tarefas sejam agendadas na frequência apropriada.

É possível criar um fluxo de trabalho de monitoramento para enviar um email sempre que determinadas tarefas falharem ou quando uma tabela crítica tornar-se muito grande.

Você pode criar uma exibição para que todos os fluxos de trabalho entre uma área funcional ou todo o sistema sejam monitorados.

Você também pode usar o processo do Adobe Campaign ou a funcionalidade do relatório para criar a documentação sob demanda, que está sempre atualizada.
