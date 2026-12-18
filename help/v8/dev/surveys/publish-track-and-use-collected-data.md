---
product: campaign
title: Publicar, rastrear e usar dados coletados
description: Saiba como publicar, rastrear e usar dados coletados em uma pesquisa
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 3cf3c486-6640-4d67-95cf-50d5767deb60
TQID: 'https://experienceleague.adobe.com/5faTMQayKA-bxeGrKlNlk7fxZUV2-TO-eVCSe3iRrgA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1172'
ht-degree: 65%
---
# Publicar, rastrear e usar dados coletados{#publish-track-and-use-collected-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar o painel de pesquisa, acompanhar respostas em logs e relatórios e exportar respostas para poder processá-las posteriormente e recuperar os dados coletados em um fluxo de trabalho de direcionamento.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>As pesquisas não estão disponíveis para [implantações do FFDA do Campaign](../../architecture/enterprise-deployment.md).



Depois que o formulário tiver sido criado, configurado e publicado, você poderá compartilhar o link com o público-alvo e acompanhar as respostas.

>[!NOTE]
>
>O ciclo de vida de uma pesquisa no Adobe Campaign, bem como seus modos de publicação e entrega são semelhantes aos dos formulários Web: eles são detalhados em [Introdução aos formulários Web](../web/about-web-forms.md).

## Painel de pesquisa {#survey-dashboard}

Cada pesquisa tem seu próprio painel de controle que permite visualizar seu status, descrição, URL pública e cronograma de disponibilidade. Também permite exibir os relatórios disponíveis. [Saiba mais](#reports-on-surveys).

O URL público da pesquisa é mostrado no painel:

![Painel de pesquisa mostrando o status Online e uma seta apontando para a URL pública usada para acessar a pesquisa](assets/survey_public_url.png)

## Rastreamento de resposta {#response-tracking}

Você pode rastrear as respostas da pesquisa em logs e relatórios.

### Logs de pesquisa {#survey-logs}

Para cada pesquisa entregue, você pode acompanhar as respostas na guia **[!UICONTROL Logs]**. Essa guia exibe a lista de usuários que concluíram a pesquisa e sua origem:

![Guia Respostas da pesquisa listando a data, o destinatário e a origem de cada resposta](assets/s_ncs_admin_survey_logs.png)

Clique duas vezes em uma linha para exibir o formulário de pesquisa como preenchido pelo entrevistado. Você pode navegar pela pesquisa e acessar as respostas integralmente. Elas podem ser exportadas em um arquivo externo. Para obter mais informações, consulte [Exportação de respostas](#exporting-answers).

A origem é indicada na URL da pesquisa adicionando os seguintes caracteres:

```text
?origin=xxx
```

enquanto a pesquisa está sendo editada, o URL contém o parâmetro **[!UICONTROL __uuid]**, indicando que está em uma fase de teste e ainda não online. Ao acessar a pesquisa por meio dessa URL, os registros criados não são considerados no acompanhamento (relatórios). A origem é forçada ao valor **[!UICONTROL Adobe Campaign]**.

Para obter mais informações sobre parâmetros de URL, consulte [Parâmetros de URL do formulário](../web/defining-web-forms-properties.md#form-url-parameters).

### Relatórios sobre pesquisas {#reports-on-surveys}

A guia do painel permite acessar relatórios de pesquisa. Clique em um nome de relatório para visualizá-lo.

![Exibição de relatórios do painel de pesquisa com Detalhamento de respostas, Geral, Documentação e relatórios de análise de microsites](assets/s_ncs_admin_survey_report_doc.png)

A estrutura da pesquisa é visível no relatório **[!UICONTROL Documentation]**.

Dois outros relatórios sobre pesquisas na web estão disponíveis na guia **[!UICONTROL Reports]** das pesquisas: **[!UICONTROL General]** e **[!UICONTROL Breakdown of responses]**.

* Geral

  Este relatório contém informações gerais sobre a pesquisa: como o número de respostas é alterado com o tempo e a distribuição por origem e idioma.

  Exemplo de um relatório geral:

  ![Relatório geral com data de início, número de respostas e um gráfico de respostas ao longo do tempo](assets/s_ncs_admin_survey_report_0.png)

* Detalhamento das respostas

  Este relatório mostra o detalhamento das respostas para cada pergunta. Esse detalhamento só está disponível para respostas dos campos armazenados em containers do tipo **[!UICONTROL Question]**. É válido apenas para controles de seleção (sem detalhamento em campos de texto, por exemplo).

  ![Detalhamento do relatório de respostas com a contagem e a porcentagem de cada resposta a uma pergunta](assets/s_ncs_admin_survey_report_2.png)

## Exportação de respostas {#exporting-answers}

As respostas de uma pesquisa podem ser exportadas em um arquivo externo para serem processadas posteriormente. Há duas maneiras de fazer isso:

1. Exportação de dados de relatórios

   Para exportar dados do relatório, clique no botão **[!UICONTROL Export]** e escolha o formato de exportação.

   Para obter mais informações sobre como exportar dados de relatório, consulte [Exportar um relatório](../../reporting/actions-on-reports.md#exporting-a-report).

1. Exportação de respostas

   Para exportar respostas, clique na guia **[!UICONTROL Responses]** da pesquisa e clique com o botão direito do mouse. Selecione **[!UICONTROL Export...]**.

   ![Guia Respostas com todas as respostas selecionadas e o menu do botão direito mostra a opção Exportar](assets/s_ncs_admin_survey_logs_export_menu.png)

   Em seguida, insira as informações que deseja exportar e o arquivo de armazenamento.

   Você pode configurar o conteúdo e o formato do arquivo de saída no assistente de exportação.

   Isso permite:

   * adicionar colunas ao arquivo de saída e recuperar as informações do destinatário (que é armazenado no banco de dados),
   * formatar os dados exportados,
   * selecionar o formato de codificação para as informações no arquivo.

   Se a pesquisa que você deseja exportar contiver vários campos **[!UICONTROL Multi-line text]** ou **[!UICONTROL HTML text]**, ela deve ser exportada no formato **[!UICONTROL XML]**. Para fazer isso, selecione este formato na lista suspensa do campo **[!UICONTROL Output format]**, conforme mostrado abaixo:

   ![Assistente de lista de exportação com o menu suspenso Formato de saída aberto e XML selecionado](assets/s_ncs_admin_survey_logs_export_xml.png)

   Clique em **[!UICONTROL Start]** para executar a exportação.

   >[!NOTE]
   >
   >As exportações de dados e as etapas de sua configuração são detalhadas nesta [seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentação do Campaign v8).

## Utilização de dados coletados {#using-the-collected-data}

As informações coletadas por pesquisas online podem ser recuperadas na estrutura de um fluxo de trabalho de direcionamento. Para fazer isso, use a caixa **[!UICONTROL Survey responses]**.

No exemplo a seguir, queremos fazer uma oferta da Web especialmente para os cinco destinatários com pelo menos duas crianças e com as pontuações mais altas em uma pesquisa online. As respostas para essa pesquisa são:

![Guia Respostas de uma pesquisa listando cada entrevistado com pontuação, número de filhos e tipo de contato](assets/s_ncs_admin_survey_responses_wf_box_4.png)

No fluxo de trabalho de segmentação, as **[!UICONTROL Survey responses]** serão configuradas da seguinte maneira:

![Caixa de respostas de pesquisa em um fluxo de trabalho de direcionamento, com a pesquisa selecionada e o link para selecionar as colunas a serem extraídas](assets/s_ncs_admin_survey_responses_wf_box_1.png)

Comece selecionando a pesquisa relacionada e os dados a serem extraídos na seção central da janela. Nesse caso, precisamos extrair pelo menos a coluna de pontuação, pois ela será usada na caixa de divisão para recuperar as cinco pontuações mais altas.

Indique as condições de filtragem para respostas clicando no link **[!UICONTROL Edit query...]**.

![Caixa de respostas de pesquisa com uma filtragem de consulta respostas em número de filhos e pontuação maior que 50](assets/s_ncs_admin_survey_responses_wf_box_2.png)

Inicie o fluxo de trabalho de segmentação. A consulta recupera 8 destinatários.

![Menu de atalho de transição de resultados do fluxo de trabalho com a opção Exibir o destino realçada](assets/s_ncs_admin_survey_responses_wf_box_5.png)

Clique com o botão direito do mouse na transição de saída da caixa de coleção para exibi-los.

![Exibir janela de população listando os 8 destinatários retornados pela consulta de respostas da pesquisa com suas pontuações](assets/s_ncs_admin_survey_responses_wf_box_6.png)

Em seguida, coloque uma caixa de divisão no fluxo de trabalho para recuperar os 5 destinatários com a pontuação mais alta.

Edite a caixa de divisão para configurá-la:

* Comece selecionando o esquema adequado na guia **[!UICONTROL General]** e configure o subconjunto:

  ![Guia Geral da caixa de divisão com a opção Usar somente dados adicionais selecionada, após a caixa Respostas da pesquisa](assets/s_ncs_admin_survey_responses_wf_box_6b.png)

* Acesse a guia **[!UICONTROL Sub-sets]** e selecione a opção **[!UICONTROL Limit the selected records]**; depois, clique no link **[!UICONTROL Edit...]**.

  ![Guia Subconjuntos da caixa dividida com a opção Limitar os registros selecionados e o link Editar](assets/s_ncs_admin_survey_responses_wf_box_7.png)

* Selecione a opção **[!UICONTROL Keep only the first records after sorting]** e selecione a coluna de classificação. Marque a opção **[!UICONTROL Descending sort]**.

  ![Assistente de limitação de contagem de registros com Manter apenas os primeiros registros após a classificação e uma classificação decrescente na Pontuação](assets/s_ncs_admin_survey_responses_wf_box_8.png)

* Clique no botão **[!UICONTROL Next]** e limite o número de registros a 5.

  ![A etapa Limites de contagem de registros com o tamanho Máximo definido como 5 e o botão Concluir](assets/s_ncs_admin_survey_responses_wf_box_9.png)

* Clique em **[!UICONTROL Finish]** e reinicie o fluxo de trabalho para aprovar a segmentação.

## Padronização de dados {#standardizing-data}

É possível configurar processos de padronização no Adobe Campaign para dados coletados usando aliases. Permite padronizar os dados armazenados no banco de dados: para fazer isso, defina aliases nas listas discriminadas que contêm as informações relevantes. Saiba mais sobre como **trabalhar com enumerações** na [documentação do Adobe Campaign v8 (console)](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/config/settings/enumerations){target=_blank}.