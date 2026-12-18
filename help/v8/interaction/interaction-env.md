---
title: Trabalhar com ambientes de interação do Campaign
description: Saiba como criar ambientes para a Interação do Campaign
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 31f38870-1781-4185-9022-d4fd6a31c94a
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/SQgbIgxLE5Ef10i6wI07XBeEgBsTpxpMrFIMjgv5Lwo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '516'
ht-degree: 44%
---
# Trabalhar com ambientes{#work-with-environments}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como os ambientes Design e Live funcionam e como criar um ambiente para interações anônimas, de modo que diferentes ofertas sejam disponibilizadas para o contato, dependendo se ele é identificado ou não.

>[!ENDSHADEBOX]

## Ambientes Live e Design{#live-design-environments}

O Interaction opera com dois tipos de ambientes de oferta:

* Os ambientes de oferta **[!UICONTROL Design]** que incluem ofertas que estão sendo editadas e podem ser alteradas. Essas ofertas não foram feitas pelo ciclo de aprovação e não são entregues aos contatos.
* Os ambientes de oferta **[!UICONTROL Live]** que incluem ofertas aprovadas conforme são apresentadas aos contatos. As ofertas neste ambiente são somente leitura.

![Árvore do Explorer com ambientes de oferta em tempo real e de design, cada um com espaços de oferta e pastas de administração.](assets/offer_environments_overview_001.png)

Cada ambiente **[!UICONTROL Design]** está vinculado a um ambiente **[!UICONTROL Live]**. Quando uma oferta é concluída, suas regras de conteúdo e elegibilidade estão sujeitas a um ciclo de aprovação. Depois que este ciclo for concluído, a oferta relacionada será implantada automaticamente no ambiente **[!UICONTROL Live]**. A partir deste momento, ele estará disponível para entrega.

Por padrão, o Campaign vem com um ambiente **[!UICONTROL Design]** e um ambiente **[!UICONTROL Live]** vinculado a ele. Ambos os ambientes são pré-configurados para ter como alvo a [tabela interna de destinatários](../dev/datamodel.md#ootb-profiles).

>[!NOTE]
>
>Para direcionar a tabela de recipients, é necessário usar o assistente de target mapping para criar os ambientes. [Saiba mais](#creating-an-offer-environment).

![Guia Geral do ambiente de design com o tipo Design e seu campo Ambiente dinâmico vinculado realçado.](assets/offer_environments_overview_002.png)

Os gerentes de delivery só podem visualizar o ambiente **[!UICONTROL Live]** e aproveitar as ofertas para entregá-los. Os gerentes de oferta podem visualizar e usar o ambiente **[!UICONTROL Design]** e visualizar o ambiente **[!UICONTROL Live]**. [Saiba mais](interaction-operators.md)

## Criar um ambiente para interações anônimas{#create-an-offer-environment}

Por padrão, o Campaign vem com um ambiente integrado para direcionar a tabela de recipients (ofertas identificadas). Para direcionar outra tabela, como perfis anônimos que visitam o site para interações de entrada, é necessário atualizar a configuração.

Siga as etapas abaixo:

1. Navegue até **[!UICONTROL Administration]** > **[!UICONTROL Campaign management]** > **[!UICONTROL Target mappings]**, clique com o botão direito no target mapping que deseja usar e selecione **[!UICONTROL Actions]** > **[!UICONTROL Modify the options of the targeting dimension]**.

   ![Lista de target mappings com o menu Actions e Modifique as opções da targeting dimension selecionada.](assets/offer_env_anonymous_001.png)

1. Clique em **[!UICONTROL Next]**, selecione a opção **[!UICONTROL Generate a storage schema for propositions]** e clique em **[!UICONTROL Save]**.

   ![Etapa de extensões do assistente com Gerar um esquema de armazenamento para propostas selecionadas.](assets/offer_env_anonymous_002.png)

   >[!NOTE]
   >
   >Se a opção já estiver marcada, desmarque-a e, em seguida, marque-a novamente.

1. O Adobe Campaign cria dois ambientes - **[!UICONTROL Design]** e **[!UICONTROL Live]** - com informações de direcionamento do target mapping habilitado anteriormente. O ambiente é pré-configurado com as informações de direcionamento.

Se ativado o mapeamento **[!UICONTROL Visitor]**, a caixa **[!UICONTROL Environment dedicated to incoming anonymous interactions]** é automaticamente marcada na guia **[!UICONTROL General]** do ambiente.

Essa opção permite ativar funções específicas de interação anônima, especialmente quando configurar espaços de oferta de ambiente. Também é possível configurar opções que permitem alternar de um ambiente &quot;identificado&quot; para um ambiente &quot;anônimo&quot;.

Por exemplo, é possível vincular um espaço de oferta de ambiente de destinatário (contato identificado) com um espaço de oferta que corresponda a um ambiente de visitante (contato não identificado). Dessa forma, as diferentes ofertas serão disponibilizadas para o contato, dependendo se ele for identificado ou não. Para obter mais informações, consulte [Criação de espaços de oferta](interaction-offer-spaces.md).

![Ambientes de design e ao vivo de visitantes, com a opção dedicada às interações anônimas recebidas marcada.](assets/offer_env_anonymous_003.png)

>[!NOTE]
>
>Para obter mais informações sobre interações anônimas em um canal de entrada, consulte [Interações anônimas](anonymous-interactions.md).
