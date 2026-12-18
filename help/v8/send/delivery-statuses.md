---
title: Status de entrega
description: Saiba mais sobre os status disponíveis no painel da entrega
feature: Monitoring, Deliverability
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 90f2b7b2-db9e-42aa-aef2-e90aee5d208e
TQID: 'https://experienceleague.adobe.com/raVVeGP6V9mukXOtwg84UsZWpPpQsP3v9jpluSpQ6ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '606'
ht-degree: 56%
---
# Status de entrega {#delivery-statuses}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como ler os status de entrega e descobrir por que uma entrega permanece no status Pendente, para que você possa monitorar se o envio foi bem-sucedido.

>[!ENDSHADEBOX]

Depois que uma entrega é enviada, o painel da entrega exibe um status que permite monitorar se o envio foi bem sucedido. Os possíveis status estão detalhados na seção abaixo.

![Resumo do painel de entrega com o campo Status realçado, mostrando Concluído e a data de término](assets/delivery-status.png)

Para obter mais detalhes sobre as diferentes falhas de entrega que podem ser encontradas e como resolvê-las, consulte [Noções básicas sobre falhas de entrega](delivery-failures.md).

**Tópicos relacionados:**

* [Enviar e monitorar emails](send.md)
* [Entender as falhas de entrega](delivery-failures.md)
* [Introdução à capacidade de entrega](about-deliverability.md)

## Lista de status de entrega {#list-delivery-statuses}

<table> 
 <thead> 
  <tr> 
   <th> Status<br /> </th> 
   <th> Definições e soluções<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Sent<br /> </td> 
   <td> A entrega foi enviada corretamente ao provedor de mensagens (mas o destinatário não a recebeu necessariamente).<br /> </td> 
  </tr> 
  <tr> 
   <td> Ignorado<br /> </td> 
   <td> A entrega não foi enviada ao destinatário devido a um erro no endereço. Ele estava na inclui na lista de bloqueios, em quarentena, não fornecido ou duplicado. <br /> </td> 
  </tr> 
  <tr> 
   <td> Failed<br /> </td> 
   <td> A entrega não conseguiu alcançar o destinatário devido a um endereço inválido ou a uma caixa de entrada cheia, por exemplo. Também pode ser um problema com blocos de personalização, pois esses blocos podem gerar erros quando os esquemas não correspondem ao mapeamento da entrega. Consulte <a href="delivery-failures.md" target="_blank">Conhecendo as falhas de entrega</a><br /> </td> 
  </tr>
  <tr> 
   <td> Pending<br /> </td> 
   <td> A entrega está pronta para ser enviada e será processada pelo servidor de entrega (MTA). Consulte <a href="#pending-status" target="_blank">Status pendente</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> Not applicable<br /> </td> 
   <td> A entrega foi levada em conta pelo servidor (MTA), mas não foi processada.<br /> </td> 
  </tr>  
  <tr> 
   <td> Delivery canceled<br /> </td> 
   <td> A entrega foi cancelada por um operador.<br /> </td> 
  </tr> 
  <tr> 
   <td> Levado em consideração pelo provedor de serviço<br /> </td> 
   <td> Para entregas por SMS, o provedor de serviços SMS recebeu a entrega.<br /> Para deliveries de email, a mensagem foi repassada com êxito do Campaign para o MTA (Mail Transfer Agent, agente de transferência de correspondência).</td> 
  </tr> 
  <tr> 
   <td> Recebido no dispositivo móvel<br /> </td> 
   <td> O destinatário recebeu o SMS em seu dispositivo móvel.<br /> </td> 
  </tr>
  <tr> 
   <td> Sent to the service provider<br /> </td> 
   <td> O delivery foi enviado para o provedor de serviços SMS, mas ainda não foi recebido.<br />
   </td> 
  </tr> 
  <tr> 
   <td> Prepared<br /> </td> 
   <td> Status intermediário usado somente para conectores externos como o canal móvel. Ele segue o status "Pendente" e é o conector externo que determinará o status seguinte.<br /> </td> 
  </tr> 
 </tbody> 
</table>

Para saber como otimizar a capacidade de entrega dos emails do Adobe Campaign, consulte [Introdução à capacidade de entrega no Campaign](about-deliverability.md). Para obter informações mais detalhadas sobre a capacidade de entrega, consulte o [Manual de práticas recomendadas de capacidade de entrega da Adobe](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/introduction.html?lang=pt-BR).

## Status pendente {#pending-status}

Após confirmar a entrega, você pode ver que o status da entrega é **[!UICONTROL Pending]**. Esse status significa que o processo de execução está aguardando a disponibilidade de alguns recursos.

O status **[!UICONTROL Pending]** pode significar que a sua entrega foi agendada e está pendente até a data especificada. Para obter mais informações, consulte a seção [Agendar envio de entrega](configure-and-send.md#schedule-delivery-sending).

Se a entrega não estiver sendo enviada e o status permanecer **[!UICONTROL Pending]**, poderá ser devido a:

* **Muitas campanhas em execução simultaneamente**

  O limite de campanhas simultâneas é definido na opção **[!UICONTROL NmsOperation_LimitConcurrency]**. O valor padrão é 10.

  Como usuário do Managed Cloud Services, você pode trabalhar com o Adobe para ajustar esse limite, se necessário. Saiba mais sobre opções na [documentação do Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=pt-BR){target="_blank"}.

* **Problemas de disponibilidade de recursos**

  O MTA (Message Transfer Agent) pode estar aguardando a disponibilização de recursos antes de processar o delivery.

>[!NOTE]
>
>Como usuário do Campaign v8 Managed Cloud Services, a infraestrutura do MTA é monitorada e gerenciada pela Adobe. Se você tiver problemas persistentes com entregas pendentes, entre em contato com o Atendimento ao cliente da Adobe.

**Tópicos relacionados:**

* [Enviar e monitorar emails](send.md#email-monitoring)
* [Entender as falhas de entrega](delivery-failures.md)
* [Monitorar o ambiente do Campaign](../start/monitor.md#monitor-deliveries)
