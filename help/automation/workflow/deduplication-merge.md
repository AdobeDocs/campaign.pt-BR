---
title: Usar a funcionalidade de mesclagem da atividade de desduplicação
description: Saiba como usar a funcionalidade de mesclagem da atividade de desduplicação
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: ee201cfd-a351-41d8-a5ad-2f2e538dc643
TQID: 'https://experienceleague.adobe.com/kGX1fF3yFVneX-HV67BJtS-h2v-HNhG9cXHH7wRw2Tw'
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
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '785'
ht-degree: 73%
---
# Usar a funcionalidade de mesclagem da atividade de desduplicação {#deduplication-merge}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como ativar a funcionalidade Mesclar, configurar as regras dos campos a serem mesclados e revisar o registro mesclado para poder definir um grupo de campos a serem mesclados em um único registro de dados resultante.

>[!ENDSHADEBOX]

## Sobre este caso de uso {#about-this-use-case}

Este caso de uso descreve como usar a funcionalidade **[!UICONTROL Merge]** na atividade de **[!UICONTROL Deduplication]**.

Para obter mais informações sobre esta funcionalidade, consulte [Mesclar campos em um único registro de dados](deduplication.md#merging-fields-into-single-record).

A atividade **[!UICONTROL Deduplication]** é usada para remover linhas duplicadas de um conjunto de dados. Nesse caso de uso, os dados mostrados abaixo são duplicados com base no campo Email.

| Data da última modificação | Nome | Sobrenome | Email | Telefone celular | Telefone |
|-----|------------|-----------|-------|--------------|------|
| 19/05/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 03/10/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

Com a funcionalidade da atividade Desduplicação **[!UICONTROL Merge]**, é possível configurar um conjunto de regras para a desduplicação para definir um grupo de campos a serem mesclados em um único registro de dados resultante. Por exemplo, com um conjunto de registros duplicados, você pode optar por manter o número de telefone mais antigo ou o nome mais recente.

## Ativação da funcionalidade Mesclar {#activating-merge}


Para habilitar a funcionalidade de mesclagem, primeiro é necessário configurar a atividade **[!UICONTROL Deduplication]**. Para fazer isso, siga estes passos:

1. Abra a atividade e clique no link **[Editar configuração]**.

1. Selecione o campo de reconciliação a ser usado para a desduplicação e clique em **[!UICONTROL Next]**. Neste exemplo, queremos desduplicar com base no campo de email.

   ![Janela de dimensão de direcionamento de desduplicação com Destinatários selecionados e o campo de reconciliação de email escolhido.](assets/uc_merge_edit.png)

1. Clique no link **[!UICONTROL Advanced parameters]** e ative as opções **[!UICONTROL Merge records]** e **[!UICONTROL Use several record merging criteria]**.

   ![Caixa de diálogo de parâmetro de eliminação de duplicação com registros Mesclados e várias opções de critérios de mesclagem de registros marcadas.](assets/uc_merge_advanced_parameters.png)

1. A guia **[!UICONTROL Merge]** é adicionada à tela de configuração **[!UICONTROL Deduplication]**. Usaremos essa guia para especificar os dados a serem mesclados ao executar a desduplicação.

## Configurar os campos para mesclar {#configuring-rules}

Estas são as regras que queremos usar para mesclar os dados em um único registro:

* Manter o nome mais recente (campos de nome e sobrenome),
* Manter o telefone celular mais recente,
* Manter o número de telefone mais antigo,
* Todos os campos em um grupo devem ser não nulos a fim de se qualificarem para o registro final.

Para configurar essas regras, siga estas etapas:

1. Abra a guia **[!UICONTROL Merge]** e clique no botão **[!UICONTROL Add]**.

   ![Mescle a guia da atividade de Eliminação de Duplicação com o botão Adicionar acima de uma lista vazia de dados mesclados.](assets/uc_merge_add.png)

1. Especifique o identificador e o rótulo do grupo de campos que serão mesclados.

   ![Identificador e etapa de rótulo do assistente Selecionar dados a serem mesclados, com o nome do identificador e o Nome do rótulo inseridos.](assets/uc_merge_identifier.png)

1. Indique as condições de seleção dos registros que serão considerados.

   ![A etapa de filtro com condições Nome não está vazia e Sobrenome não está vazia para selecionar os registros a serem mesclados.](assets/uc_merge_filter.png)

1. Classifique pela última data de modificação para selecionar o nome mais recente.

   ![Etapa de classificação com data de modificação classificada em ordem decrescente para selecionar o registro mais recente.](assets/uc_merge_sort.png)

1. Selecione os campos que serão mesclados. Neste exemplo, queremos manter os campos de nome e sobrenome.

   ![Etapa de campos a serem mantidos com o Nome e Sobrenome selecionados como colunas de saída.](assets/uc_merge_keep.png)

1. Os campos são adicionados ao conjunto de dados para mesclagem, e um novo elemento é adicionado ao esquema de fluxo de trabalho.

   Repita essas etapas para configurar os campos de telefone celular e telefone.

   ![Guia Mesclar listando o Nome, celular e telefone dos grupos mesclados com seus aliases e as condições de if habilitado.](assets/dedup8.png)

   ![Guia Esquema mostrando a estrutura de dados gerada da desduplicação com os nós móvel, nome e telefone.](assets/dedup9.png)

## Resultados {#results}

Depois da configuração dessas regras, os dados a seguir são recebidos ao fim da atividade **[!UICONTROL Deduplication]**.

| Data de modificação | Nome | Sobrenome | Email | Telefone celular | Telefone |
|-----|------------|-----------|-------|--------------|------|
| 19/05/2020 | Robert | Tisner | bob@mycompany.com | 444-444-444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | | 777-777-7777 |
| 03/10/2020 | Bob |  | bob@mycompany.com | | 888-888-8888 |

O resultado é mesclado dos três registros de acordo com as regras configuradas anteriormente. Após a comparação, conclui-se que o nome e o telefone celular mais recentes são usados, juntamente com o número de telefone original.

| Nome | Sobrenome | Email | Telefone celular | Telefone |
|------------|-----------|-------|--------------|------|
| Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

>[!NOTE]
>
> Observe que o nome que foi mesclado é &quot;Bobby&quot;, porque configuramos uma regra de &quot;Nome&quot; composta dos campos de nome e sobrenome.
>
>Como resultado, &quot;Bob&quot; (o nome mais recente) não pôde ser levado em consideração porque o campo de sobrenome associado estava vazio. A combinação mais recente de nomes e sobrenomes foi mesclada no registro final.
