---
title: Coletar e processar eventos
description: Saiba como as mensagens transacionais do Campaign coletam e processam eventos
feature: Transactional Messaging
role: User
level: Intermediate
exl-id: c1deb0a1-aeba-4813-b674-a6a164b98b02
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/Vg4aM-iHsB0c8MagdCuYkyseUBaN-T252-Lk9P5klB8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '777'
ht-degree: 47%
---
# Processamento de evento {#event-processing}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como coletar eventos de mensagens transacionais, transferi-los para um modelo, verificar o status do evento e reciclar eventos para poder entregar uma mensagem personalizada a cada destinatário direcionado.

>[!ENDSHADEBOX]

No contexto de mensagens transacionais, um evento é gerado por um sistema de informações externo e enviado ao Adobe Campaign através dos métodos **[!UICONTROL PushEvent]** e **[!UICONTROL PushEvents]**. Estes métodos estão descritos em [Entender a descrição do evento](event-description.md).

Esse evento contém dados vinculados ao evento, como:

* seu [tipo](transactional.md#create-event-types): confirmação de pedido, criação de conta em um site etc.,
* o endereço de e-mail ou o número de telefone,
* quaisquer outras informações para enriquecer e personalizar a mensagem transacional antes do delivery: informações de contato do cliente, idioma da mensagem, formato do email, etc.

Exemplo de dados do evento:

![Exemplo de XML de evento: atributos de dados de evento (tipo, email, origem) e dados de evento personalizados no elemento ctx](assets/mc-event-request.png)

Para processar eventos de mensagens transacionais, as seguintes etapas são aplicadas na(s) instância(s) de execução:

1. [Coleção de eventos](#event-collection)
1. [Transferência de evento para um modelo de mensagem](#routing-towards-a-template)
1. Enriquecimento de evento com dados de personalização
1. [Execução da entrega](delivery-execution.md)
1. [Reciclagem de eventos](#event-recycling) cuja entrega vinculada falhou (por meio de um fluxo de trabalho do Adobe Campaign)

Depois que todas as etapas forem atingidas, cada recipient direcionado receberá uma mensagem personalizada.

## Coletar eventos {#event-collection}

Eventos gerados pelo sistema de informações podem ser coletados usando dois modos:

* Chamadas para métodos SOAP permitem que você envie eventos por push no Adobe Campaign: o método PushEvent permite enviar um evento de cada vez, o método PushEvents permite enviar vários de uma vez. [Saiba mais](event-description.md).

* A criação de um fluxo de trabalho permite recuperar eventos importando arquivos ou por meio de um gateway SQL, com o módulo [Federated Data Access](../connect/fda.md).

Depois que são coletados, os eventos são divididos por workflows técnicos entre as filas em tempo real e em lote das instâncias de execução enquanto aguardam a vinculação a um [modelo de mensagem](transactional-template.md).

![Pastas do Centro de Mensagens na instância de execução: Eventos em tempo real e Eventos em lote na pasta Padrão](assets/mc-event-queues.png)

>[!NOTE]
>
>Na instância de execução, as pastas **[!UICONTROL Real time events]** ou **[!UICONTROL Batch events]** não devem ser definidas como visualizações, pois isso pode causar problemas de direito de acesso. Para obter mais informações sobre como configurar uma pasta como modo de exibição, consulte [Transformar uma pasta em modo de exibição](../audiences/folders-and-views.md#turn-a-folder-to-a-view).

## Transferir um evento para um modelo {#event-to-template}

Depois que o modelo de mensagem é publicado nas instâncias de execução, dois modelos são gerados automaticamente: um para ser vinculado a um evento em tempo real e outro para ser vinculado a um evento em lote.

A etapa de roteamento consiste em vincular um evento ao modelo de mensagem apropriado, com base:

* O tipo de evento especificado nas propriedades do próprio evento:

  ![XML de evento em lote com o atributo de tipo de evento definido como purchase_order](assets/event-type-sample.png)

* O tipo de evento especificado nas propriedades do modelo de mensagem:

  ![Assistente de modelo de mensagem com a lista Tipo de evento mostrando purchase e purchase_def](assets/event-type-select.png)

Por padrão, o roteamento é baseado nas seguintes informações:

* O tipo de evento
* O canal a ser usado (por padrão: email)
* O modelo da entrega mais recente, com base na data da publicação

## Verificar status do evento {#event-statuses}

Todos os eventos processados são agrupados em um único modo de exibição, na pasta **Histórico de eventos** ou no Explorer. Eles podem ser categorizados por tipo de evento ou por **status**.

Os possíveis status são:

* **Pendente**

  * Um evento pendente pode ser um evento que acabou de ser coletado e que ainda não foi processado. A coluna **[!UICONTROL Number of errors]** mostra o valor 0. O modelo de email ainda não foi vinculado.
  * Um evento pendente também pode ser um evento processado, mas cuja confirmação está incorreta. A coluna **[!UICONTROL Number of errors]** mostra um valor que não é 0. Para saber quando esse evento será processado novamente, consulte a coluna **[!UICONTROL Process requested on]**.

* **Entrega pendente**
O evento foi processado e o template do delivery está vinculado. A entrega do email está pendente e o processo de entrega clássico é aplicado. Para obter mais informações, é possível abrir a entrega.
* **Enviado**, **Ignorado** e **Erro de entrega**
Esses status de entrega são recuperados por meio do fluxo de trabalho **updateEventsStatus**. Para obter mais informações, você poderá abrir a entrega relevante.
* **Evento não coberto**
Falha na fase de roteamento de mensagens transacionais. Por exemplo, o Adobe Campaign não encontrou o email que atua como modelo para o evento.
* **Evento expirado**
O número máximo de tentativas de envio foi atingido. O evento é considerado nulo.

## Reciclar eventos {#event-recycling}

Se a entrega de uma mensagem em um canal específico falhar, o Adobe Campaign poderá reenviar a mensagem usando um canal diferente. Por exemplo, se uma entrega no canal SMS falhar, a mensagem será reenviada usando o canal de email.

Para fazer isso, é necessário configurar um fluxo de trabalho que recrie todos os eventos com o status **Delivery error** e atribuir um canal diferente a eles.

>[!CAUTION]
>
>Essa etapa só poderá ser executada usando um fluxo de trabalho e, portanto, é reservada a usuários experts. Para obter mais informações, entre em contato com o executivo da sua conta da Adobe.
