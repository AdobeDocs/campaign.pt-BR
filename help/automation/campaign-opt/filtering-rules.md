---
product: campaign
title: Configurar regras de filtragem
description: Saiba como configurar regras de filtragem
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
source-git-commit: aac46a68179f8261bd6a985beee8eb9853e5ebca
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 58%
---
# Regras de filtragem{#filtering-rules}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma regra de filtragem para excluir mensagens com base em critérios definidos em uma consulta, condicioná-la na entrega vinculada ou na estrutura de entrega e usar uma tipologia de filtragem.

>[!ENDSHADEBOX]

Use as regras de filtragem para selecionar as mensagens a serem excluídas com base nos critérios definidos em uma query. Essas regras estão vinculadas a uma dimensão de direcionamento.

As regras de filtragem podem ser associadas a outros tipos de regras (controle, pressão etc.) em tipologias ou agrupadas em uma tipologia de **Filtragem** dedicada. [Saiba mais](#create-and-use-a-filtering-typology).

## Criar uma regra de filtro {#create-a-filtering-rule}

Por exemplo, você pode filtrar os assinantes do boletim informativo para evitar que as comunicações sejam enviadas a destinatários menores de idade.

Para definir esse filtro, aplique as seguintes etapas:

1. Navegue até a pasta **[!UICONTROL Administration > Campaign management > Typology management > Typology rules]** do explorador do Campaign e clique no ícone **Novo** para criar uma regra de tipologia.
1. Crie uma regra de tipologia **[!UICONTROL Filtering]** aplicável a todos os canais.

   ![Nova regra de tipologia com Filtragem como o tipo de regra e a opção Todos os canais selecionada na lista Canal.](assets/campaign_opt_create_filter_01.png)

1. Na guia **Filtro**, altere o targeting dimension padrão para **Assinaturas** (**nms:subscription**).

   ![Guia Filtro com o esquema de Assinaturas (nms) selecionado como dimensão de direcionamento.](assets/campaign_opt_create_filter_02.png)

1. Crie o filtro usando o link **[!UICONTROL Edit the query from the targeting dimension...]**.

   ![Caixa de diálogo Editar consulta de filtragem, etapa do tipo Target, com Condições de filtragem selecionadas.](assets/campaign_opt_create_filter_03.png)

1. Filtre a página do recipient e salve a condição de filtragem.

   ![Editar caixa de diálogo de consulta de filtragem com a condição Age (recipient/@age) greater than 18.](assets/campaign_opt_create_filter_03b.png)

1. Na guia **Typologies**, vincule esta regra a uma tipologia de campanha e salve-a.

   ![Guia Tipologias da regra de filtragem com a caixa de diálogo Adicionar tipologias e a tipologia Boletins Informativos selecionada.](assets/campaign_opt_create_filter_04.png)

Quando essa regra for usada em uma entrega, os assinantes menores de idade serão excluídos automaticamente. Uma mensagem específica indica quando a regra é aplicada:

![Log de análise de entrega com uma seta nas linhas que aplicam as regras Excluir endereços e Excluir domínios.](assets/campaign_opt_create_filter_05.png)

## Condicionar uma regra de filtro {#condition-a-filtering-rule}

Você poderá restringir o campo da aplicação na regra de filtragem com base na entrega ou na estrutura de entrega vinculada.

Para fazer isso, vá para a guia **[!UICONTROL General]** da regra de tipologia, selecione o tipo de restrição a ser aplicado e crie o filtro.
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


Nesse caso, mesmo que a regra esteja vinculada a todas as entregas, ela só será aplicada àquelas que correspondam aos critérios do filtro definido.

>[!NOTE]
>
>As regras de filtragem e tipologia podem ser usadas em um fluxo de trabalho, na atividade **[!UICONTROL Delivery outline]**. [Saiba mais](../workflow/delivery-outline.md).

## Criar e usar uma tipologia de filtro {#create-and-use-a-filtering-typology}

É possível criar tipologias **[!UICONTROL Filtering]**: elas contêm apenas regras de filtragem.

![Tipologia com a lista Tipo definida como Filtragem e sua guia Regras listando as regras de filtragem a serem aplicadas.](assets/campaign_opt_create_typo_filtering.png)

Essas tipologias específicas podem ser vinculadas a uma entrega quando o target for selecionado: no assistente da entrega, clique no link **[!UICONTROL To]** e, em seguida, na guia **[!UICONTROL Exclusions]**.

![Caixa de diálogo Selecionar destino, guia Exclusões, com o link Adicionar uma regra de filtragem em Regras de filtragem.](assets/campaign_opt_apply_typo_filtering.png)

Em seguida, selecione o filtro a ser aplicado à entrega. Para fazer isso, clique no botão **[!UICONTROL Add]** e selecione as tipologias a serem aplicadas.

Você também poderá vincular regras de filtragem diretamente por meio desta guia, sem que sejam agrupadas em uma tipologia. Para fazer isso, use a seção inferior da janela.

![Guia Exclusões com uma tipologia de filtragem e uma regra de filtragem adicionada por meio dos dois botões Adicionar.](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>Somente as regras de filtragem e de tipologia estarão disponíveis na janela de seleção.
>
>Essas configurações podem ser definidas no modelo de entrega a ser aplicado automaticamente a todas as novas entregas criadas usando o modelo.
>

## Regras padrão de exclusão de entrega {#default-deliverability-exclusion-rules}

Duas regras de filtragem estão disponíveis por padrão: **[!UICONTROL Exclude addresses]** ( **[!UICONTROL addressExclusions]** ) e **[!UICONTROL Exclude domains]** ( **[!UICONTROL domainExclusions]** ). Durante a análise de e-mail, essas regras comparam os endereços de e-mail do destinatário com os endereços proibidos ou nomes de domínio contidos em uma lista de supressão global criptografada gerenciada na instância de entrega. Se houver algum positivo, a mensagem não será enviada para esse destinatário.

Isso evita a inclusão na lista de bloqueios devido a atividades mal-intencionadas, especialmente o uso de um Spamtrap. Por exemplo, se um Spamtrap for usado para se inscrever em um dos seus formulários web, um email de confirmação será enviado automaticamente para esse Spamtrap e resultará na inclusão automática do endereço utilizado à lista de bloqueios.

>[!NOTE]
>
>Os endereços e os nomes de domínio contidos na lista de supressão global estão ocultos. Somente o número de destinatários excluídos é indicado nos logs de análise de entrega.
