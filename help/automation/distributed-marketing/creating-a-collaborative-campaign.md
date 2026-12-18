---
product: campaign
title: Criar uma campanha colaborativa
description: Saiba como criar uma campanha colaborativa
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: edf887fb-c391-405c-b3cf-dc34aed69c53
TQID: https://experienceleague.adobe.com/UrdZY0sxtcDwZZd5sfgOcsyCKn1lQ8tIs8UlS8rHV4Y
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1189'
ht-degree: 73%
---
# Criar uma campanha colaborativa{#creating-a-collaborative-campaign-intro}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma campanha colaborativa por formulário, por campanha, por aprovação de público-alvo ou como uma campanha simples e criar um pacote de campanha para disponibilizar uma campanha para entidades locais.

>[!ENDSHADEBOX]

A entidade central cria campanhas colaborativas de modelos de campanha de **Marketing distribuído** . Consulte [Introdução ao marketing distribuído](about-distributed-marketing.md).

## Criar uma campanha colaborativa {#creating-a-collaborative-campaign}

Para configurar uma campanha colaborativa, clique na pasta **[!UICONTROL Campaign management > Campaigns]** e, em seguida, no ícone **[!UICONTROL New]**.

>[!NOTE]
>
>Além de **[!UICONTROL collaborative campaigns (by campaign)]**, essas campanhas podem ser configuradas e executadas por meio de uma interface da web.

O processo de configuração de um banco de dados da campanha colaborativa é semelhante ao do modelo de campanha local. As especificações dos diferentes tipos de campanhas colaborativas são detalhadas abaixo.

### Por formulário {#by-form}

Para criar uma campanha colaborativa (por formulário), o modelo **[!UICONTROL Collaborative campaign (by form)]** deve ser selecionado.

![Caixa de diálogo Nova campanha de marketing com o modelo Campanha colaborativa (por formulário) selecionado.](assets/mkg_dist_mutual_op_form2.png)

Na guia **[!UICONTROL Edit]**, clique no link **[!UICONTROL Advanced campaign parameters...]** para acessar a guia **Marketing distribuído**.

Selecione a interface da web **By form**. Esse tipo de interface permite criar campos de personalização que serão usados por entidades locais ao solicitar uma campanha. Consulte [Criar uma campanha local (por formulário)](examples.md#creating-a-local-campaign--by-form-).

Salve sua campanha. Agora você pode usá-lo na visualização **Pacotes de campanha** na guia **Campaign** clicando no botão **[!UICONTROL Create]**.

A visualização **[!UICONTROL Campaign Package]** permite que você use modelos de campanha locais (prontos para utilização ou duplicados), bem como campanhas de referência para campanhas colaborativas, com o objetivo de criar campanhas para suas diferentes entidades organizacionais.

![Lista de pacotes de campanha com a caixa de diálogo de criação de pacote e a lista suspensa de campanha de referência abertas.](assets/mkg_dist_mutual_op_form1b.png)

### Por campanha {#by-campaign}

Para criar uma campanha colaborativa (por campanha), o modelo **[!UICONTROL Collaborative campaign (by campaign) (opCollaborativeByCampaign)]** deve ser selecionado.

![Caixa de diálogo Nova campanha de marketing com o modelo Campanha colaborativa (por campanha) selecionado.](assets/mkg_dist_mutual_op_by_op2.png)

Ao solicitar a campanha, a entidade local pode concluir os critérios predefinidos pela entidade central e avaliar a campanha antes de solicitá-la.

Uma vez que um pedido de **Campanha colaborativa (por campanha)** é aprovado pela entidade central, uma campanha filho é criada para a entidade local. Após disponível para ela, a entidade local pode modificar:

* o fluxo de trabalho da campanha,
* regras de tipologia,
* e campos de personalização.

A entidade local executa a campanha filho. A entidade central executa a campanha pai.

A entidade central pode exibir todas as campanhas-filho vinculadas a uma **Campanha colaborativa (por campanha)** a partir desse painel (por meio do link **[!UICONTROL List of associated campaigns]**).

![Painel de campanha colaborativa com o link Lista de campanhas vinculadas abrindo a lista de campanhas vinculadas.](assets/mkg_dist_mutual_op_by_op.png)

### Por aprovação de target {#by-target-approval}

Para criar uma campanha colaborativa (por aprovação de público alvo), o modelo **[!UICONTROL Collaborative campaign (by target approval)]** deve ser selecionado.

![Caixa de diálogo Nova campanha de marketing com o modelo Campanha colaborativa (por aprovação de público alvo) selecionado.](assets/mkg_dist_mutual_op_by_valid.png)

>[!NOTE]
>
>Nesse modo, a entidade central não precisa especificar as entidades locais.

O fluxo de trabalho da campanha deve integrar a atividade do tipo de **aprovação Local.** Os parâmetros de atividade são os seguintes:

* **[!UICONTROL Action to perform]**: Notificação de aprovação de público alvo.
* **[!UICONTROL Distribution context]**: Explícito.
* **[!UICONTROL Data distribution]**: Distribuição de entidade local.

A distribuição de dados do tipo de **distribuição de entidade local** deve ser criada. O modelo de distribuição de dados permite limitar o número de registros de uma lista de valores de agrupamento. Em **[!UICONTROL Resources > Campaign management > Data distribution]**, clique no ícone **[!UICONTROL New]** para criar uma nova **[!UICONTROL Data distribution]**. Para obter mais informações sobre distribuição de dados,

![Formulário de distribuição de dados com targeting dimension, campo de distribuição e tipo de atribuição de entidade Local.](assets/mkg_dist_data_distribution.png)

Selecione a **Targeting dimension** e o **[!UICONTROL Distribution field]**. Para o **[!UICONTROL Assignment type]**, selecione **Local entity**.

Na guia **[!UICONTROL Distribution]**, adicione um campo para cada entidade local e especifique o valor.

![Guia Detalhamento de uma distribuição de dados listando cada valor de campo de distribuição, contagem fixa e entidade local.](assets/mkg_dist_data_distribution2.png)

Você pode adicionar um segundo **Target approval** após a atividade tipo de **Delivery** para configurar um relatório nele.

Na mensagem de notificação de criação de campanha, a entidade local recebe uma lista de contatos que foi predefinida pelos parâmetros de entidade central.

![Email de aprovação de público alvo vinculado a uma página da Web em que a entidade local revisa sua lista de contatos.](assets/mkg_dist_mutual_op_by_valid1.png)

A entidade local pode excluir determinados contatos com base no conteúdo da campanha.

![Página de aprovação do Target com alguns contatos limpos, um comentário e o botão de direcionamento Aprovar.](assets/mkg_dist_mutual_op_by_valid2.png)

### Simples {#simple}

Para criar uma campanha colaborativa simples, o modelo **[!UICONTROL Collaborative campaign (simple)]** deve ser selecionado.

## Criação de um pacote de campanha colaborativa {#creating-a-collaborative-campaign-package}

Para disponibilizar uma campanha para entidades locais, a entidade central deve criar um pacote de campanha.

Siga as etapas abaixo:

1. Na seção **[!UICONTROL Navigation]** da página **Campaigns**, clique no link **[!UICONTROL Campaign packages]**.
1. Clique no botão **[!UICONTROL Create]**.
1. A seção na parte superior da janela permite selecionar o modelo **[!UICONTROL New collaborative package (mutualizedEmpty)]**.
1. Selecione a campanha de referência.
1. Especifique o rótulo, a pasta e o cronograma de execução do pacote de campanha.

### Datas {#dates}

As datas de início e término definem o período de visibilidade da campanha na lista de pacotes de campanha.

Para **campanhas colaborativas**, a entidade central deve especificar o prazo de registro e personalização.

>[!NOTE]
>
>O **[!UICONTROL Personalization deadline]** permite que a entidade central escolha um prazo pelo qual as entidades locais devem entregar os documentos (planilhas, imagens) a serem usados para configurar a campanha. Essa não é uma opção obrigatória. O não cumprimento desta data não afetará a implementação da campanha.

![Caixa de diálogo do pacote de campanha com a seção Cronograma de execução, incluindo os prazos de personalização e registro.](assets/s_advuser_mkg_dist_create_mutual_entry.png)

### Público-alvo {#audience}

A entidade central deve especificar as entidades locais envolvidas por campanha assim que a campanha colaborativa for criada.

![Caixa de diálogo do pacote de campanha com o botão Adicionar, abrindo a seleção de entidades locais para o público-alvo.](assets/s_advuser_mkg_dist_create_mutual_entry2.png)

>[!CAUTION]
>
>**[!UICONTROL Simple, by form and by campaign collaborative campaign kits]** não pode ser aprovado a menos que as entidades locais relevantes tenham sido especificadas.

### Modos de aprovação {#approval-modes}

Para **campanhas colaborativas**, é possível especificar o modo de aprovação do pedido.

![Guia Editar do pacote de campanha com a lista suspensa Modo de aprovação oferecendo Manual e Automático.](assets/mkg_dist_edit_kit1.png)

No modo manual, a entidade local precisa se inscrever na campanha para participar.

No modo automático, a entidade local é pré-inscrita na campanha. Ela pode cancelar a inscrição na campanha ou modificar seus parâmetros sem precisar de aprovação da entidade central.

![Email de assinatura da campanha com os links Rejeitar a assinatura e Alterar os parâmetros da ordem.](assets/mkg_dist_edit_kit2.png)

### Notificações {#notifications}

A configuração de notificações é idêntica às notificações de uma entidade local. Consulte [Notificações](creating-a-local-campaign.md#notifications).

## Solicitar uma campanha {#ordering-a-campaign}

Quando uma campanha colaborativa é adicionada à lista de pacotes de campanha, as entidades locais pertencentes ao público-alvo definido pela entidade central são notificadas (as **campanhas colaborativas (por aprovação de alvo)** não têm um público-alvo predefinido). A mensagem enviada contém um link que permite se registrar na campanha, conforme mostrado abaixo:

![Email de assinatura da campanha com o link Registrar para a campanha e os detalhes do pacote.](assets/mkg_dist_mutual_op_notification.png)

Essa mensagem também permite que entidades locais visualizem a descrição inserida pelo operador central que criou o pacote, bem como documentos vinculados à campanha. Esses documentos não pertencem à própria campanha, embora forneçam informações adicionais sobre ela.

Uma vez que os operadores locais tenham feito logon via interface da Web, eles podem inserir informações personalizadas na campanha colaborativa que desejam solicitar:

![Página da Web de pedido de campanha na qual a entidade local insere um rótulo de pedido e um comentário de pedido.](assets/mkg_dist_mutual_op_command.png)

Após uma entidade local ter concluído seu registro, entidades centrais são notificados por e-mail para aprovar sua solicitação.

![Aprovação de email de pedido de campanha e página de aprovação de pedido com as opções Aceitar e Rejeitar e um comentário.](assets/mkg_dist_mutual_op_valid_command.png)

Para obter mais informações, consulte a seção [Approval process](creating-a-local-campaign.md#approval-process).

## Aprovar um pedido {#approving-an-order}

O processo de aprovação de um pedido de pacote de campanha colaborativa é igual ao processo da campanha local. Consulte [Aprovando um pedido](creating-a-local-campaign.md#approving-an-order).
