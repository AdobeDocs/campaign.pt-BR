---
product: campaign
title: Criar um gráfico
description: Saiba como criar um gráfico
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: d32b614f-82c1-4363-816c-4ebedaa5cfe9
TQID: 'https://experienceleague.adobe.com/-212hQNHR-f8ktM3kNKiHgYw4C8Ql71dbZtOX7zoKqc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '592'
ht-degree: 93%
---
# Criar um gráfico{#creating-a-chart}

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a criar um gráfico, escolher entre gráficos de pizza, curvas e áreas, histogramas e tipos de funnel e calcular estatísticas para poder coletar e exibir os dados no banco de dados em um gráfico.

>[!ENDSHADEBOX]

Os dados no banco de dados também podem ser coletados e exibidos em um gráfico. O Adobe Campaign fornece um conjunto de representações gráficas. Sua configuração é detalhada abaixo.

Os gráficos são inseridos diretamente em uma página de relatório por meio do menu do botão direito do mouse ou da barra de ferramentas.

## Etapas de criação {#creation-steps}

Para criar um gráfico em um relatório, siga as etapas abaixo:

1. Edite a página onde deseja exibir o gráfico e selecione o tipo de gráfico na barra de ferramentas.

   ![](assets/s_advuser_report_page_activity_04.png)

1. Insira um nome e legenda. Se necessário, é possível alterar a posição da legenda usando a lista suspensa.

   ![](assets/s_ncs_advuser_report_wizard_018.png)

1. Clique na guia **[!UICONTROL Data]** para definir a fonte de dados e a série a ser calculada.

   A estatística a ser exibida no gráfico pode ser calculada com base em uma consulta ou nos dados de contexto, ou seja, os dados fornecidos pela transição de entrada da página atual (para obter mais informações, consulte [Usar dados de contexto](using-the-context.md#using-context-data)).

   * Clique no link **[!UICONTROL Filter data...]** para definir os critérios de filtragem para os dados no banco de dados.

     ![](assets/reporting_graph_add_filter.png)

   * Para usar dados contextuais, selecione **[!UICONTROL Context data]** no menu suspenso **[!UICONTROL Source]** e clique no link **[!UICONTROL Advanced settings...]**. Selecione os dados que a estatística abordará.

     ![](assets/reporting_graph_from_context.png)

     É possível acessar os dados contextuais para definir os valores a serem exibidos no gráfico:

     ![](assets/reporting_graph_select-from_context.png)

## Tipos e variantes de gráfico {#chart-types-and-variants}

O Adobe Campaign oferece vários tipos de representações gráficas. Elas estão detalhadas abaixo.

O tipo de gráfico é selecionado quando inserido na página.

![](assets/s_advuser_report_page_activity_04.png)

Ele também pode ser alterado por meio da seção **[!UICONTROL Chart type]** da guia no gráfico **[!UICONTROL General]**.

![](assets/reporting_change_graph_type.png)

As variantes dependem do tipo de gráfico selecionado. Elas são selecionadas por meio do link **[!UICONTROL Variants...]**.

### Detalhamento: gráficos de pizza {#breakdown--pie-charts}

Esse tipo de representação gráfica permite exibir uma visão geral dos elementos medidos.

Os gráficos de pizza permitem analisar uma variável somente.

![](assets/reporting_graph_type_sector_1.png)

O link **[!UICONTROL Variants]** permite personalizar a renderização geral do gráfico.

![](assets/reporting_graph_type_sector_2.png)

Os gráficos de pizza permitem inserir o valor do raio interno no campo apropriado.

Por exemplo:

0,00 traça um círculo completo.

![](assets/s_ncs_advuser_report_sector_exple1.png)

0.40 traça um círculo com um raio de 40%.

![](assets/s_ncs_advuser_report_sector_exple2.png)

1,00 traça somente o exterior do círculo.

![](assets/s_ncs_advuser_report_sector_exple3.png)

### Evolução: curvas e áreas {#evolution--curves-and-areas}

Esse tipo de representação gráfica permite entender a evolução de uma ou mais medidas no tempo.

![](assets/reporting_graph_type_curve.png)

### Comparação: histogramas {#comparison--histograms}

Os histogramas permitem comparar os valores de uma ou mais variáveis.

Para esses tipos de gráficos, as seguintes opções são oferecidas na janela **[!UICONTROL Variants]**:

![](assets/reporting_select_graph_var.png)

Marque a opção **[!UICONTROL Display caption]** para exibir a legenda com o gráfico e escolha sua posição:

![](assets/reporting_select_graph_legend.png)

Quando apropriado, é possível empilhar valores juntos.

![](assets/reporting_graph_type_histo.png)

Se necessário, é possível inverter a sequência de exibição do valor. Para fazer isso, selecione a opção **[!UICONTROL Reverse stacking]**.

### Conversão: funil {#conversion--funnel}

Esse tipo de gráfico permite rastrear a taxa de conversa de elementos medidos.

## Interação com o gráfico {#interaction-with-the-chart}

É possível definir uma ação quando o usuário clica no gráfico. Abra a janela **[!UICONTROL Interaction events]** e selecione a ação que deseja realizar.

Possíveis tipos de interação e suas configurações estão detalhados [nesta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/web-forms/static-elements-in-a-web-form#inserting-html-content){target="_blank"} (documentação do Campaign v8).

![](assets/s_ncs_advuser_report_wizard_017.png)

## Calcular estatísticas {#calculating-statistics}

Os gráficos permitem exibir estatísticas dos dados coletados.

Essas estatísticas são definidas na seção **[!UICONTROL Series parameters]** da guia **[!UICONTROL Data]**.

Para criar uma nova estatística, clique no ícone **[!UICONTROL Add]** e configure a janela apropriada. Os tipos de cálculo disponíveis são detalhados abaixo.

![](assets/reporting_add_statistics.png)

Para obter mais informações, consulte [esta seção](using-the-descriptive-analysis-wizard.md#statistics-calculation).
