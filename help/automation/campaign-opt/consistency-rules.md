---
product: campaign
title: Regras de consistência
description: Regras de consistência
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: dcb4ffcf-71e5-48a2-b0f7-42915a599652
TQID: 'https://experienceleague.adobe.com/KaybpQFNgtTiMgQOWX0-bNqPEMeWGWR8vb6qjZzr63k'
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
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '988'
ht-degree: 62%
---
# Regras de consistência{#consistency-rules}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar regras de tipologia de capacidade, definir a carga máxima e excluir mensagens em excesso para evitar sobrecarga na plataforma relacionada à entrega de mensagens.

>[!ENDSHADEBOX]

O Adobe Campaign garante comunicações consistentes graças a um conjunto de regras contidas nas tipologias de campanha. Seu objetivo é controlar as entregas enviadas aos destinatários, como volume, natureza, relevância etc.

As regras de **Capacidade** podem evitar sobrecarga na plataforma relacionada com a entrega de mensagens. Como exemplo, as ofertas especiais que contêm um link de download não devem ser enviadas para muitas pessoas de uma só vez, para evitar a saturação do servidor; as campanhas por telefone não devem exceder a capacidade de processamento das centrais de atendimento etc.

## Controlar capacidade {#control-capacity}

Antes de enviar mensagens, você precisa garantir que sua organização tenha a capacidade (infraestrutura física) para processar o delivery, as respostas que o delivery pode gerar (mensagens de entrada) e o número de chamadas a serem feitas para entrar em contato com assinantes (capacidade de processamento da central de chamadas), por exemplo.

Para fazer isso, crie **[!UICONTROL Capacity]** regras de tipologia.

No exemplo a seguir, criamos uma regra de tipologia para uma campanha de fidelidade por telefone. Restringimos o número de mensagens a 20 por dia, ou seja, a capacidade diária de processamento de uma central de chamadas. Uma vez que a regra tenha sido aplicada a duas entregas, poderemos monitorar o consumo por meio de logs.

Para projetar uma nova regra de capacidade, siga as etapas abaixo:

1. Na pasta **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]**, clique em **[!UICONTROL New]**.
1. Selecione um tipo de regra **[!UICONTROL Capacity]**.

   ![Tela de criação da regra de tipologia com a opção Capacidade selecionada na lista suspensa Tipo de regra.](assets/campaign_opt_create_capacity_01.png)

1. Na guia **[!UICONTROL Capacity]**, crie as linhas de disponibilidade: no nosso exemplo, há períodos durante os quais as chamadas podem ser feitas. Selecione um período de 24 horas e insira 150 na quantidade inicial, o que significa que a central de chamadas é capaz de atender 150 chamadas por dia.

   ![Guia Capacidade com a caixa de diálogo Editar linha de disponibilidade para inserir a quantidade inicial, final e inicial.](assets/campaign_opt_create_capacity_02.png)

   >[!NOTE]
   >
   >As linhas de disponibilidade são somente para fins de informação. Se você precisar excluir mensagens quando o limite de capacidade for atingido, consulte [Excluir mensagens quando o limite de capacidade for atingido](#exclude-messages-when-capacity-limit-reached).

1. Associe esta regra a uma tipologia e, em seguida, faça referência à tipologia em sua entrega para aplicar essa regra de capacidade. Para obter mais informações, consulte [Aplicar uma tipologia a um delivery](apply-rules.md#apply-a-typology-to-a-delivery).
1. É possível monitorar o consumo a partir das guias de regra **[!UICONTROL Consumptions]** e **[!UICONTROL Capacity]**.

   Quando uma regra é usada em uma entrega, as colunas **[!UICONTROL Consumed]** e **[!UICONTROL Remaining]** fornecem informações sobre a carga, conforme mostrado abaixo:

   ![Guia Capacidade mostrando uma linha de disponibilidade com 150 quantidades iniciais, 200 Consumidas e -50 Restantes.](assets/campaign_opt_create_capacity_03.png)

   Para obter mais informações, consulte [esta seção](#monitor-consumption).

## Definir a carga máxima {#define-the-maximum-load}

Para definir a carga máxima, você precisa definir linhas de disponibilidade. Para fazer isso, duas opções estão disponíveis: você pode [criar manualmente uma ou mais linhas de disponibilidade](#add-availability-lines-one-by-one) ou criar intervalos de disponibilidade. A frequência desses períodos pode ser automatizada. [Saiba mais](#add-a-set-of-availability-lines).

### Adicionar linhas de disponibilidade uma por uma {#add-availability-lines-one-by-one}

Para criar uma linha de disponibilidade, clique no botão **[!UICONTROL Add]** e selecione **[!UICONTROL Add an availability line]**. Insira o período de disponibilidade e a carga disponível.

![Caixa de diálogo Editar linha de disponibilidade aberta a partir do botão Adicionar, com campos de quantidade inicial, final e inicial.](assets/campaign_opt_create_capacity_02.png)

Adicione quantas linhas forem necessárias para atender a capacidade de processamento.

### Adicione um conjunto de linhas de disponibilidade {#add-a-set-of-availability-lines}

Para definir os períodos de disponibilidade por um tempo determinado, clique no botão **[!UICONTROL Add]** e selecione a opção **[!UICONTROL Add a set of availability lines]**. Indique uma duração para cada período e o número de períodos a serem criados.

Para automatizar a frequência de criação de página, clique no botão **[!UICONTROL Change]** e defina o cronograma do período.

![Editar caixa de diálogo de linha de disponibilidade com Adicionar um conjunto de linhas de disponibilidade selecionadas e o botão Alterar para agendamento.](assets/campaign_opt_create_capacity_07.png)

Por exemplo, vamos definir um agendamento para criar períodos de disponibilidade para todos os dias de trabalho com uma taxa de 10 chamadas por hora entre as 9h e as 17h. Para fazer isso, siga as etapas abaixo:

1. Selecione o tipo de periodicidade e os dias e horas durante o qual é válido:

   ![Agendar página Período de validade do assistente de edição com datas Válido de e Para selecionadas de um calendário.](assets/campaign_opt_create_capacity_08.png)

1. Indique as datas de validade:

   ![Página Período de validade do assistente de edição de agendamentos com a data de validade final sendo selecionada de um calendário.](assets/campaign_opt_create_capacity_09.png)

1. Verifique o agendamento antes de aprovar:

   ![Página Resumo do assistente de edição de agendamento com a descrição do agendamento e a lista de horários de inicialização antes da Conclusão.](assets/campaign_opt_create_capacity_10.png)

O fluxo de trabalho **[!UICONTROL Forecasting]** cria automaticamente todas as linhas correspondentes.

![Guia Capacidade da regra da Central de Atendimento listando as linhas de disponibilidade criadas automaticamente pelo agendamento.](assets/campaign_opt_create_capacity_12.png)

>[!NOTE]
>
>Recomendamos a criação de linhas de disponibilidade por meio de importações de arquivo. Esta guia permite visualizar e verificar linhas de consumo.

## Excluir mensagens quando o limite de capacidade for atingido {#exclude-messages-when-capacity-limit-reached}

As linhas de disponibilidade são somente para fins de informação. Para excluir mensagens em excesso, marque a opção **[!UICONTROL Exclude from the target messages in excess of capacity]**. Isso evita que a capacidade seja excedida. Para a mesma população que no exemplo anterior, o consumo e a capacidade restantes não devem exceder a quantidade inicial:

![Guia Capacidade com Excluir das mensagens de destino além da capacidade selecionada: 100 consumidas, 50 restantes.](assets/campaign_opt_create_capacity_04.png)

O número máximo de mensagens que podem ser processadas é dividido uniformemente no intervalo de disponibilidade definido. Isso é particularmente relevante para centrais de atendimento, pois seu número máximo de chamadas por dia é limitado. No caso de entregas de email, a opção **[!UICONTROL Do not limit instantaneous delivery capacity]** permite ignorar esse intervalo de disponibilidade e enviar seus emails ao mesmo tempo.

![Guia Capacidade com Não limitar a capacidade de entrega instantânea selecionada, mostrando 150 consumidos e 0 restantes.](assets/campaign_opt_create_capacity_05.png)

>[!NOTE]
>
>No caso de uma sobrecarga, as mensagens salvas serão selecionadas de acordo com a fórmula definida nas propriedades da entrega.

![Guia Tipologia de propriedades de entrega com configurações de Capacidade: capacidade do canal da central de atendimento e fórmula de importância.](assets/campaign_opt_create_capacity_06.png)

## Monitorar consumo {#monitoring-consumption}

Por padrão, as regras de capacidade são somente para fins de indicação. Selecione a opção **[!UICONTROL Exclude messages in excess of capacity from the target]** para impedir que a carga definida seja excedida. Nesse caso, as mensagens em excesso serão excluídas automaticamente das entregas usando essa regra de tipologia.

Para monitorar o consumo, visualize os valores exibidos na coluna **[!UICONTROL Consumed]** da guia **[!UICONTROL Capacity]** na regra de tipologia.

![Guia Capacidade com a opção de exclusão selecionada, mostrando 100 Consumidos e 50 Restantes de 150 quantidades iniciais.](assets/campaign_opt_create_capacity_04.png)

Para exibir linhas de consumo, clique na guia **[!UICONTROL Consumptions]** na regra.
