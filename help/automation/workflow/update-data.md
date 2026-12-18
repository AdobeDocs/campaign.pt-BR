---
product: campaign
title: Atualizar dados
description: Saiba mais sobre a atividade de fluxo de trabalho Atualizar dados
feature: Workflows, Targeting Activity, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 63b214c7-bbbf-448b-b3af-b3b7a7a5b65c
TQID: 'https://experienceleague.adobe.com/9-8CMVv6UNU-0cggEat72cStNKk4Bv9wqApeatuq-Fo'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1035'
ht-degree: 83%
---
# Atualizar dados{#update-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como escolher um tipo de operação, identificar registros no banco de dados e selecionar os campos a serem atualizados para executar uma atualização em massa dos campos do banco de dados.

>[!ENDSHADEBOX]

Uma atividade do tipo **Atualizar dados** realiza uma atualização em massa dos campos no banco de dados.

## Tipo de operação {#operation-type}

O campo **[!UICONTROL Operation type]** permite escolher o processo que deve ser executado nos dados no banco de dados:

* **[!UICONTROL Insert or update]**: adiciona os dados ou os atualiza quando já foram adicionados.
* **[!UICONTROL Insert]**: apenas adiciona dados.
* **[!UICONTROL Update]**: apenas atualiza os dados.
* **[!UICONTROL Update and merge collections]**: atualiza os dados e escolhe um registro principal e, em seguida, vincula os elementos ligados às duplicações neste registro principal. Os duplicados podem ser excluídos sem criar elementos anexados órfãos.
* **[!UICONTROL Delete]**: excluir dados.

![Atualize a atividade de dados com a lista Tipo de operação aberta, mostrando Inserir ou atualizar por meio de Excluir.](assets/s_advuser_update_data_1.png)

O campo **[!UICONTROL Batch size]** permite selecionar o número de elementos de transição de entrada que serão atualizados. Por exemplo, se o número declarado for 500, os primeiros 500 registros serão atualizados.

## Identificação de registro {#record-identification}

Especificar como identificar os registros no banco de dados:

* Se as entradas de dados se relacionam a uma dimensão de direcionamento existente, selecione a opção **[!UICONTROL By directly using the targeting dimension]** e a selecione no campo **[!UICONTROL Updated dimension]**.

  É possível exibir os campos da dimensão selecionada usando o botão de lupa **[!UICONTROL Edit this link]**.

* Caso contrário, especifique um ou mais links que permitirão a identificação dos dados no banco de dados ou uso direto das chaves de reconciliação.

![Atualizar atividade de dados, Identificação de registro: selecionando o esquema de Destinatários como a Dimensão atualizada.](assets/s_advuser_update_data_2.png)

## Selecionar os campos a serem atualizados {#selecting-the-fields-to-be-updated}

Use a opção **[!UICONTROL Automatically associate fields with the same name]** para que o Adobe Campaign identifique os campos que serão atualizados de forma automática.

![Campos para atualizar tabela preenchidos pelo botão de varinha que associa automaticamente campos com o mesmo nome.](assets/s_advuser_update_data_3b.png)

Também é possível usar o ícone **[!UICONTROL Insert]** para selecionar manualmente os campos do banco de dados que devem ser atualizados.

![Botão Editar expressão em um novo campo para atualizar a linha, abrindo o seletor de campo para o documento Destinatários.](assets/s_advuser_update_data_3.png)

Selecione todos os campos que serão atualizados e, se necessário, adicione condições dependendo da atualização. Para fazer isso, use a coluna **[!UICONTROL Taken into account if]**. As condições são aplicadas uma após a outra mantendo a ordem na lista. Use as setas à direita para alterar a ordem das atualizações.

É possível usar o mesmo campo de destino várias vezes.

Em uma operação **[!UICONTROL Insert or update]**, é possível selecionar a campanha que deve ser aplicada individualmente ou em cada campo. Para fazer isso, selecione o valor desejado na coluna **[!UICONTROL Operation]**.

![Coluna de operação dos Campos para atualizar a tabela com as opções Tudo, Inserir e Atualizar.](assets/s_advuser_update_data_5.png)

Os campos **[!UICONTROL modifiedDate]**, **[!UICONTROL modifiedBy]**, **[!UICONTROL createdDate]** e **[!UICONTROL createdBy]** são atualizados automaticamente durante as atualizações de dados, a menos que o modo de gerenciamento esteja configurado especificamente na tabela de atualização dos campos.

A atualização de registro é executada somente para registros contendo pelo menos uma diferença. Se os valores forem iguais, nenhuma atualização será executada.

O link **[!UICONTROL Advanced parameters]** permite especificar as opções adicionais para lidar com a atualização de dados, assim como gerenciar os duplicados. Também é possível:

* **[!UICONTROL Disable automatic key management]**.
* **[!UICONTROL Disable audit]**.
* **[!UICONTROL Empty the destination value if the source value is empty (NULL)]**. Essa opção é selecionada automaticamente por padrão.
* **[!UICONTROL Update all columns with matching names]**.
* Especifique condições que consideram elementos de origem usando uma expressão no **[!UICONTROL Enabled if]**.
* Especifique condições que consideram duplicados usando uma expressão. Se selecionar a opção **[!UICONTROL Ignore records which concern the same target]**, somente o primeiro item na lista de expressões será considerado.

**[!UICONTROL Generate an outbound transition]**

Cria uma transição de saída que será ativada no final da execução. A atualização normalmente sinaliza o final de um fluxo de trabalho de segmentação e, portanto, a opção não é ativada por padrão.

**[!UICONTROL Generate an outbound transition for the rejects]**

Cria uma transição de saída contendo registros que não foram processados corretamente após a atualização (por exemplo, se houver um duplicado). A atualização geralmente marca o final de um fluxo de trabalho de segmentação e, portanto, a opção não é ativada por padrão.

## Atualizar e mesclar coleções {#updating-and-merging-collections}

Atualizar dados e mesclar coleções permite atualizar os dados contidos em um registro usando dados de um ou vários registros secundários, com o objetivo de manter apenas um se desejar. Essas atualizações são gerenciadas por um conjunto de regras.

>[!NOTE]
>
>Essa opção também permite processar referências a registros secundários de tabelas de trabalho do fluxo de trabalho (targetWorkflow), entregas (targetDelivery) e listas (targetList). Se precisar, esses links aparecem na lista onde os campos e coleções são selecionados.

1. Selecione a operação **[!UICONTROL Update and merge collections]**.

   ![Atualize a atividade de dados com o tipo de operação Atualizar e mesclar coleções selecionado na lista Tipo de operação.](assets/update_and_merge_collections1.png)

1. Selecione a ordem de prioridade dos links. Isso permite identificar o registro principal. Os links disponíveis variam de acordo com a transição de entrada.

   ![Seção de identificação de registro listando os links, por ordem de prioridade, usados para localizar o registro principal.](assets/update_and_merge_collections2.png)

1. Selecione as coleções a serem movidas para o registro primário e os campos a serem atualizados.

   Insira as regras que se aplicam a eles assim que um ou vários registros secundários são identificados. Para fazer isso, você pode usar o [Construtor de expressões](../../v8/start/filter-conditions.md#list-of-functions). Por exemplo, ao especificar que é o valor atualizado mais recentemente de todos os registros diferentes que devem ser mantidos.

   Em seguida, insira as condições a serem consideradas na regra.

   Finalmente, especifique o tipo de atualização para realizar. Por exemplo, é possível optar por excluir os registros secundários após atualizar os dados.

   É possível, por exemplo, configurar a mesclagem de coleções contendo dados heterogêneos como a lista de assinaturas de um destinatário. Usando regras, também é possível criar novos históricos de subscrições de registros secundários ou até mover a lista de subscrições de um registro secundário para um registro primário.

1. Especifique a ordem que os registros secundários precisam ser processados selecionando **[!UICONTROL Advanced parameters]** > **[!UICONTROL Duplicates]**.

   ![Campos e coleções do registro de destino a serem atualizados, com a expressão Source e as colunas Taken into account if.](assets/update_and_merge_collections3.png)

Os dados de registros secundários são associados ao registro principal se as regras definidas forem aplicáveis. De acordo com o tipo de atualização selecionada, os registros secundários podem ser excluídos.

## Exemplo: Atualizar os dados após um enriquecimento {#example--update-data-following-an-enrichment}

A seção do caso de uso [Etapa 2: Gravação de dados enriquecidos na seção da tabela “Compras”](create-a-summary-list.md#step-2--writing-enriched-data-to-the--purchases--table) que detalha a criação de uma lista de recapitulação e oferece um exemplo de atualização de dados após uma atividade de enriquecimento.

## Parâmetros de entrada {#input-parameters}

* tableName
* esquema

Cada evento de entrada deve especificar um target definido por esses parâmetros.
