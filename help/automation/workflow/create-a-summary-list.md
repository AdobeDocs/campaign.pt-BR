---
product: campaign
title: Criar uma lista de resumo
description: Criar uma lista de resumo
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 86dee66a-357a-4927-916e-51cde6c006d5
TQID: 'https://experienceleague.adobe.com/-pe9wOpEgZGYZg-mC5EBSQ6sH-pxsLC1HvUEnVxVBPM'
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
source-wordcount: '1288'
ht-degree: 75%
---
# Criar uma lista de resumo{#creating-a-summary-list}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como carregar um arquivo, enriquecer os dados por meio de um link para uma tabela de referência, atualizar o banco de dados após uma reconciliação e criar uma lista de resumo para poder criar uma exibição global dos dados enriquecidos.

>[!ENDSHADEBOX]

Esse caso de uso detalha a criação de um fluxo de trabalho, que, após coletar arquivos e a passar por vários enriquecimentos, permite criar uma lista de resumo. O exemplo é baseado em uma lista de contatos que compraram em uma loja.

![Diagrama de Fluxo de Trabalho: File collector, Data loading (file), Enrichment, Update data, Enrichment 2, List update e a Wait.](assets/uc2_enrich_overview.png)

A seguinte estrutura de dados é usada:

![Estrutura de dados: tabelas de compras e de contatos vinculadas e uma tabela de lojas separada com refStoreName e zipCodeRef.](assets/uc2_enrich_data.png)

Seu objetivo é:

* Para utilizar as várias opções da atividade de enriquecimento
* Para atualizar os dados do banco de dados após uma reconciliação
* Para criar uma &quot;visualização&quot; global dos dados enriquecidos

Para criar uma lista de resumo, siga estas etapas:

1. Coleta e carregamento de um arquivo &quot;Compras&quot; na tabela de trabalho do fluxo de trabalho
1. Enriquecimento dos dados importados ao criar um link para uma tabela de referência
1. Atualização da tabela &quot;Compras&quot; com os dados enriquecidos
1. Enriquecimento dos dados &quot;Contatos&quot; com um cálculo agregado da tabela &quot;Compras&quot;
1. Criação da lista de resumo

## Etapa 1: carregar o arquivo e reconciliar os dados importados {#step-1--loading-the-file-and-reconciling-the-imported-data}

Os dados a serem carregados são dados relacionados com &quot;Comprar&quot; com o seguinte formato:

```
Product Name;Product price;Store
Computer;2000;London 3
Tablet;600;Cambridge
Computer;2000;London 5
Computer;2000;London 8
Tablet;600;Cambridge
Phone;500;London 5
```

Esses dados estão contidos em um arquivo de texto &quot;Purchases.txt&quot;.

1. Adicione as atividades do **File collector** e **Data loading (file)** ao fluxo de trabalho.

   A atividade **File collector** permite coletar e enviar arquivos de e para o servidor do Adobe Campaign.

   A atividade **Data loading (file)** permite enriquecer a tabela de trabalho do fluxo de trabalho com os dados coletados. Para obter mais informações sobre esta atividade, consulte [Carregamento de dados (arquivo)](data-loading-file.md).

1. Configure a atividade **File collector** para coletar arquivos de texto (*&#42;txt) do diretório selecionado.

   ![Atividade do coletor de arquivos: guia Diretory com o filtro *.txt e a opção Process file nonexistence marcadas.](assets/uc2_enrich_collecteur.png)

   A atividade **File collector** permite gerenciar a ausência de um arquivo no diretório de origem. Para fazer isso, marque a opção **[!UICONTROL Process file nonexistence]**. Neste fluxo de trabalho, uma atividade **Wait** foi adicionada para tentar outra coleção de arquivos se estiver ausente no diretório no momento da coleta.

1. Configure a atividade **Data loading (file)** usando um arquivo de amostra com o mesmo formato dos dados a serem importados.

   ![Atividade de carregamento de dados (arquivo) com Purchases.txt como arquivo de exemplo e visualização de productName, productPrice, storeName.](assets/uc2_enrich_chargement1.png)

   Clique no link **[!UICONTROL Click here to change the file format...]** para renomear as colunas usando os nomes e rótulos internos da tabela “Compras”.

   ![Janela de formato de arquivo com colunas productName, productPrice e storeName, separador de ponto-e-vírgula e primeira linha como cabeçalho.](assets/uc2_enrich_chargement2.png)

Após importar os dados, o enriquecimento é executado criando um link para uma tabela de referência que corresponde ao esquema &quot;Lojas&quot;.

Adicione a atividade de Enrichment e a configure como a seguir:

1. Selecione o conjunto principal de dados da atividade **Data loading (file)**.

   ![Atividade de enriquecimento com Carregamento de dados (arquivo) como o Conjunto principal, além dos links Adicionar dados e Editar dados adicionais.](assets/uc2_enrich_enrich1.png)

1. Clique em **[!UICONTROL Add data]** e selecione a opção **[!UICONTROL A link]**.

   ![Selecione o tipo de dados para adicionar a janela com a opção de link A selecionada.](assets/uc2_enrich_enrich2.png)

1. Selecione a opção **[!UICONTROL Define a collection]**.
1. Selecione o esquema &quot;Lojas&quot; como target.

   ![Definição de link: defina uma coleção selecionada como o tipo de link, com o esquema Lojas como o esquema de destino.](assets/uc2_enrich_enrich3.png)

Para obter mais informações sobre os vários tipos de links, consulte [Enriquecimento e modificação de dados](targeting-workflows.md#enrich-and-modify-data).

Na janela a seguir, é preciso criar uma condição de associação selecionando o campo de origem (no conjunto principal) e o campo do alvo (pertencente ao esquema &quot;Lojas&quot;) para configurar a reconciliação de dados.

![Condições de associação de definição de link que correspondem ao campo de origem storeName com o campo de destino refStoreName.](assets/uc2_enrich_enrich4.png)

Agora que o link foi criado, vamos adicionar uma coluna à tabela de trabalho do fluxo de trabalho a partir do esquema &quot;Lojas&quot;: o campo &quot;ZipCode Reference&quot;.

1. Abra a atividade de enriquecimento.
1. Clique em **[!UICONTROL Edit additional data]**.
1. Adicione o campo &quot;ZipCode Reference&quot; ao **[!UICONTROL Output columns]**.

![Campo de Referência de CEP do link Lojas adicionado às colunas de Saída do enriquecimento.](assets/uc2_enrich_enrich5.png)

Os dados na tabela de trabalho do fluxo de trabalho após esse enriquecimento serão os seguintes:

![Dados da tabela de trabalho após o enriquecimento, com a coluna de Referência de CEP ao lado de productName, productPrice e storeName.](assets/uc2_enrich_population1.png)

## Etapa 2: gravar dados enriquecidos na tabela “Compras” {#step-2--writing-enriched-data-to-the--purchases--table}

Esta etapa detalha como gravar dados importados e enriquecidos na tabela &quot;Compras&quot;. Para fazer isso, precisamos usar uma atividade **Update data** .

Uma reconciliação entre os dados na tabela de trabalho do fluxo de trabalho e a dimensão de segmentação **Compras** deve ser realizada antes da atualização dos dados na tabela **Compras**.

1. Clique na guia **[!UICONTROL Reconciliation]** da atividade de enriquecimento.
1. Selecione a dimensão de direcionamento, o esquema “Compras” neste caso.
1. Selecione uma &quot;Source expression&quot; para os dados na tabela do fluxo de trabalho (o campo &quot;storeName&quot; neste caso).
1. Selecione um &quot;Destination expression&quot; para os dados na tabela “Compras” (o campo &quot;storename&quot; neste caso).
1. Marque a opção **[!UICONTROL Keep unreconciled data coming from the work table]**.

![Guia de reconciliação com a targeting dimension e storeName de Compras correspondentes a @storeName.](assets/uc2_enrich_reconciliation.png)

Na atividade **Update data**, a seguinte configuração é necessária:

1. No campo **[!UICONTROL Insert or update]**, selecione a opção **[!UICONTROL Operation type]** para evitar a criação de novos registros toda vez que o arquivo for coletado.
1. Selecione o valor **[!UICONTROL By directly using the targeting dimension]** da opção **[!UICONTROL Record identification]**.
1. Selecione o esquema “Compras” como **[!UICONTROL Document type]**.
1. Especifique a lista dos campos a serem atualizados. A coluna **[!UICONTROL Destination]** permite definir os campos do esquema “Compras”. A coluna **[!UICONTROL Expression]** permite selecionar os campos na tabela de trabalho para serem mapeados.
1. Clique na opção **[!UICONTROL Generate an outbound transition]**.


## Etapa 3: enriquecer dados de &#39;Contact&#39; {#step-3--enriching--contact--data-}

O schema &quot;Contatos&quot; está vinculado fisicamente ao esquema “Compras”. Isso significa que é possível usar outra opção da opção &quot;Enrichment&quot;: adição de dados vinculados à dimensão do filtro.

O objetivo deste segundo enriquecimento é criar um agregado no esquema de compra para calcular a quantidade total de compras de cada contato identificado.

1. Adicione uma atividade do tipo **query** que permite recuperar todos os **contatos** armazenados.
1. Adicione uma atividade **Enrichment**, então selecione o conjunto principal resultante da query anterior.
1. Clique em adicionar **[!UICONTROL Data]**.
1. Clique na opção **[!UICONTROL Data linked to the targeting dimension]**.
1. Clique na opção **[!UICONTROL Data linked to the filtering dimension]** na janela **[!UICONTROL Select fields to add]**.
1. Selecione o nó **[!UICONTROL Purchases]** e clique em **[!UICONTROL Next]**.

   ![Selecione campos para adicionar a janela com dados vinculados à dimensão do filtro selecionada e o nó Compras realçado.](assets/uc2_enrich_enrich9.png)

1. Altere o campo **[!UICONTROL Collected data]** selecionando a opção **[!UICONTROL Aggregates]**.

   ![Parâmetros gerais da coleção Purchases com o campo Data collected definido como Aggregates.](assets/uc2_enrich_enrich10.png)

1. Clique em **[!UICONTROL Next]**.
1. Adicione a seguinte expressão para calcular o total de compras para cada contato: &quot;Sum(@prodprice)&quot;.

   ![Dados para adicionar a janela com a expressão Sum(product Price) definida como uma coluna de saída para o total de compras.](assets/uc2_enrich_enrich6.png)

Para preparar a lista de resumo, é necessário adicionar campos do campo “Compras” e do primeiro enriquecimento: o campo &quot;ZipCode Reference&quot;.

1. Clique no link **[!UICONTROL Edit additional data...]** na atividade de enriquecimento.
1. Adicione os campos &quot;Store Name&quot; e &quot;Purchases / Zip Code Reference&quot;.

   ![Colunas de saída do Enriquecimento 2: link de compras, Sum(productPrice), storeName e o campo de Referência de CEP.](assets/uc2_enrich_enrich7.png)

1. Clique na guia **[!UICONTROL Properties]**.
1. Altere o segundo link para criar apenas uma linha.

## Etapa 4: criar e adicionar a uma lista de resumo {#step-4--creating-and-adding-to-a-summary-list}

A última etapa envolve gravar todos os dados enriquecidos em uma lista.

1. Adicione uma atividade de **List update** ao fluxo de trabalho. Esta atividade deve ser vinculada à transição de saída da segunda atividade de enriquecimento.
1. Selecione a opção **[!UICONTROL Create the list if necessary (Calculated name)]**.
1. Selecione um valor para o nome calculado. O rótulo escolhido para a lista é a data atual: &lt;%= formatDate(new Date(), &quot;%2D/%2M/%2Y&quot;) %>

Após executar o fluxo de trabalho, a lista incluirá:

* uma lista de contatos,
* uma coluna &quot;Total purchases&quot;,
* uma coluna &quot;Store name&quot;,
* a coluna &quot;Zip Code Reference&quot; inserida para todas as lojas contidas no esquema de referência de lojas.

![Conteúdo da lista final com colunas de contatos, Sum(productPrice), nome da loja e CEP.](assets/uc2_enrich_listfinal.png)
