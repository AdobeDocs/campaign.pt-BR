---
title: Criar workflows para construção do target
description: Saiba como criar públicos-alvo em um fluxo de trabalho
feature: Query Editor, Data Management
version: Campaign v8, Campaign Classic v7
exl-id: 27be9d5a-168c-470e-a480-f3c71858fc75
TQID: 'https://experienceleague.adobe.com/njUqAgkAYMjYMBQvnwt9HOO0aBNX8BRmKJZeccYejhc'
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
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 77%
---
# Criar um fluxo de trabalho de direcionamento{#target-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir dimensões de filtragem e direcionamento, criar consultas com dados adicionais, segmentar dados com União, Interseção, Exclusão e Divisão e gerenciar dados para criar vários destinos de entrega.

>[!ENDSHADEBOX]

O fluxo de trabalho pode ser usado para consultar o banco de dados e segmentar seus dados. O módulo de fluxo de trabalho do Campaign é uma ferramenta poderosa para executar atividades de gerenciamento de dados, extrair, enriquecer e transformar dados, gerenciar públicos e refinar populações.

Os fluxos de trabalho de segmentação permitem que você crie vários targets de entrega. Você pode criar queries, definir uniões ou exclusões com base em critérios específicos, adicionar agendamento, graças às atividades do fluxo de trabalho. O resultado desse target pode ser transferido automaticamente para uma lista que pode servir como direcioncimento das ações de entrega

Além dessas atividades, as opções de Gestão de Dados permitem manipular dados e acessar funções avançadas para solucionar problemas complexos de direcionamento. Para obter mais informações, consulte [Gerenciamento de dados](targeting-workflows.md#data-management).

Todas essas atividades podem ser encontradas na primeira guia do fluxo de trabalho.

>[!NOTE]
>
>As atividades de direcionamento estão detalhadas em [Sobre atividades de fluxo de trabalho](activities.md).

Os workflows de direcionamento podem ser criados e editados por meio do nó **[!UICONTROL Profiles and Targets > Jobs > Targeting workflows]** da árvore do Adobe Campaign ou através do menu **[!UICONTROL Profiles and Targets > Targeting workflows]** da página inicial.

![Lista de fluxos de trabalho para construção do target no console do cliente em Perfis e destinos, com fluxos de trabalho existentes e um botão Criar.](assets/target_wf.png)

Os fluxos de trabalho de segmentação dentro da estrutura de uma campanha são armazenados com todos os fluxos de trabalho da campanha.

## Etapas principais para criar um workflow de direcionamento {#implementation-steps-}

As etapas para a criação de um fluxo de trabalho de direcionamento estão detalhadas nestas seções:

1. **Identificar** dados no banco de dados – Consulte [Criar consultas](#create-queries)
1. **Preparar** dados para atender às necessidades da entrega – Consulte [Enriquecer e modificar dados](#enrich-and-modify-data)
1. **Usar** dados para executar atualizações ou dentro de uma entrega – Consulte [Atualizar o banco de dados](use-workflow-data.md#update-the-database)

Os resultados de todos os enriquecimentos e todos tratamentos realizados no direcionamento são armazenados e acessíveis em campos de personalização, principalmente para usar criação de mensagens personalizadas. Para obter mais informações, consulte [Dados de target](use-workflow-data.md#target-data).

## Dimensões de filtragem e direcionamento {#targeting-and-filtering-dimensions}

Durante as operações de segmentação de dados, a chave de direcionamento é mapeada para uma dimensão de filtro. A dimensão de direcionamento permite definir a população de destino da operação: destinatários, beneficiários de contrato, operadores, assinantes etc. A dimensão de filtro permite selecionar a população com base em determinados critérios: titulares de contratos, assinantes de boletins informativos, etc.

Por exemplo, para selecionar clientes que têm uma apólice de seguro de vida por mais de 5 anos, selecione a seguinte dimensão de direcionamento: **Clients** e a seguinte dimensão do filtro: **Contract holder**. Você pode definir as condições de filtragem na atividade de consulta

Durante o estágio de seleção da dimensão de direcionamento, somente as dimensões de filtro compatíveis são apresentadas na interface.

Essas duas dimensões devem estar relacionadas. Assim, o conteúdo da lista **[!UICONTROL Filtering dimension]** depende da dimensão de direcionamento especificada no primeiro campo.

Por exemplo, para destinatários (**destinatários**), as seguintes dimensões de filtro estarão disponíveis:

![Caixa de diálogo de consulta com Destinatários da dimensão de Direcionamento e a lista Dimensão de filtragem aberta, mostrando o log de entrega do destinatário.](assets/query-filter-dimensions.png)

Enquanto para **Visitors**, a lista conterá as seguintes dimensões de filtro:

![Caixa de diálogo de consulta com Visitantes da dimensão de Direcionamento e a lista Dimensão de filtragem aberta, mostrando a inscrição de Visitante.](assets/query-filter-dimension-2.png)

## Criar consultas {#create-queries}

### Trabalhar com dados adicionais {#select-data}

Uma atividade **[!UICONTROL Query]** permite que você selecione dados básicos para criar a população de destino. Para obter mais informações, consulte [Criar uma consulta](query.md#creating-a-query).

Também é possível usar as seguintes atividades para consultar e refinar dados do banco de dados: [Incremental query](incremental-query.md) e [Read list](read-list.md).

É possível coletar dados adicionais para serem encaminhados e processados durante o ciclo de vida do fluxo de trabalho. Para obter mais informações, consulte [Adicionar dados](query.md#adding-data) e [Editar dados adicionais](#edit-additional-data).

### Editar dados adicionais {#edit-additional-data}

Após adicionar os dados adicionais, você pode editá-los ou utilizá-los para refinar o target definido na atividade de consulta.

O link **[!UICONTROL Edit additional data...]** permite visualizar os dados adicionados e modificá-los ou adicioná-los.

![Atividade Query com o link Edit additional data destacado em Complementary information.](assets/edit-additional-data.png)

Para adicionar dados às colunas de output definidas anteriormente, selecione-os na lista de campos disponíveis. Para criar uma nova coluna de output, clique no ícone **[!UICONTROL Add]** e, em seguida, selecione o campo e clique em **[!UICONTROL Edit expression]**.

![Janela de colunas adicionais com campos disponíveis, colunas de saída e o ícone Adicionar realçado para criar uma coluna de saída.](assets/query_add_an_output_column.png)

Clique no botão **Seleção avançada**.

![Selecione uma janela de expressão listando campos de destinatário, com o botão Advanced selection na parte inferior.](assets/query_add_an_output_column_formula.png)

Defina um modo de cálculo para que o campo seja adicionado, como, por exemplo, uma agregação.

![Etapa de tipo de fórmula com Process em uma função de agregação selecionada e a opção Sum escolhida.](assets/query_add_aggregate.png)

A opção **[!UICONTROL Add a sub-item]** permite anexar dados calculados à coleção. Isso permite selecionar os dados adicionais da coleção ou definir cálculos agregados em elementos de coleção.

O subelementos será representado na subárvore da coleção em que são mapeados.

As coleções são mostradas na subguia **[!UICONTROL Collections]**. Você pode filtrar os elementos coletados clicando no ícone **[!UICONTROL Detail]** da coleção selecionada. O assistente de filtro permite selecionar os dados coletados e especificar as condições de filtragem a serem aplicadas aos dados na coleção.

### Refinar um público alvo usando dados adicionais {#refine-the-target-using-additional-data}

Os dados adicionais coletados podem capacitá-lo a refinar a filtragem de dados no banco de dados. Para fazer isso, clique no link **[!UICONTROL Refine the target using additional data...]**: isso permite filtrar os dados adicionados.

![Atividade Query com o Refine o destino usando o link de dados adicional realçado.](assets/wf_add_data_use_additional_data.png)

### Uniformizar dados {#homogenize-data}

Em **[!UICONTROL Union]** ou **[!UICONTROL Intersection]** digite atividades, é possível escolher manter apenas os dados adicionais compartilhados para manter a consistência dos dados. Nesse caso, a tabela de trabalho de saída temporária dessa atividade conterá apenas os dados adicionais encontrados em todos os conjuntos de entradas.

![Atividade de interseção com a opção Usar somente dados adicionais comuns realçada e selecionada.](assets/use-common-add-data-only.png)

### Reconciliar com dados adicionais {#reconciliation-with-additional-data}

Durante as fases de reconciliação de dados (atividades **[!UICONTROL Union]**, **[!UICONTROL Intersection]** etc.), é possível selecionar as colunas a serem utilizadas para a reconciliação de dados das colunas adicionais. Para fazer isso, configure uma reconciliação em uma seleção de colunas e especifique o conjunto principal. Em seguida, selecione as colunas na coluna inferior da janela, como mostrado no exemplo a seguir:

![Atividade de interseção com uma seleção de colunas escolhidas, um conjunto principal e as Colunas usadas para a lista de junção.](assets/select-column-and-join.png)

Selecione uma expressão e confirme.

![Selecione uma janela de expressão para uma interseção, listando campos sob Targeting dimension com o número da conta selecionado.](assets/select-column-and-join-2.png)


### Criar subconjuntos {#create-subsets}

A atividade **[!UICONTROL Split]** permite criar subconjuntos em critérios definidos por consultas de extração. Para cada subconjunto, ao editar uma condição de filtro na população, você acessará a atividade de consulta padrão que permite definir as condições de segmentação de target.

Você pode dividir um target em vários subconjuntos usando apenas dados adicionais como condições de filtragem ou como complemento aos dados de target. Você também pode usar dados externos se tiver comprado a opção **Federated Data Access**.

Para obter mais informações, consulte [Criar subconjuntos usando a atividade Split](#create-subsets-using-the-split-activity).

## Segmentar dados {#segment-data}

### Combinar vários públicos alvos (União) {#combine-several-targets--union-}

A atividade de união permite combinar o resultado de várias atividades em uma transição. Os conjuntos não precisam ser necessariamente homogêneos.

![Atividade Union com as opções de Reconciliação Keys somente, Todas as colunas compartilhadas e Uma seleção de colunas.](assets/union-keys-only.png)

As seguintes opções de reconciliação de dados estão disponíveis:

* **[!UICONTROL Keys only]**

  Essa opção pode ser usada se as populações de entrada forem homogêneas.

* **[!UICONTROL All columns in common]**

  Esta opção permite reconciliar dados baseado em todas as colunas comuns para as várias populações do target.

  O Adobe Campaign identifica colunas com base em seu nome. Um limite de tolerância é aceito: uma coluna &#39;Email&#39; pode ser reconhecida como idêntica a uma coluna &#39;@email&#39;, por exemplo.

* **[!UICONTROL A selection of columns]**

  Selecione essa opção para definir a lista de colunas na qual a reconciliação de dados será aplicada.

  Comece selecionando o conjunto principal (aquele que contém os dados de origem) e as colunas a serem usadas na associação.

  ![Atividade de união com Uma seleção de colunas, um conjunto Principal e a origem e a conta de colunas de junção sendo selecionadas.](assets/join-reconciliation-options.png)

  >[!CAUTION]
  >
  >Durante a reconciliação de dados, não haverá a eliminação da duplicação das populações.

  Você pode restringir o tamanho da população a um determinado número de registros. Para fazer isso, clique na opção adequada e especifique o número de registros a serem mantidos.

  Além disso, especifique a prioridade das populações de entrada: a seção inferior da janela lista as transições de entrada da atividade de união e permite organizá-las com as setas azuis à direita da janela.

  Os registros serão retirados primeiro da população da primeira transição de entrada na lista, e, se o máximo não tiver sido atingido, eles serão retirados da população da segunda transição de entrada e etc.

  ![Atividade Union com Limit the size of the population generated checked e as Prioridades das populações de entrada.](assets/join_limit_nb_priority.png)

### Extrair dados conjuntos (Intersecção) {#extract-joint-data--intersection-}

![Populações A, B e C com contornos que marcam as áreas cobertas por união, interseção e exclusão.](assets/traitements.png)

A intersecção permite recuperar apenas as linhas compartilhadas pelas populações de transições de entrada. Essa atividade deve ser configurada como a atividade de união.

Além disso, é possível manter apenas uma seleção de colunas ou apenas as colunas compartilhadas pela população de entrada.

A atividade de intersecção é detalhada na seção [Intersection](intersection.md).

### Excluir uma população (Exclusão) {#exclude-a-population--exclusion-}

A atividade de exclusão permite excluir os elementos de uma população de destino diferente. A dimensão de direcionamento de output dessa atividade será do conjunto principal.

Quando necessário, é possível manipular as tabelas de entrada. De fato, para excluir um target de outra dimensão, esse target deve ser devolvido à mesma dimensão de direcionamento como o target principal. Para fazer isso, clique no botão **[!UICONTROL Add]** e especifique as condições de alteração da dimensão.

A reconciliação de dados é realizada por meio de um identificador, alterando o eixo ou uma junção.

![Atividade de exclusão com a caixa de diálogo Definição de exceção aberta, com o conjunto de Exclusão e as opções Alterar dimensão.](assets/exclusion-add-rule.png)

### Criar subconjuntos usando a atividade de Split {#create-subsets-using-the-split-activity}

A atividade **[!UICONTROL Split]** é uma atividade padrão que permite criar os conjuntos necessários por meio de uma ou várias dimensões de filtro, bem como gerar uma transição de output por subconjunto ou uma transição exclusiva.

Os dados adicionais transmitidos pela transição de entrada podem ser usados nos critérios de filtragem.

Para configurá-lo, primeiro é necessário selecionar os critérios:

1. No fluxo de trabalho, arraste e solte uma atividade **[!UICONTROL Split]**.
1. Na guia **[!UICONTROL General]**, selecione a opção desejada: **[!UICONTROL Use data from the target and additional data]**, **[!UICONTROL Use the additional data only]** ou **[!UICONTROL Use external data]**.
1. Se a opção **[!UICONTROL Use data from the target and additional data]** for selecionada, a dimensão de direcionamento permitirá o uso de todos os dados transmitidos pela transição de entrada.

   ![Divida a guia Geral da atividade com a opção Usar dados do destino e dados adicionais e a lista de dimensões de filtragem.](assets/split-general-tab-options.png)

   Quando subconjuntos são criados, os parâmetros de filtragem mencionados anteriormente são usados.

   Para definir condições de filtragem, escolha a opção **[!UICONTROL Add a filtering condition on the inbound population]** e clique no link **[!UICONTROL Edit...]**. Em seguida, especifique as condições de filtragem para criar esse subconjunto.

   ![Guia Dividir subconjuntos de atividades com Adicionar uma condição de filtragem na população de entrada selecionada e no link Editar.](assets/split-subset-config-all-data.png)

   Um exemplo de uso das condições de filtragem na atividade **[!UICONTROL Split]** para segmentar o público alvo em diferentes públicos é descrito em [Fluxo de trabalho de entrega entre canais](cross-channel-delivery-workflow.md).

   O campo **[!UICONTROL Label]** permite que você dê um nome ao subconjunto recém-criado, que corresponderá à transição de saída.

   Você também pode atribuir um código de segmento ao subconjunto para identificá-lo e usá-lo para direcionar a população.

   Se necessário, você pode alterar as dimensões de direcionamento e de filtro individualmente para cada subconjunto que deseja criar. Para fazer isso, edite a condição de filtragem do subconjunto e verifique a opção **[!UICONTROL Use a specific filtering dimension]**.

   ![Caixa de diálogo de consulta com a opção Usar uma dimensão de filtragem específica marcada, acima do direcionamento e das dimensões de filtragem.](assets/split-subset-config-specific-filtering.png)

1. Se a opção **[!UICONTROL Use the additional data only]** for selecionada, somente os dados adicionais serão oferecidos para a filtragem do subconjunto.

1. Se a opção **Federated Data Access** estiver habilitada, o campo **[!UICONTROL Use external data]** permitirá processar dados em um banco de dados externo já configurado ou criar uma nova conexão com um banco de dados.

Em seguida, precisamos adicionar novos subconjuntos:

1. Clique no botão **[!UICONTROL Add]** para definir as condições de filtragem.

   ![Divida a guia Subconjuntos da atividade com o botão Adicionar realçado para criar uma nova guia de subconjunto ao lado de Subconjunto.](assets/wf_split_add_a_tab.png)

1. Defina a dimensão do filtro na guia **[!UICONTROL General]** da atividade (veja acima). Ela se aplica a todos os subconjuntos por padrão.

   ![Guia Subconjuntos da atividade dividida mostrando as guias do Subconjunto A, B e C e as opções de condição de filtragem para o Subconjunto B.](assets/wf_split_edit_filtering.png)

1. Se necessário, você pode alterar a dimensão de filtro para cada subconjunto individualmente. Isso permite criar um conjunto para todos os titulares de cartões Gold, um para todos os destinatários que clicaram no boletim informativo mais recente e um terceiro para pessoas entre 18 e 25 anos que fizeram uma compra na loja nos últimos 30 dias, tudo usando a mesma atividade de Split. Para fazer isso, selecione a opção **[!UICONTROL Use a specific filtering dimension]** e selecione o contexto da filtragem de dados.

Após a criação dos subconjuntos, por padrão, a atividade de split mostrará tantas transições de output quanto houver subconjuntos:

![Fluxo de trabalho no qual uma atividade Split tem três transições de saída, Subconjunto 1, Subconjunto 2 e Subconjunto 3, para separar atividades.](assets/wf_split_multi_outputs.png)

Você pode agrupar todos esses subconjuntos em uma única transição de output. Nesse caso, o link para os respectivos subconjuntos será visível no código do segmento, por exemplo. Para fazer isso, selecione a opção **[!UICONTROL Generate all subsets in the same table]**.

![Divida a guia General da atividade com a opção Generate all subsets in the same table marcada e realçada.](assets/wf_split_single_output.png)

Por exemplo, você pode colocar uma única atividade de delivery e personalizar o conteúdo do delivery com base no código do segmento de cada conjunto de recipients.


Subconjuntos também podem ser criados usando a atividade **[!UICONTROL Cells]**. Para obter mais informações, consulte a seção [Cells](cells.md).

### Usar dados direcionados {#using-targeted-data}

Depois que os dados forem identificados e preparados, eles poderão ser usados nos seguintes contextos:

* Você pode atualizar os dados no banco de dados após a manipulação de dados nos vários estágios do fluxo de trabalho.

  Para obter mais informações, consulte [Atualizar dados](update-data.md).

* Você também pode atualizar o conteúdo de listas existentes.

  Para obter mais informações, consulte [Atualizar lista](list-update.md).

* Você pode preparar ou iniciar entregas no fluxo de trabalho diretamente.

  Para obter mais informações, consulte [Entrega](delivery.md), [Controle de entrega](delivery-control.md) e [Entrega contínua](continuous-delivery.md).

## Gerenciamento de dados {#data-management}

No Adobe Campaign, a Gestão de Dados combina um conjunto de atividades para resolver problemas complexos de direcionamento oferecendo ferramentas mais eficientes e flexíveis. Isso permite implementar uma gestão consistente de todas as comunicações com um contato usando informações relacionadas a seus contratos, assinaturas, reatividade a entregas, etc. A Gestão de Dados permite acompanhar o ciclo de vida dos dados durante as operações de segmentação, especificamente:

* Simplificação e otimização de processos de segmentação, ao incluir dados que não são modelados no datamart (criando novas tabelas: extensão local para todo fluxo de trabalho de segmentação, dependendo da configuração).
* Manutenção e transmissão de cálculos de buffer, especialmente durante as fases de construção do target ou para administração de banco de dados.
* Acesso a bases externas (opcional): bancos de dados heterogêneos considerados durante o processo de direcionamento.

Para implementar essas operações, o Adobe Campaign oferece:

* Atividades de coleção de dados: [File transfer](file-transfer.md), [Data loading (file)](data-loading-file.md), [Data loading (RDBMS)](data-loading-rdbms.md) e [Update data](update-data.md). Essa primeira etapa de coleta de dados prepara os dados para que ele seja processado em outras atividades. Vários parâmetros precisam ser monitorados para garantir que o fluxo de trabalho seja executado corretamente e forneça os resultados esperados. Por exemplo, ao importar os dados, a chave primária (Pkey) para esses dados deve ser única para cada registro.
* As atividades de direcionamento foram aprimoradas com as opções de gerenciamento de dados: [Consulta](query.md), [União](union.md), [Interseção](intersection.md) e [Divisão](split.md). Isso permite configurar uma união ou uma intersecção entre dados de diferentes dimensões de direcionamento, desde que a reconciliação dos dados seja possível.
* Atividades de transformação de dados: [Enrichment](enrichment.md) e [Change dimension](change-dimension.md).

>[!CAUTION]
>
>Quando dois fluxos de trabalho são vinculados, a exclusão de um elemento de tabela de origem não significa que todos os dados vinculados a ele serão excluídos.
>  
>Por exemplo, excluir um destinatário por meio de um fluxo de trabalho não resultará na exclusão de todo o histórico de entrega. No entanto, excluir um destinatário diretamente na pasta &#39;Recipients&#39; resultará na exclusão de todos os dados vinculados a este destinatário.

### Enriquecer e modificar dados {#enrich-and-modify-data}

Além da dimensão de direcionamento, a dimensão de filtro permite especificar a natureza dos dados coletados. Consulte [Direcionamento e dimensões de filtragem](targeting-workflows.md#targeting-and-filtering-dimensions).

Os dados identificados e coletados podem ser enriquecidos, agregados e manipulados para otimizar a construção de target. Para fazer isso, além das atividades de manipulação de dados detalhadas em [esta seção](#segmen-data), use o seguinte:

* A atividade **[!UICONTROL Enrichment]** permite adicionar colunas momentaneamente a um esquema, bem como adicionar informações a determinados elementos. Ela é detalhada na seção [Enrichment](enrichment.md) do repositório de atividades.
* A atividade **[!UICONTROL Edit schema]** permite modificar a estrutura de um esquema. Ela é detalhada na seção [Edit schema](edit-schema.md) do repositório de atividades.
* A atividade **[!UICONTROL Change dimension]** permite alterar a dimensão de direcionamento durante o ciclo de construção do target. Ela é detalhada na seção [Change dimension](change-dimension.md).
