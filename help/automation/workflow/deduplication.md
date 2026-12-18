---
product: campaign
title: Desduplicação
description: Saiba mais sobre a atividade de fluxo de trabalho de desduplicação
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f79a979d-bd1d-4a86-8844-563886692941
TQID: 'https://experienceleague.adobe.com/5MjpLOWpPziNQ7Kg7O2T-HfBNcq8re0Pui8QmyiJKjM'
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
source-wordcount: '1370'
ht-degree: 80%
---
# Desduplicação{#deduplication}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como unificar fluxos de entrada com uma atividade Union, configurar o método de desduplicação para excluir duplicatas e mesclar campos em um único registro, para evitar o envio de uma entrega ao mesmo destinatário várias vezes.

>[!ENDSHADEBOX]

A desduplicação exclui duplicados dos resultados das atividades de entrada. A desduplicação pode ser executada no endereço de email, número de telefone ou outro campo.

A atividade **[!UICONTROL Deduplication]** é usada para remover linhas duplicadas de um conjunto de dados. Por exemplo, os registros abaixo podem ser considerados duplicados, pois têm o mesmo endereço de email e o mesmo celular e/ou telefone residencial.

| Data da última modificação | Nome | Sobrenome | Email | Telefone celular | Telefone |
|-----|------------|-----------|-------|--------------|------|
| 03/02/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |
| 19/05/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

A atividade **[!UICONTROL Deduplication]** tem a capacidade de manter uma linha inteira como o registro exclusivo após a identificação de duplicados. Por exemplo, no caso de uso acima, se a atividade estiver configurada para manter somente o registro com o **[!UICONTROL Date]** mais antigo, o resultado será:

| Data | Nome | Sobrenome | Email | Telefone celular | Telefone |
|-----|----------|------------|-------|--------------|------|
| 03/02/2020 | Bob | Tisner | bob@mycompany.com | 444-444-4444 | 888-888-8888 |

O registro principal selecionado transportará os dados sem mesclar os dados de campo com outros dados relevantes nas linhas duplicadas.

Complemento:

| Data | Nome | Sobrenome | Email | Telefone celular | Telefone |
|-----|------------|-----------|-------|--------------|------|
| 19/05/2020 | Robert | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |
| 22/07/2020 | Bobby | Tisner | bob@mycompany.com | 444-444-4444 | 777-777-7777 |

## Práticas recomendadas {#best-practices}

Durante a desduplicação, os fluxos de entrada são processados separadamente. Se por exemplo, o destinatário A for encontrado no resultado da consulta 1, bem como no resultado da consulta 2, eles não serão desduplicados.

Esse problema precisa ser resolvido da seguinte maneira:

* Crie uma atividade **União** para unificar cada fluxo de entrada.
* Crie uma atividade **Desduplicação** após a atividade **União**.

![Duas consultas unidas por uma União, seguidas por uma atividade de Desduplicação e uma atualização de Lista](assets/dedup-best-practice.png)

## Configuração {#configuration}

Para configurar uma desduplicação, insira o rótulo, o método e os critérios de desduplicação e as opções referentes ao resultado.

1. Clique no link **[!UICONTROL Edit configuration...]** para definir o modo de desduplicação.

   ![Janela de atividade de desduplicação com o link Editar configuração nos parâmetros de Desduplicação](assets/s_user_segmentation_dedup_param.png)

1. Selecione o tipo de target para essa atividade (por padrão, a desduplicação está vinculada aos destinatários) e o critério a ser usado, isto é, o campo cujos valores idênticos permitem identificar duplicados.

   >[!NOTE]
   >
   >Se os dados externos estiverem sendo usados como entrada, por exemplo, de um arquivo externo, selecione a opção **[!UICONTROL Temporary schema]**.
   >
   >Na próxima etapa, a opção **[!UICONTROL Other]** permite selecionar o critério ou os critérios a serem usados:

   ![Etapa da dimensão de direcionamento com Email, SMS, Telefone, Fax, Endereço Postal e Outras opções](assets/s_user_segmentation_dedup_param2.png)

1. Na próxima etapa, a opção **[!UICONTROL Other]** permite selecionar o critério ou os critérios a serem usados em caso de valores idênticos.

   ![Identificação da etapa de duplicatas com a janela Selecionar uma expressão e o campo Data de nascimento selecionado](assets/s_user_segmentation_dedup_param3.png)

1. Na lista suspensa, selecione o método de desduplicação a ser usado e insira o número de duplicados a serem mantidos.

   ![Etapa do método de desduplicação com Duplos a serem mantidos e a lista Método mostrando quatro métodos](assets/s_user_segmentation_dedup_param4.png)

   Os métodos seguintes estão disponíveis:

   * **[!UICONTROL Choose for me]**: seleciona aleatoriamente o registro que será mantido fora dos duplicados.
   * **[!UICONTROL Following a list of values]**: permite definir uma prioridade de valor para um ou mais campos. Para definir os valores, selecione um campo ou crie uma expressão e adicione o(s) valor(es) à tabela apropriada. Para definir um novo campo, clique no botão **[!UICONTROL Add]** localizado acima da lista de valores.

     ![Seguindo um método de lista de valores com as opções Inglês e Francês na lista de prioridades e Outros valores](assets/s_user_segmentation_dedup_param5.png)

   * **[!UICONTROL Non-empty value]**: permite manter registros para os quais o valor da expressão selecionada não está vazio como uma prioridade.

     ![Método de valor não vazio com o campo Expression e o campo Account number selecionados](assets/s_user_segmentation_dedup_param6.png)

   * **[!UICONTROL Using an expression]**: permite manter registros com o valor mais baixo (ou mais alto) da expressão fornecida.

     ![Usando um método de expressão com Status como a expressão e Manter os registros com o maior valor selecionado](assets/s_user_segmentation_dedup_param7.png)

   >[!NOTE]
   >
   >A funcionalidade **[!UICONTROL Merge]**, acessível por meio do link **[!UICONTROL Advanced parameters]**, permite configurar um conjunto de regras para mesclar um campo ou grupo de campos em um único registro de dados resultante. Para obter mais informações, consulte [Mesclar campos em um único registro](#merging-fields-into-single-record).

1. Clique em **[!UICONTROL Finish]** para aprovar o método de desduplicação selecionado.

   A seção intermediária da janela resume a configuração definida.

   Na seção inferior da janela do editor de atividades, é possível modificar o rótulo da transição de saída do objeto gráfico e inserir um código de segmento que será associado ao resultado da atividade. Esse código pode ser usado posteriormente como um critério de direcionamento.

   ![Atividade de desduplicação com rótulo de resultado Target, código de segmento PRO e Gerar complemento marcada](assets/s_user_segmentation_dedup_param8.png)

1. Marque a opção **[!UICONTROL Generate complement]** se desejar explorar a população restante. O complemento consiste de todos os duplicados. Uma transição adicional será adicionada à atividade, da seguinte maneira:

   ![Três consultas de perfil alimentando a Eliminação de Duplicação, com saídas Duplicadas e de Destino enviadas para duas atividades de atualização de Lista](assets/s_user_segmentation_dedup_param9.png)

## Exemplo: identificar os duplicados antes de uma entrega {#example--identify-the-duplicates-before-a-delivery}

No exemplo a seguir, a desduplicação lida com a união entre três queries.

O objetivo do fluxo de trabalho é definir o target de uma entrega excluindo duplicados para evitar o envio para o mesmo destinatário várias vezes.

Os duplicados identificados também serão integrados em uma lista de duplicados dedicada que podem ser reutilizados se necessário.

![Fluxo de trabalho com uma União de três consultas de perfil, Eliminação de Duplicação, uma Entrega e uma atualização de Lista na transição de Complemento](assets/deduplication_example.png)

1. Adicione e vincule as várias atividades necessárias para que o fluxo de trabalho funcione conforme mostrado acima.

   A atividade União é usada aqui para &quot;unificar&quot; as três consultas em uma única transição. Assim, a desduplicação não funcionará para cada consulta individualmente, mas para toda a consulta. Para obter mais informações sobre este assunto, consulte [Melhores práticas](#best-practices).

1. Abra a atividade de desduplicação e clique no link **[!UICONTROL Edit configuration...]** para definir o modo de desduplicação.
1. Na nova janela, selecione **[!UICONTROL Database schema]**.
1. Selecione **Recipients** como dimensões de filtragem e direcionamento.
1. Selecione o campo de ID para os duplicados de **[!UICONTROL Email]** a fim de enviar a entrega somente uma vez para cada endereço de email, depois clique em **[!UICONTROL Next]**.

   Se desejar basear as IDs duplicadas em um campo específico, selecione **[!UICONTROL Other]** para acessar a lista de campos disponíveis.

1. Escolha manter apenas uma entrada quando o mesmo endereço de email for identificado para vários destinatários.
1. Selecione o modo de desduplicação **[!UICONTROL Choose for me]** para que os registros salvos no caso de duplicados identificados sejam escolhidos aleatoriamente, depois clique em **[!UICONTROL Finish]**.

Ao executar o fluxo de trabalho, todos os destinatários identificados como duplicados são excluídos do resultado (e, portanto, da entrega) e adicionada à lista de duplicados. Essa lista pode ser usada novamente em vez de ter que tornar a identificar os duplicados.

## Mesclar campos em um único registro de dados {#merging-fields-into-single-record}

A funcionalidade **[!UICONTROL Merge]** permite configurar um conjunto de regras para que a desduplicação defina um campo ou grupo de campos a serem mesclados em um único registro de dados resultante.

Por exemplo, com um conjunto de registros duplicados, você pode optar por manter o número de telefone mais antigo ou o nome mais recente.

Um caso de uso que utiliza esse recurso está disponível em [Usar a funcionalidade de mesclagem da atividade de desduplicação](deduplication-merge.md).

Para fazer isso, siga estes passos:

1. Na etapa de seleção **[!UICONTROL Deduplication method]**, clique no link **[!UICONTROL Advanced Parameters]**.

   ![Etapa do método de desduplicação com o link Advanced parameters realçado](assets/dedup1.png)

1. Selecione a opção **[!UICONTROL Merge records]** para ativar a funcionalidade.

   Se desejar agrupar vários campos de dados em cada condição de mesclagem, ative a opção **[!UICONTROL Use several record merging criteria]**.

   ![Parâmetros avançados com registros Mesclados e várias opções de critérios de mesclagem de registros marcadas](assets/dedup2.png)

1. Depois de ativar a funcionalidade, uma guia **[!UICONTROL Merge]** é adicionada à atividade **[!UICONTROL Deduplication]**. Isso permite que você defina grupos de campos a serem mesclados e suas regras associadas.

   Para obter mais informações, consulte o caso de uso dedicado disponível em [Usar a funcionalidade de mesclagem da atividade de desduplicação](deduplication-merge.md).

## Parâmetros de entrada {#input-parameters}

* tableName
* esquema

Cada evento de entrada deve especificar um target definido por esses parâmetros.

## Parâmetros de saída {#output-parameters}

* tableName
* esquema
* recCount

Esse conjunto de três valores identifica o target resultante da desduplicação. **[!UICONTROL tableName]** é o nome da tabela que salva os identificadores de destino, **[!UICONTROL schema]**&#x200B;é o schema da população (geralmente nms:recipient) e **[!UICONTROL recCount]** é o número de elementos na tabela.

A transição associada ao complemento tem os mesmos parâmetros.
