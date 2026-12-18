---
title: Enviar e monitorar mensagens transacionais
description: Saiba como enviar e monitorar mensagens transacionais
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 084607f6-47d8-40c0-89ba-bfbb88fc2e53
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lF4AHDlqHrKUs5Vp5ycT8aCX-EzMzJG5mdULfZIl0ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '854'
ht-degree: 49%
---
# Enviar e monitorar mensagens transacionais {#delivery-execution}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como enviar e monitorar mensagens transacionais, usar os relatórios do Centro de Mensagens e monitorar limites para controlar a atividade e suavizar a execução das instâncias de execução.

>[!ENDSHADEBOX]

## Enviar mensagens{#send-transactional-msg}

Quando o enriquecimento estiver concluído e um template do delivery estiver vinculado ao evento, o delivery será enviado da instância de execução.

>[!NOTE]
>
>As mensagens transacionais são priorizadas sobre qualquer outro delivery.

Todas as entregas são agrupadas na pasta **[!UICONTROL Administration > Production > Message Center > Default > Deliveries]**.

Por padrão, elas são classificadas em subpastas por mês de entrega. Isso pode ser alterado nas propriedades do template de mensagem.

## Monitorar mensagens {#monitor-transactional-msg}

Para monitorar as mensagens transacionais, verifique os [logs da entrega](send.md).

As entregas transacionais enviadas da instância de execução são sincronizadas de volta à instância de controle por meio de um fluxo de trabalho técnico (**[!UICONTROL Message Center execution instance]**) que é executado a cada hora.

>[!NOTE]
>
>As entregas acumulam semanalmente os eventos com base na atualização mais recente do evento, e não na data de criação do evento. Portanto, ao extrair logs da entrega de mensagens transacionais da instância de controle, a ID da entrega associada a cada ID de log da entrega pode mudar com o tempo, conforme o log é atualizado (por exemplo, quando uma rejeição de entrada é recebida para o evento).

<!--
To monitor the activity and running of the execution instance(s), see [Transactional messaging reports](transactional-messaging-reports.md).
-->

## Relatórios{#reporting-transactional-msg}

O Adobe Campaign oferece vários relatórios que permitem controlar a atividade e suavizar a execução das instâncias de execução.

É possível acessar esses relatórios do Message Center na guia **[!UICONTROL Reports]**&#x200B;**da instância de controle**.

![Página de relatórios globais na guia Relatórios com os três relatórios do Centro de Mensagens destacados](assets/mc-reports.png)

### Histórico de eventos do Centro de mensagens {#history-events}

O relatório **[!UICONTROL Message Center event history]** exibe uma visão geral da atividade do módulo do Centro de Mensagens, ou seja, o número de eventos processados e entregues como mensagens transacionais.

Quando o relatório é aberto, as informações exibidas por padrão coincidem com a taxa de mensagens transacionais enviadas com êxito. Para exibir mais níveis, abra os vários nós e coloque o cursor no nível apropriado para selecioná-lo.

Você pode exibir os dados específicos para cada tipo de evento, por período de tempo. A coluna **[!UICONTROL Events]** corresponde ao número de eventos recebidos por instância de controle. O número de eventos transformados em mensagens transacionais personalizadas é detalhado na coluna **[!UICONTROL Sent]**.


### Tempo de processamento do Centro de mensagens {#processing-time}

O relatório **[!UICONTROL Message Center processing time]** exibe os principais indicadores relacionados à fila em tempo real. Este relatório também pode ser acessado através da guia **[!UICONTROL Monitoring]** na instância de controle.

![Relatório de tempo de processamento do Centro de Mensagens com filtros de canal, instância e período, indicadores e gráfico](assets/mc-processing-time-report.png)

Você pode exibir estatísticas globais ou aquelas relativas a uma instância de execução específica. Você também pode filtrar os dados por canal e por um período específico.

Os indicadores exibidos na seção **[!UICONTROL Indicators over the period]** são calculados sobre o período selecionado:

* **[!UICONTROL Average queuing time]**: o tempo médio que processou eventos com êxito no Centro de Mensagens. Somente o tempo de processamento é levado em conta.
* **[!UICONTROL Average message sending time (s)]**: o tempo médio que processou eventos com êxito no Centro de Mensagens. Somente o tempo de entrega mta é levado em conta.
* **[!UICONTROL Average processing time (s)]**: o tempo médio que processou eventos com êxito no Centro de Mensagens. O cálculo leva em conta o tempo do processamento e o tempo de envio mta.
* **[!UICONTROL Maximum number of queued events]**: número máximo de eventos presentes na fila do Centro de Mensagens em um determinado momento.
* **[!UICONTROL Minimum number of queued events]**: número mínimo de eventos presentes na fila do Centro de Mensagens em um determinado momento.
* **[!UICONTROL Average number of queued events]**: número médio de eventos presentes na fila do Centro de Mensagens em um determinado momento.

>[!NOTE]
>
>Os limites de indicador de aviso (laranja) e de alerta (vermelho) podem ser configurados no assistente de implantação do Adobe Campaign. Consulte [Monitorar limites](#thresholds).



### Nível de serviço do Centro de mensagens {#service-level}

O relatório **[!UICONTROL Message Center service level]** exibe as estatísticas de entrega relacionadas às mensagens transacionais, bem como o detalhamento de erros. Você pode clicar em um tipo de erro para exibir os detalhes.

Este relatório também pode ser acessado através da guia **[!UICONTROL Monitoring]** na instância de controle.

Você pode exibir estatísticas globais ou aquelas relativas a uma instância de execução específica. Você também pode filtrar os dados por canal e por um período específico.

Os indicadores exibidos na seção **[!UICONTROL Indicators over the period]** são calculados sobre o período selecionado:

* **[!UICONTROL Incoming (throughput event/h)]**: número médio de horas de eventos inseridos na fila do Centro de Mensagens.
* **[!UICONTROL Incoming (event vol)]**: número de eventos inseridos na fila do Centro de Mensagens.
* **[!UICONTROL Outgoing (throughput msg/h)]**: número médio de horas de eventos de saída bem-sucedidos do Centro de Mensagens (enviados por uma entrega).
* **[!UICONTROL Outgoing (msg vol)]**: número de eventos de saída bem-sucedidos do Centro de Mensagens (enviados por uma entrega).
* **[!UICONTROL Average sending time (seconds)]**: tempo médio gasto no Centro de Mensagens para eventos processados com êxito. O cálculo leva em conta o tempo do processamento e o tempo de envio mta.
* **[!UICONTROL Error rate]**: número de eventos com erros comparados ao número de eventos que entraram na fila do Centro de Mensagens. Os erros a seguir são levados em conta: erro de roteamento, evento expirado (evento que está na fila por muito tempo), erro de entrega, ignorado pela entrega (quarentena, etc.).

>[!NOTE]
>
>Os limites de indicador de aviso (laranja) e de alerta (vermelho) podem ser configurados no assistente de implantação do Adobe Campaign. Consulte [Monitorar limites](#thresholds).

### Monitorar limites {#thresholds}

Você pode configurar os limites de aviso (laranja) e de alerta (vermelho) dos indicadores que aparecem nos relatórios de **nível de serviço do Centro de Mensagens** e **tempo de processamento do Centro de Mensagens**.

Para fazer isso, siga as etapas abaixo:

1. Abra o assistente de implantação na **instância de execução** e navegue até a página **[!UICONTROL Message Center]**.
1. Use as setas para modificar os limites.

   ![Assistente de configuração do Centro de Mensagens com configurações da instância de execução e limites de aviso e alerta](assets/mc-thresholds.png)
