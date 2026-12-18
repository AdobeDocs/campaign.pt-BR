---
title: Gerenciamento de quarentenas no Campaign
description: Entender o gerenciamento de quarentenas no Adobe Campaign
feature: Profiles, Monitoring
role: User, Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 220b7a88-bd42-494b-b55b-b827b4971c9e
TQID: 'https://experienceleague.adobe.com/Qn4CWccz3NcanKq9l-Awt0N9JiVzWoyPMxhqs9TrOVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1456'
ht-degree: 29%
---
# Quarentena {#quarantine-management}

>[!BEGINSHADEBOX]

**Na página:** saiba como a quarentena difere da inclui na lista de bloqueios, por que um email, telefone ou dispositivo está em quarentena e como acessar e remover endereços em quarentena para evitar que você seja adicionado à pesquisa por provedores de acesso à Internet.

>[!ENDSHADEBOX]

O Adobe Campaign gerencia uma lista de endereços em quarentena para canais online (email, SMS, notificação por push). Alguns provedores de acesso à Internet consideram automaticamente emails como spam se a taxa de endereços inválidos for muito alta. A quarentena, portanto, evita que você seja adicionado ao arquivo por esses provedores. Além disso, a quarentena ajuda a reduzir os custos de envio de SMS, excluindo números de telefone incorretos das entregas.

Quando o endereço ou número de telefone está em quarentena, os recipients são excluídos do target durante a análise de delivery: você não poderá enviar mensagens de marketing, incluindo emails de fluxo de trabalho automatizado, para esses contatos. Se esses endereços em quarentena também estiverem presentes em listas, eles serão excluídos ao enviar para essas listas. Um endereço de email pode ser colocado em quarentena, por exemplo, quando a caixa de entrada estiver cheia, se o endereço não existir ou se o servidor de email não estiver disponível.

<!--For more on best practices to secure and optimize your deliveries, refer to [this page](../start/delivery-best-practices.md).-->

## Quarentena versus inclui na lista de bloqueios

A **Quarentena** se aplica somente a um **endereço**, um **número de telefone** ou um **token de dispositivo**, mas não ao próprio perfil. Por exemplo, um perfil cujo endereço de email esteja em quarentena pode atualizar seu perfil e inserir um novo endereço, podendo então ser direcionado em ações de entrega novamente. Da mesma forma, se dois perfis tiverem o mesmo número de telefone, ambos serão afetados se o número estiver em quarentena. Os endereços em quarentena ou os números de telefone são exibidos nos [logs de exclusão](#delivery-quarantines) (para uma entrega) ou na [lista de quarentena](#non-deliverable-bounces) (para toda a plataforma).

>[!NOTE]
>
>Quando os destinatários relatam sua mensagem como spam ou respondem a uma mensagem SMS com uma palavra-chave como &quot;PARAR&quot;, seu endereço ou número de telefone ficam em quarentena como **[!UICONTROL Denylisted]**. Seu perfil é atualizado adequadamente.

Por outro lado, **perfis** podem estar no **incluo na lista de bloqueios**, como depois de um cancelamento de inscrição (recusa), para um determinado canal: isso implica que eles não são mais direcionados por nenhuma entrega. Como consequência, se um perfil no canal tiver dois endereços de email, ambos os endereços serão excluídos do delivery. Você pode verificar se um perfil está na lista de bloqueios de um ou mais canais na seção **[!UICONTROL No longer contact]** da guia **[!UICONTROL General]** do perfil. [Saiba mais](../audiences/view-profiles.md)

>[!NOTE]
>
>Os recipients não inscritos por meio do método [&quot;mailto&quot; List-Unsubscribe](https://experienceleague.adobe.com/pt-br/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations#mailto-list-unsubscribe){target="_blank"} não são enviados para quarentena. Eles têm a assinatura cancelada do [serviço](../start/subscriptions.md) associado à entrega ou são enviados para o arquivo (visível na seção **[!UICONTROL No longer contact]** do perfil) se nenhum serviço tiver sido definido para a entrega.

<!--For the mobile app channel, device tokens are quarantined.-->

## Por que um email, telefone ou dispositivo é enviado para quarentena? {#quarantine-reason}

O Adobe Campaign gerencia a quarentena de acordo com o tipo de falha do delivery e seu motivo. Elas são atribuídas durante a qualificação da mensagem de erro. Saiba mais sobre o gerenciamento de falha de entrega [nesta página](delivery-failures.md).

Dois tipos de erros podem ser capturados:

* **Erro grave**: o endereço de email, o número de telefone ou o dispositivo é enviado imediatamente para quarentena.
* **Erro leve**: erros suaves incrementam um contador de erros e podem colocar em quarentena um email, número de telefone ou token de dispositivo. O Campaign executa [tentativas](delivery-failures.md#retries): quando o contador de erros atinge o limite, o endereço, o número de telefone ou o token do dispositivo são colocados em quarentena. [Saiba mais](delivery-failures.md#retries).

Na lista de endereços em quarentena, o campo **[!UICONTROL Error reason]** indica por que o endereço selecionado foi colocado em quarentena. [Saiba mais](#non-deliverable-bounces).


Se um usuário qualificar um email como spam, a mensagem será automaticamente redirecionada para uma caixa de entrada técnica gerenciada pela Adobe. Em seguida, o endereço de email do usuário será enviado automaticamente para quarentena com o status **[!UICONTROL Denylisted]**. Esse status se refere apenas ao endereço. O perfil não é incluído na lista de bloqueio para que o usuário continue recebendo mensagens SMS e notificações por push. Saiba mais sobre loops de comentários no [Guia de práticas recomendadas de entrega](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=pt-BR#feedback-loops){target="_blank"}.

>[!NOTE]
>
>A quarentena no Adobe Campaign diferencia maiúsculas de minúsculas. Certifique-se de importar endereços de email em letras minúsculas, para que não sejam redirecionados posteriormente.

## Gerenciamento de erros leves {#soft-error-management}

Ao contrário de erros graves, os erros suaves não enviam um endereço para quarentena imediatamente, mas incrementam um contador de erros. Quando o contador de erros atinge o limite, o endereço é colocado em quarentena. Saiba mais sobre tentativas e tipos de erro em [Noções básicas sobre falhas de entrega](delivery-failures.md).

O contador de erros será reinicializado se o último erro significativo ocorrer há mais de 10 dias. O status do endereço é alterado para **[!UICONTROL Valid]** e excluído da lista de quarentenas pelo fluxo de trabalho **[!UICONTROL Database cleanup]**. [Saiba mais sobre fluxos de trabalho técnicos](../config/workflows.md).

## Acessar endereços em quarentena {#access-quarantined-addresses}

Os endereços em quarentena podem ser exibidos para um delivery específico ou para a plataforma inteira.

### Quarentenas para uma entrega{#delivery-quarantines}

Os endereços em quarentena são listados durante a fase de preparação do delivery, nos logs do delivery do painel de delivery.

Para cada entrega, você também pode verificar o relatório **[!UICONTROL Delivery summary]**: ele mostra o número de endereços em quarentena no público-alvo da entrega e exibe:

* O número de endereços colocados em quarentena durante a análise de entrega,
* O número de endereços colocados em quarentena após a ação de entrega.

Saiba mais sobre relatórios de entrega em [Introdução às ferramentas de relatório do Adobe Campaign](../reporting/gs-reporting.md).

### Endereços não entregues e rejeitados{#non-deliverable-bounces}

Para exibir a lista de endereços em quarentena **para toda a plataforma**, os administradores do Campaign podem navegar até **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]**. Esta seção lista os elementos colocados em quarentena para os canais de **email**, **SMS** e **Notificação por push**.

![Registro de endereço em quarentena com status de Quarentena, motivo do erro, texto do erro e ação de entrega](assets/tech-quarantine.png)

>[!NOTE]
>
>O número de quarentenas aumenta com o tempo. Por exemplo, se o tempo de vida de um endereço de email for considerado três anos e a tabela de destinatários aumentar em 50% todo ano, o aumento da quarentena poderá ser calculado da seguinte maneira:
>
>Fim do Ano 1: (1&#42;0,33)/(1+0,5)=22%.
>
>Fim do ano 2: ((1,22&#42;0,33)+0,33)/(1,5+0,75)=32,5%.

Além disso, o relatório interno **[!UICONTROL Non-deliverables and bounces]**, disponível na seção **Relatórios** desta home page, exibe informações sobre os endereços em quarentena, os tipos de erro encontrados e um detalhamento de falha por domínio. Você pode filtrar os dados de um delivery específico ou personalizar este relatório conforme necessário.

Saiba mais sobre endereços rejeitados no [Manual de práticas recomendadas de capacidade de entrega](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/metrics-for-deliverability/bounces.html?lang=pt-BR){target="_blank"}.

### Endereço de email na quarentena {#quarantined-recipient}

Você pode consultar o status do endereço de email de qualquer recipient.

Para fazer isso, selecione o perfil do destinatário e clique na guia **[!UICONTROL Deliveries]**. Para todos os deliveries para esse recipient, você pode descobrir se o endereço falhou, estava em quarentena durante a análise etc.

Para cada pasta, você pode exibir apenas os recipients cujo endereço de email está em quarentena, com o filtro integrado **[!UICONTROL Quarantined email address]**, conforme abaixo:

![Menu Filtros da lista de destinatários com o filtro interno Endereço de email em quarentena realçado](assets/quarantine-filter.png)


## Remover um endereço em quarentena {#remove-a-quarantined-address}

### Atualizações automáticas {#unquarantine-auto}

Os endereços que correspondem a condições específicas são excluídos automaticamente da lista de quarentena pelo fluxo de trabalho interno **[!UICONTROL Database cleanup]**.

Os endereços são removidos automaticamente da lista de quarentena nos seguintes casos:

* Os endereços em um status **[!UICONTROL With errors]** serão removidos da lista de quarentena após uma entrega bem-sucedida.
* Os endereços em um status **[!UICONTROL With errors]** serão removidos da lista de quarentena se o último retorno de erro tiver ocorrido há mais de 10 dias. Para obter mais informações sobre o gerenciamento de erros leves, consulte [Gerenciamento de erros leves](#soft-error-management).
* Os endereços em um status **[!UICONTROL With errors]** que tiverem retornado com o erro **[!UICONTROL Mailbox full]** serão removidos da lista de quarentena após 30 dias.

O status muda então para **[!UICONTROL Valid]**.

>[!CAUTION]
>
>Os destinatários com um endereço em um status **[!UICONTROL Quarantine]** ou **[!UICONTROL Denylisted]** nunca serão removidos, mesmo se receberem um email.

### Atualizações manuais {#unquarantine-manual}

Você também pode remover manualmente um endereço da lista da quarentena. Para remover manualmente um endereço da quarentena, você pode alterar seu status para **[!UICONTROL Valid]** no nó **[!UICONTROL Administration > Campaign Management > Non deliverables Management > Non deliverables and addresses]**.

![Registro de endereço com a lista suspensa Status aberta e o status Válido selecionado para removê-lo da quarentena](assets/tech-quarantine-status.png)

### Atualizações em massa {#unquarantine-bulk}

Talvez seja necessário executar atualizações em massa na lista de quarentena em situações específicas, como uma interrupção do ISP durante a qual os emails são marcados incorretamente como rejeições porque não podem ser entregues com êxito ao recipient.

Para executar uma atualização em massa:

1. Crie um fluxo de trabalho e adicione uma consulta à tabela de quarentena (**[!UICONTROL nms:address]**) para filtrar os destinatários afetados
2. Use as condições de consulta para identificar endereços que devem ser removidos da quarentena, como:
   * **Domínio de email (@domain)** é igual ao(s) domínio(s) de ISP afetado(s)
   * **Atualizar status (@lastModified)** dentro do período de interrupção
   * **Status (@status)** igual ao status de quarentena
3. Adicione uma atividade **[!UICONTROL Update data]** para definir o status do endereço como **[!UICONTROL Valid]**

Os endereços serão removidos automaticamente da lista de quarentena pelo fluxo de trabalho **[!UICONTROL Database cleanup]** e poderão ser incluídos em deliveries futuros.

## Tópicos relacionados

* [Noções básicas sobre falhas de entrega](delivery-failures.md) - Saiba mais sobre os diferentes tipos de falhas de entrega e como o Campaign lida com rejeições
* [Monitorar entregas](delivery-dashboard.md) - Acesse logs de entrega e monitore o desempenho da entrega
* [Práticas recomendadas de entrega](../start/delivery-best-practices.md) - Práticas recomendadas para manter uma boa capacidade de entrega e evitar a quarentena

