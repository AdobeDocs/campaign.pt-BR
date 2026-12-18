---
product: campaign
title: Consultar usando uma relação muitos para muitos
description: Saiba como executar consultas usando uma relação muitos para muitos
feature: Query Editor
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: c320054d-7f67-4b12-aaa7-785945bf0c18
TQID: 'https://experienceleague.adobe.com/BnWR5Pz41h-CeMuyGKXKBmhRHGcuSShWerJpOWAN7W0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '583'
ht-degree: 68%
---
# Consultar usando uma relação muitos-para-muitos {#querying-using-a-many-to-many-relationship}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como filtrar em um elemento de coleção com operador não existe, alterar nomes para maiúsculas e adicionar um campo calculado para extrair perfis sem log de rastreamento por um período definido.

>[!ENDSHADEBOX]

Neste exemplo, queremos recuperar destinatários não foram contatados durante os últimos 7 dias. Esta consulta aborda todas as entregas.

Este exemplo também mostra como configurar um filtro relacionado à escolha de um elemento de coleção (ou nó laranja). Os elementos de coleção estão disponíveis na janela **[!UICONTROL Field to select]**.

* Qual tabela precisa ser selecionada?

  A tabela de destinatários (**nms:recipient**)

* Campos a serem selecionados para a coluna de saída

  Primary key, Last name, First name e Email.

* Com base em quais critérios as informações são filtradas?

  Com base nos registros de entrega de destinatários, 7 dias antes de hoje.

Siga as etapas abaixo:

1. Abra o editor de consultas genéricas e selecione a tabela Destinatário **[!UICONTROL (nms:recipient)]**.
1. Na janela **[!UICONTROL Data to extract]**, selecione **[!UICONTROL Primary key]**, **[!UICONTROL First name]**, **[!UICONTROL Last name]** e **[!UICONTROL Email]**.

   ![Janela de dados para extração com chave primária, nome, sobrenome e email listados como colunas de saída](assets/query_editor_nveau_33.png)

1. Na janela de classificação, classifique os nomes em ordem alfabética.

   ![Janela de classificação com a opção Classificar definida como Sim para a coluna Sobrenome](assets/query_editor_nveau_34.png)

1. Na janela **[!UICONTROL Data filtering]**, selecione **[!UICONTROL Filtering conditions]**.
1. Na janela **[!UICONTROL Target element]**, a condição do filtro para extrair perfis sem log de rastreamento nos últimos 7 dias envolve duas etapas. O elemento precisa selecionar um link muitos-para-muitos.

   * Comece selecionando o elemento de coleção **[!UICONTROL Recipient delivery logs (broadlog)]** (nó laranja) da primeira coluna **[!UICONTROL Value]**.

     ![Campo para selecionar janela com o elemento de coleção de logs de entrega do destinatário (broadLog) selecionado](assets/query_editor_nveau_67.png)

     Escolha o operador **[!UICONTROL do not exist as]**. Não há necessidade de selecionar um segundo valor nesta linha.

   * O conteúdo da segunda condição do filtro depende da primeira. Aqui, o campo **[!UICONTROL Event date]** é oferecido diretamente na tabela **[!UICONTROL Recipient delivery logs]**, já que há um link para essa tabela.

     ![Campo para selecionar a janela listando os campos de logs de entrega do destinatário, com a Data do evento (@eventDate) realçada](assets/query_editor_nveau_36.png)

     Selecione **[!UICONTROL Event date]** com o operador **[!UICONTROL greater than or equal to]**. Selecione o valor **[!UICONTROL DaysAgo (7)]**. Para fazer isso, clique em **[!UICONTROL Edit expression]** no campo **[!UICONTROL Value]**. Na janela **[!UICONTROL Formula type]**, selecione **[!UICONTROL Process on dates]** e **[!UICONTROL Current date minus n days]**, atribuindo &quot;7&quot; como um valor.

     ![Janela do tipo Fórmula com Processo em datas e Data atual menos n dias definida como 7](assets/query_editor_nveau_37.png)

     A condição de filtro é configurada.

     ![Janela de elemento de destino com o filtro: não existem logs de entrega, como uma data de evento em ou após 7 dias antes de](assets/query_editor_nveau_38.png)

1. Na janela **[!UICONTROL Data formatting]**, alterne os últimos nomes para caixa alta. Clique na linha **[!UICONTROL Last name]** na coluna **[!UICONTROL Transformation]** e selecione **[!UICONTROL Switch to upper case]** no menu suspenso.

   ![Janela de formatação de dados com a lista Transformation para Sobrenome, opção Alternar para maiúsculas realçada](assets/query_editor_nveau_39.png)

1. Use a função **[!UICONTROL Add a calculated field]** para inserir uma coluna na janela de visualização de dados.

   Neste exemplo, adicione um campo calculado com o nome e o sobrenome dos destinatários em uma única coluna. Clique na função **[!UICONTROL Add a calculated field]**. Na janela **[!UICONTROL Export calculated field definition]**, digite um rótulo e um nome interno e escolha o tipo **[!UICONTROL JavaScript Expression]**. Em seguida, insira a seguinte expressão:

   ```
   var rep = source._firstName+" - "+source._lastName
   return rep
   ```

   ![Editor de expressão JavaScript para a coluna Nome - Sobrenome com o script que concatena ambos os campos](assets/query_editor_nveau_40.png)

   Clique em **[!UICONTROL OK]**. A janela **[!UICONTROL Data formatting]** está configurada.

   Para obter mais informações sobre adição de campos calculados, consulte esta seção.

1. O resultado é mostrado na janela **[!UICONTROL Data preview]**. Os destinatários que não tiverem sido contatados nos últimos 7 dias serão exibidos em ordem alfabética. Os nomes são exibidos em caixa alta e a coluna com nome e sobrenome é criada.

   ![Janela de visualização de dados listando destinatários com a coluna de Nome - Sobrenome adicionada](assets/query_editor_nveau_41.png)
