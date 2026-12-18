---
product: campaign
title: Consulta
description: Saiba mais sobre a atividade do fluxo de trabalho Consulta
feature: Workflows, Targeting Activity, Query Editor
role: User, Developer
exl-id: 717e4f7c-3a8e-4930-9a06-b7412d6e1675
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/52OZPf93IeD62Vo1-G68JRoM9aeIK1Qgbw885s9eHnI'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1954'
ht-degree: 77%
---
# Consulta{#query}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma consulta que selecione um destino, adicionar dados a ele e aplicar práticas recomendadas para associações e índices para limitar a carga de trabalho no banco de dados e melhorar a experiência do usuário.

>[!ENDSHADEBOX]

## Criar uma consulta {#creating-a-query}

Uma consulta permite selecionar um target de acordo com critérios. Você pode associar um código de segmento ao resultado da consulta e inserir dados adicionais nele.
Saiba como criar consultas por meio de casos de uso em [Consultar a tabela de destinatários](querying-recipient-table.md). Consulte também a seção sobre o [Editor de consultas](../../v8/start/query-editor.md).

![Caixa de diálogo da atividade Query com campos Edit query, Add data, Edit additional data e Results label e Segment code.](assets/query-activity.png){width="70%" align="center" zoomable="yes"}

>[!NOTE]
>
>A interface de usuário da Web do Adobe Campaign apresenta um poderoso modelador de consultas que simplifica o processo de filtragem de bancos de dados para selecionar destinos específicos com base em vários critérios, permitindo que você crie e gerencie sua consulta com mais facilidade. Para saber mais sobre o modelador de consultas para a interface do Web, consulte a [documentação da interface do usuário da Web do Adobe Campaign](https://experienceleague.adobe.com/pt-br/docs/campaign-web/v8/query-database/query-modeler-overview){target=_blank}.

O link **[!UICONTROL Edit query...]** permite definir o tipo de direcionamento, as restrições e os critérios de seleção da população da seguinte maneira:

1. Selecione a dimensão de direcionamento e filtro. Por padrão, o target é selecionado dos destinatários. A lista de filtros de restrição é igual àquelas usadas para o direcionamento de entrega.

   A dimensão de direcionamento coincide com o tipo de elemento que iremos trabalhar, por exemplo, a população de destino da operação.

   A dimensão do filtro permite coletar esses elementos, por exemplo, informações relacionadas à pessoa alvo (contratos, liquidações completas e finais etc.).

   Para obter mais informações, consulte [Direcionamento e dimensões de filtragem](targeting-workflows.md#targeting-and-filtering-dimensions).

   ![Etapa da dimensão de filtragem e direcionamento com Destinatários como dimensão de direcionamento e Destinatário como dimensão de filtragem.](assets/targeting-filtering-dimensions.png){width="70%" align="center" zoomable="yes"}

   Um consulta pode ser baseada em dados a partir da transição de entrada, se necessário, selecionando **[!UICONTROL Temporary schema]** ao escolher as dimensões de direcionamento e de filtro.

   ![Etapa de dimensão de filtragem e direcionamento com a opção de esquema Temporário selecionada e a Consulta A de esquema escolhida.](assets/query_temporary_table.png){width="70%" align="center" zoomable="yes"}

1. Defina as populações usando o assistente. Os campos a serem inseridos podem variar de acordo com o tipo de público-alvo. Você pode visualizar a população de destino com seus critérios atuais usando a guia **[!UICONTROL Preview]**.

   ![Etapa do Filtro de Consulta com uma pasta, uma entrega e um serviço de informações selecionados como critérios, além de uma guia de Visualização.](assets/query-sample.png){width="70%" align="center" zoomable="yes"}

1. Se você selecionou **[!UICONTROL Filtering conditions]** na etapa 1 ou usou a opção **[!UICONTROL Filters]** > **[!UICONTROL Advanced filter...]**, será necessário adicionar manualmente os critérios de filtragem posteriormente.

   Você também pode adicionar condições de agrupamento de dados marcando a caixa correspondente. Para fazer isso, a dimensão de filtro deve ser diferente da dimensão de direcionamento da consulta. Para obter mais informações sobre agrupamento, consulte esta [seção](query-grouping-management.md).

   Você também pode adicionar mais critérios usando o [Construtor de expressões](../../v8/start/filter-conditions.md#using-and--or--except) e combinando-o com as opções lógicas AND, OR e EXCEPT.

   Salve seu filtro se quiser reutilizá-lo posteriormente.

## Adicionar dados {#adding-data}

As colunas adicionais permitem coletar informações adicionais sobre a população de destino, como, por exemplo, números de contrato, assinaturas de boletins informativos ou origem. Esses dados podem ser armazenados no banco de dados do Adobe Campaign ou em um banco de dados externo.

O link **[!UICONTROL Add data...]** permite selecionar os dados adicionais a serem coletados.

![Caixa de diálogo da atividade Query com o link Add data na seção Complementary information realçada.](assets/wf_add_data_link.png){width="70%" align="center" zoomable="yes"}

Comece selecionando o tipo de dado a ser adicionado:

![Assistente de dados adicionais com as opções Dados vinculados à dimensão do filtro, Dados externos e Uma apresentação de oferta.](assets/wf_add_data_1st_option.png){width="70%" align="center" zoomable="yes"}

* Selecione **[!UICONTROL Data linked to the filtering dimension]** para selecionar os dados no banco de dados do Adobe Campaign.
* Selecione **[!UICONTROL External data]** para adicionar dados de um banco de dados externo. Essa opção só estará disponível se você tiver adquirido a opção **Federated Data Access**. Para obter mais informações, consulte [Acessar um banco de dados externo (FDA)](accessing-an-external-database-fda.md).
* Selecione a opção **[!UICONTROL An offer proposition]** para adicionar um conjunto de colunas que permitem armazenar a melhor apresentação gerada pelo mecanismo de oferta. Essa opção só estará disponível se você tiver adquirido o módulo **Interaction** .

Se nenhum módulo opcional estiver instalado na plataforma, esse estágio não será exibido. Você será direcionado ao próximo estágio.

Para adicionar dados do banco de dados do Adobe Campaign:

1. Selecione o tipo de dados que deseja adicionar. Estes podem ser dados pertencentes à dimensão do filtro ou dados armazenados em tabelas vinculadas.

   ![Campos Select para adicionar etapa com Dados da dimensão do filtro selecionados e Dados vinculados à dimensão do filtro.](assets/query_add_columns.png){width="70%" align="center" zoomable="yes"}

1. Se os dados pertencerem à dimensão de filtro da consulta, basta selecioná-la na lista de campos disponíveis para exibi-la nas colunas de output.

   ![Dados para adicionar a etapa listando campos de destinatários como campos disponíveis e as colunas de saída escolhidas, incluindo a Empresa.](assets/wf_add_data_field_selection.png){width="70%" align="center" zoomable="yes"}

   Você pode adicionar:

   * Um campo calculado com base nos dados obtidos da população de destino ou em um agregado (número de compras pendentes no último mês, quantidade média de um recibo, etc.). Para obter um exemplo, acesse [Selecionar dados](targeting-workflows.md).
   * Um novo campo, criado por meio do botão **[!UICONTROL Add]** à direita da lista de colunas de output.

     Também é possível adicionar uma coleção de informações, por exemplo, uma lista de contratos, as últimas 5 entregas etc. As coleções coincidem com os campos que podem ter múltiplos valores para o mesmo perfil (relação 1-N). Para obter mais informações, consulte [Editar dados adicionais](targeting-workflows.md#edit-additional-data).

Para adicionar uma coleção de informações vinculadas a uma população direcionada:

1. Na primeira etapa do assistente, selecione a opção **[!UICONTROL Data linked to the filtering dimension]**:
1. Selecione a tabela que contém as informações que você deseja coletar e clique em **[!UICONTROL Next]**.

   ![Campos Select para adicionar etapa com Dados vinculados à dimensão do filtro selecionado e uma árvore de tabelas vinculadas.](assets/wf_add_data_linked_table.png){width="70%" align="center" zoomable="yes"}

1. Se necessário, especifique o número de elementos da coleção que você deseja manter ao selecionar um dos valores no campo **[!UICONTROL Data collected]**. Por padrão, todas as linhas da coleção são recuperadas e filtradas de acordo com as condições especificadas na etapa a seguir.

   * Se um único elemento da coleção coincide com as condições de filtragem desta coleção, selecione **[!UICONTROL Single row]** no campo **[!UICONTROL Data collected]**.

     >[!IMPORTANT]
     >
     >Esse modo otimiza a consulta SQL gerada graças a uma junção direta dos elementos de coleção.
     >
     >Se a condição inicial não for respeitada, o resultado pode ser falho (linhas ausentes ou sobrepostas).

   * Se você optar por recuperar várias linhas (**[!UICONTROL Limit the line count]**), será possível especificar o número de linhas a serem coletadas.
   * Se as colunas coletadas contiverem agregados, por exemplo, o número de falhas declaradas, a despesa média em um site, entre outras informações, você pode usar o valor **[!UICONTROL Aggregates]**.

   ![Etapa de parâmetros gerais com a lista de Dados coletados aberta: Todas as linhas, Limitar a contagem de linhas, Agregações, Mesclar.](assets/query_add_collection_param.png){width="70%" align="center" zoomable="yes"}

1. Especifique a subseleção da coleção.

   ![A etapa do filtro da coleção com as condições Rótulo contém ofertas e Data de criação após uma determinada data.](assets/query_add_columns_collection_filter.png){width="70%" align="center" zoomable="yes"}

1. Se você selecionou a opção **[!UICONTROL Limit the line count]**, defina a ordem na qual os dados coletados serão filtrados. Quando o número de linhas coletadas for maior que o número de linhas especificado a ser mantido, a ordem de filtragem permite que você especifique quais linhas manter.

## Exemplo: direcionamento em atributos de destinatários simples {#example--targeting-on-simple-recipient-attributes}

No exemplo a seguir, a consulta busca identificar homens que moram na França com idades entre 18 e 30. Este consulta será usado em um fluxo de trabalho que visa fazer uma oferta exclusiva, por exemplo.

>[!NOTE]
>
>Exemplos adicionais de consulta são apresentados em [Consultar a tabela de destinatários](querying-recipient-table.md).

1. Nomeie a consulta e selecione o link **[!UICONTROL Edit query...]**.
1. Selecione **[!UICONTROL Filtering conditions]** na lista de tipos de filtros disponíveis.
1. Insira os diferentes critérios para o target proposto. Os critérios são combinados usando a opção AND. Para ser incluído na seleção, os destinatários terão de cumprir as quatro condições seguintes:

   * Destinatários cujo título é &quot;Sr.&quot; (também é possível encontrar pelo campo **Gênero** e selecionar **Masculino** como valor).
   * Destinatários abaixo de 30 anos.
   * Destinatários acima de 18 anos.
   * Destinatários que vivem na França.

   ![Filtro de consulta com gênero igual a Masculino, idade de 18 a 30 e região dos EUA igual a Oeste.](assets/query_example.png){width="70%" align="center" zoomable="yes"}

   Você pode exibir o SQL correspondente com sua combinação de critérios:

   ![Consulta SQL nativa gerada a partir dos critérios de filtro sobre gênero, idade e região.](assets/query_example_sql.png){width="70%" align="center" zoomable="yes"}

1. Você pode verificar se os seus critérios estão corretos visualizando os destinatários que correspondam a sua consulta na guia relevante:

   ![Guia de visualização da consulta listando três destinatários correspondentes, com uma contagem de 3.](assets/query_example_preview.png){width="70%" align="center" zoomable="yes"}

1. Salve os filtros para usá-los posteriormente clicando em **[!UICONTROL Finish]** > **[!UICONTROL OK]**.
1. Continue editando seu fluxo de trabalho adicionando outras atividades a ele. Depois de iniciado e após o término da etapa da consulta anterior, o número de destinatários encontrados será exibido. Você pode exibir mais detalhes usando o menu pop-up do mouse (clique com o botão direito do mouse na transição > **[!UICONTROL Display the target...]**).

   ![Atividade de Consulta de Fluxo de Trabalho com uma transição de saída rotulada 3 - Resultado mostrando o número de destinatários encontrados.](assets/query_example_result.png){width="70%" align="center" zoomable="yes"}

## Parâmetros de saída {#output-parameters}

* tableName
* esquema
* recCount

Esse conjunto de três valores identifica a população de destino da consulta. **[!UICONTROL tableName]** é o nome da tabela que registra os identificadores de público-alvo, **[!UICONTROL schema]** é o esquema da população (normalmente, nms:recipient) e **[!UICONTROL recCount]** é o número de elementos na tabela.

Este valor é o esquema da tabela de trabalho. Esse parâmetro é válido para todas as transições com **[!UICONTROL tableName]** e **[!UICONTROL schema]**.

## Otimização das queries {#optimizing-queries}

A seção abaixo fornece as práticas recomendadas para otimizar as queries executadas no Adobe Campaign, a fim de limitar a carga de trabalho no banco de dados e melhorar a experiência do usuário.

### Associações e índices {#joins-and-indexes}

* Consultas eficientes dependem de índices.
* Use um índice para todas as associações.
* A definição de links no esquema determinará as condições da associação. A tabela vinculada deve ter um índice exclusivo na chave primária e a associação deve estar nesse campo.
* Realize associações definindo chaves em campos numéricos em vez de campos de string.
* Evite realizar associações externas. Sempre que possível, use o registro Zero ID para obter a funcionalidade de associação externa.
* Use o tipo de dados correto para associações.

  Certifique-se de que a `where` cláusula tenha o mesmo tipo do campo.

  Um erro comum é: `iBlacklist='3'` where `iBlacklist` é um campo numérico e `3` significa um valor de texto.

  Verifique se você sabe qual será o plano de execução da consulta. Evite varreduras completas de tabelas, especialmente para consultas em tempo real ou consultas quase em tempo real em execução a cada minuto.

### Funções {#functions}

* Cuidado com funções como `Lower(...)`. Quando a função Lower é usada, o Index não é usado.
* Verifique cuidadosamente as consultas usando a instrução &quot;like&quot; ou as instruções &quot;upper&quot; ou &quot;lower&quot;. Aplique &quot;Upper&quot; na entrada do usuário, não no campo do banco de dados.

### Dimensões de filtro {#filtering-dimensions}

Use a dimensão do filtro da consulta em vez de usar o operador &quot;exists such as&quot;.

![Existem condições de filtro usando logs de entrega de destinatário (broadLog), como, com nome interno igual a uma entrega.](assets/optimize-queries-filtering.png){width="70%" align="center" zoomable="yes"}

Em consultas, as condições &quot;exists such as&quot; em filtros não são eficientes. Elas são o equivalente de uma subconsulta no SQL:

`select iRecipientId from nmsRecipient where iRecipientId IN (select iRecipientId from nmsBroadLog where (...))`

A prática recomendada é usar a dimensão do filtro da consulta:

![Dimensão de direcionamento Destinatários com a dimensão de filtro definida como Logs de entrega do destinatário.](assets/optimize-queries-filtering2.png){width="70%" align="center" zoomable="yes"}

O equivalente da dimensão do filtro no SQL é a associação interna:

`select iRecipientId from nmsRecipient INNER JOIN nmsBroadLog ON (...)`

Para saber mais sobre as dimensões do filtro, consulte [Criar um fluxo de trabalho](build-a-workflow.md).

### Arquitetura {#architecture}

* Crie uma plataforma de desenvolvimento com volumes, parâmetros e arquitetura semelhantes à plataforma de produção.
* Use os mesmos valores para os ambientes de desenvolvimento e produção. Na medida do possível, use as mesmas opções de:

  * sistema operacional,
  * versão,
  * data,
  * aplicação,
  * volumes.

  >[!NOTE]
  >
  >Um recurso que funciona em um ambiente de desenvolvimento pode não funcionar em um ambiente de produção onde os dados podem ser diferentes. Tente identificar as principais diferenças para antecipar os riscos e preparar soluções.

* Faça configurações que correspondam aos volumes de target. Grandes volumes exigem configurações específicas. Uma configuração que funcionou para 100.000 destinatários pode não funcionar para 10.000.000 destinatários.

  Considere como o sistema será dimensionado quando ele for acionado. Só porque algo funciona em pequena escala não significa que seja adequado com volumes maiores. Os testes devem ser feitos com volumes semelhantes aos da produção. Você também deve avaliar o efeito das alterações nos volumes (número de chamadas, tamanho do banco de dados) nas horas de pico, dias de pico e ao longo da vida útil do projeto.
