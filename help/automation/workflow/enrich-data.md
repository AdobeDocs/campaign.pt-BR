---
product: campaign
title: Enriquecer dados
description: Saiba mais sobre a atividade do fluxo de trabalho de enriquecimento
feature: Workflows, Enrichment Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 3b3fa15f-b16e-42c8-a2e6-03350aee1903
TQID: 'https://experienceleague.adobe.com/QsJGsTwSeUjWCeXl8rWzlxFHdVl2HN29HA28matqZbs'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1101'
ht-degree: 55%
---
# Enriquecer dados{#enriching-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como direcionar destinatários, adicionar sua pontuação mais alta na competição com a atividade de Enriquecimento e dividi-los por pontuação para que você possa enviar entregas personalizadas dependendo de suas pontuações mais altas.

>[!ENDSHADEBOX]

## Sobre o enriquecimento de dados {#about-enriching-data}

Este caso de uso detalha possíveis usos da atividade **[!UICONTROL Enrichment]** em um fluxo de trabalho de direcionamento. Para obter mais informações sobre como usar a atividade **[!UICONTROL Enrichment]**, consulte [Enriquecimento](enrichment.md).

Um caso de uso sobre como enriquecer uma entrega de email com datas personalizadas também está disponível em [Enriquecimento de email com campos de data personalizados](email-enrichment-with-custom-date-fields.md).

Os contatos do banco de dados de marketing recebem um convite para participar de uma competição por meio de um aplicativo Web. Os resultados da competição são recuperados na tabela **[!UICONTROL Competition results]**. Esta tabela está vinculada à tabela de contatos (**[!UICONTROL Recipients]**). A tabela **[!UICONTROL Competition results]** contém os seguintes campos:

* Competition name (@game)
* Trial number (@trial)
* Score (@pontuação)

![Tabela de destinatários vinculada 1-n à tabela de resultados da concorrência com os campos Nome da concorrência, Número da avaliação e Pontuação.](assets/uc1_enrich_1.png)

Um contato encontrado na tabela **[!UICONTROL Recipients]** pode ser vinculado a várias linhas na tabela **[!UICONTROL Competition results]**. A relação entre essas duas tabelas é do tipo 1-n. Aqui está um exemplo dos logs de resultados de um destinatário:

![Guia Competições de um destinatário listando três linhas de resultados da Competição com nome da Competição, número de Avaliação e Pontuação.](assets/uc1_enrich_2.png)

O objetivo desse caso de uso é enviar entregas personalizadas às pessoas que faziam parte da competição mais recente, dependendo de suas pontuações mais altas. O destinatário com a pontuação mais alta obtém o primeiro prêmio, o destinatário com a segunda pontuação mais alta recebe um prêmio de consolação e todos os outros obtêm uma mensagem desejando uma sorte melhor da próxima vez.

Para configurar esse caso de uso, criamos o seguinte fluxo de trabalho de segmentação:

![Fluxo de trabalho de direcionamento: duas consultas alimentam uma Interseção e, em seguida, Enriquecimento e Divisão, resultando em três atividades de entrega.](assets/uc1_enrich_3.png)

Para criar o fluxo de trabalho, aplique as seguintes etapas:

1. Duas atividades **[!UICONTROL Query]** e uma atividade **[!UICONTROL Intersection]** são adicionadas para direcionar novos assinantes que entraram por último na competição.
1. A atividade **[!UICONTROL Enrichment]** é usada para adicionar dados armazenados na tabela **[!UICONTROL Competition results]**. O campo **[!UICONTROL Score]**, onde ocorrerá a personalização de entrega, é adicionado à tabela de trabalho do fluxo de trabalho.
1. A atividade do tipo **[!UICONTROL Split]** é usada para criar subconjuntos de destinatários com base em pontuações.
1. Para cada subconjunto, uma atividade **[!UICONTROL Delivery]** é adicionada.

## Etapa 1: Direcionamento {#step-1--targeting}

O primeiro query é usado para direcionar recipients que foram adicionados ao banco de dados nos últimos seis meses.

![Atividade Query Assinantes recentes com o filtro Data de criação (@created) em ou após MonthsAgo(-6).](assets/uc1_enrich_4.png)

O segundo query é usado para direcionar os recipients que faziam parte da última competição.

![A filtragem da atividade de consulta nos resultados da Concorrência existe, como Nome da Concorrência igual ao Link mais fraco.](assets/uc1_enrich_5.png)

Em seguida, uma atividade tipo **[!UICONTROL Intersection]** é adicionada para direcionar os destinatários incluídos no banco de dados nos últimos seis meses e que entraram na última competição.

## Etapa 2: Enriquecimento {#step-2--enrichment}

Neste exemplo, saiba como personalizar entregas de acordo com o campo **[!UICONTROL Score]** armazenado na tabela **[!UICONTROL Competition results]**. Esta tabela tem um relacionamento de tipo 1-n com a tabela de destinatários. A atividade **[!UICONTROL Enrichment]** é usada para adicionar dados de uma tabela vinculada à dimensão do filtro à tabela de trabalho do fluxo de trabalho.

1. Na tela de edição da atividade de enriquecimento, selecione **[!UICONTROL Add data]**, então **[!UICONTROL Data linked to the filtering dimension]** e clique em **[!UICONTROL Next]**.

   ![Caixa de diálogo Dados adicionais com a opção Dados vinculados à dimensão do filtro selecionada e Próximo realçado.](assets/uc1_enrich_6.png)

1. Em seguida, selecione a opção **[!UICONTROL Data linked to the filtering dimension]**, selecione a tabela **[!UICONTROL Competition results]** e clique em **[!UICONTROL Next]**.

   ![Selecione campos para adicionar a tela com o link Competition results selecionado em Data linked to the filtering dimension.](assets/uc1_enrich_7.png)

1. Digite um ID e um rótulo e selecione a opção **[!UICONTROL Limit the line count]** no campo **[!UICONTROL Data collected]**. No campo **[!UICONTROL Lines to retrieve]**, selecione &#39;1&#39; como um valor. A atividade de enriquecimento adicionará uma única linha da tabela **[!UICONTROL Competition results]** à tabela de trabalho do fluxo de trabalho para cada destinatário. Clique em **[!UICONTROL Next]**.

   ![Tela de parâmetros gerais com Dados coletados definidos como Limitar a contagem de linhas e Linhas a serem recuperadas definidas como 1.](assets/uc1_enrich_8.png)

1. Neste exemplo, devemos recuperar a pontuação mais alta do destinatário, mas apenas da última competição. Para fazer isso, adicione um filtro ao campo **[!UICONTROL Competition name]** para excluir todas as linhas relacionadas às competições anteriores. Clique em **[!UICONTROL Next]**.

   ![Filtrar tela com a condição Nome da concorrência (@game) igual ao Link mais fraco.](assets/uc1_enrich_9.png)

1. Vá para a tela **[!UICONTROL Sort]** e clique no botão **[!UICONTROL Add]**, selecione o campo **[!UICONTROL Score]** e marque a caixa na coluna **[!UICONTROL descending]** para classificar os itens dos campos **[!UICONTROL Score]** em ordem decrescente. Para cada destinatário, a atividade de enriquecimento adiciona uma linha que corresponde à pontuação mais alta para o último jogo. Clique em **[!UICONTROL Next]**.

   ![Classificar tela onde o campo Pontuação é adicionado com a opção Descendente marcada para manter a pontuação mais alta.](assets/uc1_enrich_10.png)

1. Na janela **[!UICONTROL Data to add]**, clique duas vezes no campo **[!UICONTROL Score]**. Para cada destinatário, a atividade de enriquecimento adicionará somente o campo **[!UICONTROL Score]**. Clique em **[!UICONTROL Finish]**.

   ![Dados para adicionar a tela somente com o campo Pontuação (@score) em Colunas de saída e Término realçado.](assets/uc1_enrich_11.png)

Clique com o botão direito do mouse na transição de entrada da atividade de enriquecimento e selecione **[!UICONTROL Display the target]**. A tabela de trabalho contém os seguintes dados:

![Exibir janela de população aberta com Exibir o destino, listando a chave primária e o targeting dimension, sem pontuação.](assets/uc1_enrich_13.png)

O esquema vinculado é:

![Guia Esquema da população de entrada mostrando apenas a Interseção com chave primária e Targeting dimension.](assets/uc1_enrich_15.png)

Renovar esta operação na transição de saída da atividade de enriquecimento. Podemos ver que os dados vinculados às pontuações do destinatário foram adicionados. A pontuação mais alta de cada destinatário foi recuperada.

![Exibir janela de população após Enriquecimento listando uma coluna de Pontuação com a pontuação mais alta de cada destinatário.](assets/uc1_enrich_12.png)

O esquema correspondente também foi enriquecido.

![Guia Esquema da população enriquecida mostrando os resultados da Concorrência com o campo Pontuação adicionado.](assets/uc1_enrich_14.png)

## Etapa 3: Divisão e entrega {#step-3--split-and-delivery}

Para classificar os destinatários com base em suas pontuações, uma atividade **[!UICONTROL Split]** é adicionada após o enriquecimento.

![Divida a atividade com três transições de saída para as atividades de entrega em primeiro lugar, em segundo lugar e tente novamente.](assets/uc1_enrich_18.png)

1. Um subconjunto do primeiro (**Vencedor**) foi definido para incluir o destinatário com a pontuação mais alta. Para fazer isso, defina uma limitação do número de registros, aplique uma classificação decrescente à pontuação e limite o número de registros a 1.

   ![Vencedor do subconjunto dividido limitado a um registro, ordenado por Pontuação (Dados adicionais/Resultados da competição) decrescente.](assets/uc1_enrich_16.png)

1. O subconjunto do segundo (**Segundo lugar**) inclui o destinatário com a segunda pontuação mais alta. A configuração é igual ao primeiro subconjunto.

   ![Segundo lugar do subconjunto dividido configurado como Vencedor: ordenado por Pontuação decrescente, limitado a 1.](assets/uc1_enrich_17.png)

1. O terceiro subconjunto (**perdedores**) contém todos os outros destinatários. Acesse a guia **[!UICONTROL General]** e marque a caixa **[!UICONTROL Generate complement]** para direcionar todos os destinatários que não atingiram as duas pontuações mais altas.

   ![Guia Dividir Geral com Gerar complemento marcado e o complemento rotulado como Perdedores.](assets/uc1_enrich_19.png)

1. Adicione uma atividade do tipo **[!UICONTROL Delivery]** para cada subconjunto, usando um modelo de entrega diferente para cada um.

   ![Primeiro lugar da atividade de entrega criado a partir da entrega de primeiro lugar do modelo (DM41).](assets/uc1_enrich_20.png)
