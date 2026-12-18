---
product: campaign
title: Alterar dimensão em um fluxo de trabalho
description: Saiba como usar a atividade Change dimension
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 71f36413-377a-4be6-921c-9e794fe882fd
TQID: 'https://experienceleague.adobe.com/BkGTNKy7N35h3jO5-Ao2x2-nClcv96wqT2AqIsAXlSA'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '627'
ht-degree: 44%
---
# Mudar dimensão{#change-dimension}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como selecionar uma nova dimensão de direcionamento, configurar como as duplicatas são tratadas e adicionar dados na guia Resultado para que você possa deslocar o eixo do destino ao criar um público-alvo.

>[!ENDSHADEBOX]

Use a atividade **[!UICONTROL Change dimension]** para alterar o targeting dimension enquanto você cria um público-alvo. Essa atividade altera o eixo dependendo do template de dados e da dimensão de entrada. Por exemplo, você pode alternar da dimensão &quot;contratos&quot; para a dimensão &quot;clientes&quot;.

Você também pode usar essa atividade para definir as colunas adicionais do novo target e os critérios de desduplicação de dados.

>[!IMPORTANT]
>
>Observe que as atividades **[!UICONTROL Change Dimension]** e **[!UICONTROL Change Data source]** não devem ser adicionadas em uma linha. Se você precisar usar ambas as atividades consecutivamente, certifique-se de incluir uma atividade **[!UICONTROL Enrichement]** entre elas. Isso garante a execução adequada e evita possíveis conflitos ou erros.

Para configurar a atividade **[!UICONTROL Change dimension]**, siga as etapas abaixo:

1. Selecione a nova dimensão de direcionamento por meio do campo **[!UICONTROL Change dimension]**.

   ![Alterar campo de dimensão da atividade com o seletor de campos aberto e Assinaturas selecionadas como a nova dimensão](assets/s_user_change_dimension_param1.png)

1. Durante a mudança de dimensão, é possível manter todos os elementos ou selecioná-los para serem mantidos na saída. No exemplo a seguir, o número máximo de duplicados é definido como 2.

   ![Opção Limitar o número de itens no novo documento de direcionamento selecionado com o campo Limite definido como 2](assets/s_user_change_dimension_limit.png)

   Quando você escolhe manter apenas um registro, uma coleção é exibida no esquema de trabalho: essa coleção representa todos os registros que não serão direcionados ao resultado final (já que apenas um registro é mantido). Como todas as outras coleções, esta é a que permite calcular agregações ou recuperar informações em colunas.

   Por exemplo, se alterar a dimensão **[!UICONTROL Customers]** para a dimensão **[!UICONTROL Recipients]**, será possível selecionar os clientes de uma loja específica, ao mesmo tempo em que adiciona o número de compras feitas.

1. Se optar por não manter todas essas informações, poderá configurar o modo de gerenciamento de duplicados.

   ![Caixa de diálogo de desduplicação listando os campos de email e número de conta com as setas que definem sua prioridade](assets/s_user_change_dimension_param2.png)

   As setas azuis permitem definir a prioridade de processamento de duplicados.

   No exemplo acima, os destinatário serão desduplicados em seu endereço de e-mail primeiro e, em seguida, em seu número de conta, se necessário.

1. A guia **[!UICONTROL Result]** permite adicionar mais informações.

   Por exemplo, é possível recuperar o município baseado no código postal utilizando uma função do tipo **Substring**. Para fazer isso:

   * Clique no link **[!UICONTROL Add data...]** e selecione **[!UICONTROL Data linked to the filtering dimension]**.

     ![Guia Resultado Adicionar link de dados abrindo o assistente de dados adicionais com Dados vinculados à dimensão de filtro selecionada](assets/wf_change-dimension_sample_01.png)

     >[!NOTE]
     >
     >Para obter informações sobre como criar e gerenciar colunas adicionais, consulte [Adicionar dados](query.md#adding-data).

   * Selecione a dimensão de direcionamento anterior (antes da troca de eixo) e selecione **[!UICONTROL Zip Code]** na árvore secundária **[!UICONTROL Location]** do destinatário e clique em **[!UICONTROL Edit expression]**.

     ![Assistente de dados adicionais com CEP/Código Postal da subárvore Location adicionado como uma coluna de saída e Edit expression](assets/wf_change-dimension_sample_02.png)

   * Clique em **[!UICONTROL Advanced selection]** e escolha **[!UICONTROL Edit the formula using an expression]**.

     ![Botão de seleção avançada que abre Tipo de fórmula com Editar a fórmula usando uma expressão selecionada](assets/wf_change-dimension_sample_03.png)

   * Use as funções oferecidas na lista e especifique o cálculo a ser executado.

     ![Editor de expressão com a Subcadeia de fórmula do código postal do caractere 1 com comprimento 2 e a lista de funções](assets/wf_change-dimension_sample_04.png)

   * Finalmente, insira o rótulo da coluna que acabou de criar.

     ![Colunas de saída com o rótulo County e a expressão Substring(zip/código postal, 1, 2)](assets/wf_change-dimension_sample_05.png)

1. Execute o fluxo de trabalho para exibir o resultado dessa configuração. Compare os dados nas tabelas antes e depois da atividade de alteração de dimensão e compare a estrutura das tabelas do fluxo de trabalho, conforme mostrado nos exemplos a seguir:

   ![Exibir a opção de destino na transição antes da dimensão Change, com seus dados e esquema na população View](assets/wf_change-dimension_sample_06.png)

   ![Exibir a opção de destino após a dimensão Change, mostrando os dados com a coluna County e o novo esquema](assets/wf_change-dimension_sample_07.png)
