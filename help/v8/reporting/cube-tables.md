---
product: campaign
title: Usar cubos para criar relatórios sobre dados
description: Saiba como usar cubos para criar relatórios
feature: Reporting
role: User, Developer
level: Beginner
exl-id: 7dbc66ab-a468-40ff-9db2-b33e4fd27754
TQID: 'https://experienceleague.adobe.com/fVo8tGw-kPgGgB7djOQr8tv5MoRvrPr-MF2bzYYKDgI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1314'
ht-degree: 47%
---
# Usar cubos para explorar dados{#use-cubes-to-create-reports}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar relatórios com base em um cubo, criar uma população de destino a partir de células de relatório e inserir uma tabela dinâmica para poder identificar e selecionar dados do banco de dados.

>[!ENDSHADEBOX]

Use cubos para criar relatórios e identificar e selecionar dados do banco de dados. Você pode:

* Criar relatórios com base em cubos. [Saiba mais](#explore-the-data-in-a-report).
* Coletar os dados no banco de dados e agrupá-los em listas, por exemplo, para identificar e criar targets e entregas. [Saiba mais](#build-a-target-population).
* Insira uma tabela dinâmica em um relatório, faça referência a um cubo existente nele. [Saiba mais](#insert-a-pivot-table-into-a-report).

## Explorar os dados em um relatório {#explore-the-data-in-a-report}

### Etapa 1 - Criar um relatório com base em um cubo {#step-1---create-a-report-based-on-a-cube}

Depois que o [cubo for configurado](cube-indicators.md), ele poderá ser usado como um modelo para criar um novo relatório.

Para criar um relatório com base em um cubo existente, siga as etapas abaixo:

1. Clique no botão **[!UICONTROL Create]** da guia **[!UICONTROL Reports]** e selecione o cubo que acabou de criar.

   ![Criando uma nova página de relatório com o modelo de cubo Novo Perfil de Cliente selecionado e o botão Criar](assets/new-report-based-on-cube.png)

1. Clique no botão **[!UICONTROL Create]** para confirmar: isso direcionará a tela para a configuração do relatório e a exibição da página.

   Por padrão, as duas primeiras dimensões disponíveis são oferecidas em linhas e colunas, mas nenhum valor é exibido na tabela. Clique no ícone principal para gerar a tabela:

   ![Novo relatório de Perfil de Cliente com eixos de Idade e Data de criação e o ícone para exibir a tabela dinâmica](assets/cube-report-config.png)

1. É possível alternar os eixos da dimensão, excluí-los, adicionar novas medidas etc. Para fazer isso, use os ícones apropriados.

   ![Dimensão de data de criação arrastada do eixo esquerdo para o eixo superior ao lado de Idade no relatório Novo Perfil de Cliente](assets/cube-switch-axis.png)

   Essas operações são detalhadas abaixo.

### Etapa 2 - Selecionar linhas e colunas {#step-2---select-lines-and-columns}

A exibição padrão mostra as duas primeiras dimensões do cubo (idade e cidade, neste caso).

Os botões **[!UICONTROL Add]** em cada eixo permitem adicionar dimensões.

![Botão Adicionar no eixo das linhas do relatório Novo Perfil de Cliente para adicionar uma dimensão](assets/cube-switch.png)

1. Select as dimensões a serem exibidas nas linhas e colunas da tabela. Para fazer isso, arraste e solte as dimensões disponíveis.
1. Selecione as dimensões que deseja adicionar à tabela na lista:
   ![Adicione uma dimensão à caixa de diálogo da coluna listando Cidade, País, Data da Última Compra e Valor de Compras](assets/cube-select-dimension.png)

1. Em seguida, selecione os parâmetros dessa dimensão.

   ![Configurações do Dimension para a Cidade: Rotular, Expandir durante o carregamento, Classificar dados, ordenar e Número de linhas mostradas](assets/cube-dimension-param.png)

   Esses parâmetros dependem do tipo de dados da dimensão selecionada.

   Por exemplo, para datas, vários níveis podem estar disponíveis. Para obter mais informações, consulte [Exibir medidas](customize-cubes.md#display-measures).

   Nesse caso, as seguintes opções estão disponíveis:

   ![Configurações de dimensão de data por nível, Ano e Mês, incluindo Formato Longo ou Curto](assets/cube-config.png)

   É possível:

   * Expandir dados durante o carregamento: os valores serão exibidos por padrão sempre que o relatório for atualizado (valor padrão: não).
   * Exibir o total no final da linha: quando os dados são exibidos em colunas, uma opção adicional permite exibir o total no final da linha: uma coluna é adicionada à tabela (valor padrão: sim).
   * Aplicar uma classificação: os valores da coluna podem ser classificados de acordo com o valor, rótulo ou com base em uma medida (valor padrão: por valor).
   * Exibir os valores em ordem crescente (a-z, 0-9) ou decrescente (z-a, 9-0).
   * Alterar o número de colunas a serem exibidas ao carregar (padrão: 200).

1. Clique em **[!UICONTROL Ok]** para confirmar: a dimensão é adicionada às dimensões existentes.

   O banner amarelo acima da tabela mostra que você fez alterações: clique no botão **[!UICONTROL Save]** para salvá-las.

   ![Cidade adicionada ao eixo das linhas, com o banner amarelo solicitando que você Salve as alterações do relatório](assets/cube-in-report.png)

### Etapa 3 - Configurar as medidas para exibir {#step-3---configure-the-measures-to-display}

Depois que as linhas e colunas forem definidas, selecione quais medidas deseja exibir. Por padrão, apenas uma medida é exibida.

Para adicionar e configurar medidas, siga as etapas abaixo:

1. Clique no botão **[!UICONTROL Measures]**.

   ![Botão Medidas abrindo a caixa de diálogo Configurar medidas com as opções Rótulo, Formatação e Unidade](assets/cube-measure-button.png)

1. Com o botão **[!UICONTROL Use a measure]**, selecione uma das medidas existentes.

   ![Adicionar uma medida existente à caixa de diálogo da tabela dinâmica listando francês, alemão, homens e mulheres](assets/cube-add-measure.png)

   Escolha as informações a serem exibidas e as opções de formatação. A lista de opções depende do tipo de medida.

   ![Caixa de diálogo Configurar medidas com opções de Formatação Número e Porcentagem e botão Editar medida dinâmica](assets/cube-measure-options.png)

   A configuração de medida geral também está disponível por meio do ícone **[!UICONTROL Edit the configuration of the pivot table]** no cabeçalho.

   ![Editar o ícone de configuração da tabela dinâmica na barra de ferramentas do relatório](assets/cube-pivot-table-config.png)

   Você pode então escolher se exibe ou não os rótulos de medida. [Saiba mais](customize-cubes.md#configuring-the-display).

1. Você pode criar novas medidas com base nas existentes. Para fazer isso, clique **[!UICONTROL Create a measure]** e configure-a.

   ![Criando uma caixa de diálogo de medida dinâmica com a Combinação de tipo de medidas, operador e duas medidas](assets/cube-create-new-measure.png)

   Os seguintes tipos de medidas estão disponíveis:

   * Combinação de medidas: esse tipo de medida permite construir a nova medida utilizando as existentes:

     Os operadores disponíveis são: soma, diferença, multiplicação e taxa.

   * Proporção: esse tipo de medida permite calcular o número de registros medidos para determinada dimensão. Você pode calcular a proporcionalidade com base em uma dimensão ou subdimensão.
   * Variação: essa medida permite calcular a variação em valores de um nível.
   * Desvio padrão: esse tipo de medida permite calcular desvios em cada grupo de células em comparação à média dos valores. Por exemplo, você pode comparar o volume de compra para todos os segmentos existentes.

   Depois de criada, a medida é adicionada ao relatório.

   ![Tabela dinâmica mostrando a nova medida em alemão e inglês ao lado de homens e mulheres, por empresa](assets/cube-display-new-measure.png)

   Depois de criar uma medida, você pode editá-la e alterar sua configuração. Para fazer isso, clique no botão **[!UICONTROL Measures]** e navegue até a guia da medida a ser editada.

   Em seguida, clique em **[!UICONTROL Edit the dynamic measure]** para acessar o menu de configurações.

## Criar uma população alvo {#build-a-target-population}

Os relatórios criados com cubos permitem coletar dados da tabela e salvá-los em uma lista.

Para agrupar uma população em uma lista, siga as etapas abaixo:

1. Clique nas células que contêm a população a ser coletada para selecioná-las e depois clique no ícone **[!UICONTROL Add to cart]**.

   ![Ícone Adicionar ao carrinho na barra de ferramentas da tabela dinâmica de CLIENTES com células selecionadas](assets/cube-add-to-cart.png)

   Faça isso quantas vezes forem necessárias para coletar vários perfis.

1. Clique no botão **[!UICONTROL Show cart]** para exibir seu conteúdo antes de executar a exportação.

   ![Mostrar botão do carrinho abrindo a caixa de diálogo Detalhes do carrinho com itens do carrinho e o botão Exportar](assets/cube-show-cart.png)

1. Use o botão **[!UICONTROL Export]** para agrupar os itens do carrinho em uma lista.

   Insira o nome da lista e selecione o tipo de exportação a ser executada.

   ![Caixa de diálogo Exportar carrinho 1/2 com exportação para uma nova lista, Etiqueta, Pasta e Tipo de exportação e Botão Iniciar](assets/cube-export-report.png)

   Clique em **[!UICONTROL Start]** para executar a exportação.

1. Uma vez concluída a exportação, uma mensagem confirma sua execução e o número de registros processados.

   ![A caixa de diálogo de confirmação da Exportação do carrinho 2/2 foi concluída com o número de registros e os botões Fechar](assets/cube-export-confirm.png)

   Você pode salvar o conteúdo do carrinho ou esvaziá-lo.

   A nova lista está disponível por meio da guia **[!UICONTROL Profiles and targets]**.

   ![Lista a página em Perfis e destinos mostrando a nova lista de destinatários GOLD](assets/cube-list-available.png)

## Inserir uma tabela dinâmica em um relatório {#insert-a-pivot-table-into-a-report}

Para criar uma tabela e explorar os dados em um cubo, siga as etapas abaixo:

1. Crie um novo relatório com uma única página e insira uma tabela dinâmica.

   ![Editor de relatórios com uma atividade Page e a opção de tabela dinâmica no menu da barra de ferramentas](assets/cube-insert-in-report.png)

1. Na guia **[!UICONTROL Data]** da página, selecione um cubo para processar as dimensões que ele contém e exibir medidas calculadas.

   ![Guia Dados da tabela dinâmica com o cubo Novo Perfil de Cliente selecionado no campo Cubo](assets/cube-selected-in-report.png)

   Isso permite criar o relatório a ser exibido. Para obter mais informações, consulte [Etapa 2 - Linhas e colunas do Select](#step-2---select-lines-and-columns).
