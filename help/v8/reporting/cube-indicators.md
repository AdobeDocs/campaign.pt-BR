---
title: Criar um cubo no Adobe Campaign
description: Saiba como criar cubos
feature: Reporting
role: Developer
level: Beginner
exl-id: 03a6816b-e51a-4eaf-ab76-02d24f97ba46
TQID: 'https://experienceleague.adobe.com/XLxFJOA5J9hP-CxI3JmYBHyvCBZyerwJYBrX1IkvrMY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1037'
ht-degree: 23%
---
# Criar um cubo{#create-a-cube}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como selecionar a tabela de trabalho, definir dimensões e criar indicadores para um cubo para poder exportar dados diretamente em um relatório ou inserir uma tabela dinâmica com base em um cubo.

>[!ENDSHADEBOX]

## Espaço de trabalho do cubo {#cube-workspace}

Para acessar cubos, navegue até **[!UICONTROL Administration > Configuration > Cubes]** no explorador do Campaign.

![Nó Cubos em Administração > Configuração no explorador, com a lista de cubos e os detalhes do cubo selecionado](assets/cube-node.png)

Com cubos, você pode:

* Exporte dados diretamente em um relatório, projetado na guia **[!UICONTROL Reports]** da plataforma Adobe Campaign.

  Para fazer isso, crie um novo relatório e selecione o cubo que deseja usar.

  ![Criando um novo relatório a partir dos modelos de cubo disponíveis, com Destinatários selecionados e um rótulo inserido antes de Criar](assets/create-new-cube.png)

  Os cubos aparecem como modelos baseados em quais relatórios são criados. Depois de escolher um modelo, clique em **[!UICONTROL Create]** para configurar e exibir o novo relatório.

  Você pode adaptar medidas, alterar o modo de exibição ou configurar a tabela e exibir o relatório usando o botão principal.

  ![Novo relatório com base em um cubo, com os campos Measures, Age e Country/Region e o botão para exibir a tabela dinâmica](assets/display-cube-table.png)

* Faça referência a um cubo na caixa **[!UICONTROL Query]** de um relatório para usar seus indicadores, conforme mostrado abaixo:

  ![Atividade Query de um relatório com a opção Use a cube selecionada e um cubo escolhido no campo Cubo](assets/cube-report-query.png)

* Insira uma tabela dinâmica com base em um cubo em qualquer página de um relatório. Para fazer isso, faça referência ao cubo a ser usado na guia **[!UICONTROL Data]** da tabela dinâmica na página relacionada.

  ![Guia Dados de uma tabela dinâmica em uma página de relatório, com um cubo selecionado no campo Cubo e dimensões Idade e Cidade](assets/cube-in-a-report.png)

  Para saber mais, consulte [Explorar os dados em um relatório](cube-tables.md#explore-the-data-in-a-report).


>[!CAUTION]
>
>São necessárias permissões de administrador para criar cubos.
>

## Criar um cubo{#cube-create}

Antes de criar um relatório de cubo, identifique as dimensões e medidas relevantes e crie-as no cubo.

Para criar um cubo, siga as etapas abaixo:

1. Selecione a tabela de trabalho. [Saiba mais](#select-the-work-table).
1. Definir dimensões. [Saiba mais](#define-dimensions).
1. Definir medidas. [Saiba mais](#build-indicators).
1. Criar agregados (opcional). [Saiba mais](customize-cubes.md#calculate-and-use-aggregates).

No exemplo abaixo, saiba como criar rapidamente um cubo simples em um relatório para exportar suas medidas.

### Selecionar a tabela de trabalho {#select-the-work-table}

Para criar um cubo, siga as etapas abaixo:

1. Clique no botão **[!UICONTROL New]** acima da lista de cubos.

   ![Caixa de diálogo Novo cubo com as opções de fonte de fatos, o campo Esquema de fatos, um rótulo e o botão Salvar](assets/create-a-cube.png)

1. Select o schema que contém os elementos que você deseja explorar (também conhecido como &quot;schema de fatos&quot;). Neste exemplo, selecione a tabela padrão **Recipient**.
1. Clique em **[!UICONTROL Save]** para criar o cubo: ele é adicionado à lista de cubos. Agora você pode usar as guias para configurá-lo.

1. Clique no link **[!UICONTROL Filter the source data...]** para aplicar os cálculos desse cubo aos dados no banco de dados.

   ![Guia Geral de Cubo com o link Filtrar os dados de origem abrindo a caixa de diálogo Editar filtro com a condição Idade superior a 18](assets/cube-filter-source.png)

### Definir dimensões {#define-dimensions}

Depois que o cubo for criado, defina suas dimensões. Dimensões são os eixos de análise definidos para cada cubo com base em seu schema de fatos relacionado. Essas são as dimensões exploradas na análise, como tempo (ano, mês, data), uma classificação de produtos ou contratos (família, referência, etc.), um segmento de população (por cidade, faixa etária, status, etc.).

Para criar dimensões, siga as etapas abaixo:

1. Navegue até a guia **[!UICONTROL Dimension]** do cubo e clique no botão **[!UICONTROL Add]** para criar uma nova dimensão.
1. No **[!UICONTROL Expression field]**, clique no ícone **[!UICONTROL Edit expression]** para selecionar o campo que contém os dados relacionados.

   Guia ![Dimensões com o botão Adicionar e a caixa de diálogo nova dimensão; o ícone Editar expressão seleciona o campo](assets/cube-add-dimension.png)

1. Neste exemplo, estamos selecionando o recipient **Age**. Para esse campo, você pode definir uma compartimentalização para agrupar idades e facilitar a leitura das informações. Recomendamos o uso de compartimentalização quando houver a probabilidade de vários valores separados.

Para fazer isso, marque a opção **[!UICONTROL Enable binning]**. [Saiba mais](customize-cubes.md#data-binning).

1. Adicione uma dimensão do tipo **Data.** Aqui, queremos exibir as datas de criação do perfil de recipient. Para fazer isso, clique em **[!UICONTROL Add]** e selecione o campo **[!UICONTROL Creation date]** na tabela de destinatários.
Você pode personalizar o modo de exibição de data. Para fazer isso, selecione a hierarquia a ser usada e os níveis para gerar:

![Caixa de diálogo da dimensão de data de criação com os Níveis para criar opções: Anos, Trimestres, Meses, Dias e Horas](assets/cube-date-dimension.png)

No nosso exemplo, queremos exibir apenas anos, meses e dias. Observe que você não pode trabalhar com semanas e semestres/meses ao mesmo tempo: esses níveis não são compatíveis.

1. Crie outra dimensão para analisar dados relativos à cidade do recipient. Para fazer isso, adicione uma nova dimensão e selecione a cidade no nó **[!UICONTROL Location]** do esquema do destinatário.

Você pode habilitar a compartimentalização para facilitar a leitura das informações e vincular os valores a uma [enumeração](../config/enumerations.md).

Select a enumeração na lista suspensa. Observe que essa enumeração deve ser definida como **[!UICONTROL Reserved for binning]**.

![Dimensão da cidade com Habilitar compartimentalização, vincular dinamicamente os valores a uma enumeração e Etiqueta dos outros valores](assets/cube-dimension-with-enum.png)

Somente os valores na enumeração serão exibidos. Os outros serão agrupados pelo rótulo indicado no campo **[!UICONTROL Label of the other values]**.

Para obter mais informações, consulte [Gerenciar compartimentos dinamicamente](customize-cubes.md#dynamically-manage-bins).

### Criar indicadores {#build-indicators}

Depois que as dimensões forem definidas, especifique um modo de cálculo para os valores a serem exibidos nas células.

Para fazer isso, crie os indicadores na guia **[!UICONTROL Measures]**. Crie quantas medidas houver colunas para exibir nos relatórios com base nesse cubo.

Para criar indicadores, siga as etapas abaixo:

1. Navegue até a guia **[!UICONTROL Measures]** e clique no botão **[!UICONTROL Add]**.
1. Selecione o tipo de medida e a fórmula a ser aplicada. Neste exemplo, estamos contando o número de mulheres entre os recipients. Nossa medida é baseada no esquema de fatos e usa o operador **[!UICONTROL Count]**.

   ![Caixa de diálogo de nova medida com a medida definida usando o esquema de fatos, o operador Count e o link Filtrar os dados da medida](assets/cube-new-measure.png)

   Use o link **[!UICONTROL Filter the measure data...]** para selecionar apenas mulheres. [Saiba mais](customize-cubes.md#define-measures).

   ![Editar caixa de diálogo de filtro com a condição Sexo igual a e o valor Feminino selecionado na lista Valor](assets/cube-filter-measure-data.png)

1. Insira o rótulo da medida e o salve.

   ![Medida de mulheres concluídas com o operador Count, o gênero do filtro é igual a Feminino e o campo Rótulo antes de salvar](assets/cube-save-measure.png)

1. Salve o cubo.


Agora você pode criar um relatório com base nesse cubo. [Saiba mais](cube-tables.md).
