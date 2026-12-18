---
product: campaign
title: Executar cálculo de agregação
description: Saiba como executar a computação agregada em consultas
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '317'
ht-degree: 70%
---
# Executar cálculo de agregação {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como definir uma contagem e um agrupamento nos dados a serem extraídos, filtrar os dados em uma condição e visualizar os resultados para poder contar os destinatários de acordo com um campo, como gênero.

>[!ENDSHADEBOX]

Neste exemplo, devemos contar o número de destinatários que vivem em Londres, de acordo com o gênero.

* Qual tabela precisa ser selecionada?

  A tabela de destinatários (**nms:recipient**)

* Quais campos devem ser selecionados na coluna de saída?

  Primary key (with count) e Gender

* Quais condições são usadas para filtrar as informações?

  Com base nos destinatários que vivem em Londres.

Para criar este exemplo, aplique as seguintes etapas:

1. Em **[!UICONTROL Data to extract]**, defina uma contagem para a chave primária (como mostrado no exemplo anterior). Adicione o campo **[!UICONTROL Gender]** na coluna de saída. Marque a opção **[!UICONTROL Group]** na coluna **[!UICONTROL Gender]**. Dessa forma, os destinatários serão agrupados por gênero.

   ![Dados a serem extraídos com as colunas count(primary key) e Gender e Group definidas como Yes para Gender.](assets/query_editor_nveau_27.png)

1. Na janela **[!UICONTROL Sorting]**, clique em **[!UICONTROL Next]**: nenhuma classificação é necessária aqui.
1. Configure o filtro de dados. Aqui, é possível restringir a seleção aos contatos que vivem em Londres.

   ![Filtro do elemento de destino: Cidade (location/@city) igual a Londres, com o resumo da consulta realçado.](assets/query_editor_22.png)

   >[!NOTE]
   >
   >Os valores diferenciam maiúsculas de minúsculas. Se o valor &quot;Londres&quot; é inserido na condição sem uma letra maiúscula e a lista de destinatários contiver a palavra &quot;Londres&quot; com uma letra maiúscula, então a consulta falha.

1. Na janela **[!UICONTROL Data formatting]**, clique em **[!UICONTROL Next]**: nenhuma formatação é necessária para este exemplo.
1. Na janela de pré-visualização, clique em **[!UICONTROL Launch data preview]**.

   Há três valores separados para cada tipo por gênero: **2** para feminino, **1** para masculino e **0** quando o sexo é desconhecido. Neste exemplo, a lista contém 10 mulheres, 16 homens e 2 pessoas cujo gênero não é conhecido.

   ![Visualização de dados mostrando as contagens 10, 16 e 2 para os valores de gênero 2, 1 e 0.](assets/query_editor_agregat_04.png)
