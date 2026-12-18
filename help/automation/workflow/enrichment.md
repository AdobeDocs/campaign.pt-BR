---
product: campaign
title: Enriquecimento
description: Saiba mais sobre a atividade do fluxo de trabalho Enriquecimento
feature: Workflows, Enrichment Activity, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 23bfabac-62cc-4f86-a739-a34a0e183c31
TQID: 'https://experienceleague.adobe.com/f5zQLS5AXT8OcK4BVB0oH6qShvjmZfTgUS6uchiEsZ8'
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
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1768'
ht-degree: 73%
---
# Enriquecimento{#enrichment}

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a adicionar dados, criar um link, configurar a reconciliação de dados e inserir apresentações de oferta com a atividade de Enriquecimento para poder adicionar informações a uma lista de perfis e vinculá-las a uma tabela existente.

>[!ENDSHADEBOX]

A atividade **[!UICONTROL Enrichment]** permite adicionar informações a uma lista de perfis e a vincula a uma tabela existente (criar uma nova associação). Os critérios de reconciliação com perfis no banco de dados também podem ser definidos.

![Diagrama de fluxo de trabalho com atividades de Enriquecimento, como 3 boletins informativos e Serviço de rótulo, alimentando uma atividade Top 1000.](assets/enrichment_design.png)

## Definições {#definitions}

Para utilizar a atividade de enriquecimento, é preciso estar familiarizado com as várias opções disponíveis ao adicionar dados.

![Atividade de Enriquecimento Adicionar link de dados abrindo o Assistente de dados adicionais com os cinco tipos de dados a serem adicionados.](assets/enrichment_edit.png)

A opção **[!UICONTROL Data linked to the filtering dimension]** dá acesso a:

* Dados da dimensão do filtro: acesso aos dados da tabela de trabalho.
* Dados vinculados à dimensão do filtro: acesso aos dados vinculados à tabela de trabalho.

![Selecione campos para adicionar a página com Dados da dimensão de filtro e Dados vinculados às opções de dimensão de filtro.](assets/wf_enrich_linkoptions.png)

A opção **[!UICONTROL A link]** permite criar uma ligação em qualquer tabela do banco de dados.

![Página de definição de link listando os quatro tipos de link, com a opção Definir uma coleção selecionada e a seção Destino do link.](assets/wf_enrich_linkstype.png)

Existem quatro tipos de vinculações:

* **[!UICONTROL Define a collection]**: permite definir um vínculo com uma cardinalidade 1-N entre as tabelas.
* **[!UICONTROL Define a link whose target is still available]**: possibilita definir um vínculo com uma cardinalidade 1-1 entre as tabelas. As condições de associação devem ser definidas por um único registro na tabela do target.
* **[!UICONTROL Define a link whose target does not necessarily exist in the base]**: possibilita definir um vínculo com uma cardinalidade 0-1 entre as tabelas. A condição de unificação deve corresponder a 0 ou 1 (máx.) registro na tabela de destino.

  Essa opção é configurada na guia **[!UICONTROL Simple Join]** que pode ser acessada por meio do link **[!UICONTROL Edit additional data]** da atividade **[!UICONTROL Enrichment]**.

* **[!UICONTROL Define a link by searching for a reference among several options]**: esse tipo de link define uma reconciliação em direção a um registro exclusivo. O Adobe Campaign cria um link para uma tabela de target adicionando uma chave externa na tabela de target para armazenar uma referência ao registro exclusivo.

  Essa opção é configurada na guia **[!UICONTROL Reconciliation and deduplication]** que pode ser acessada por meio do link **[!UICONTROL Edit additional data]** da atividade **[!UICONTROL Enrichment]**.

Os casos de uso que detalham o funcionamento das atividades de Enriquecimento em seu contexto também estão disponíveis nas seguintes seções:

* [Enriquecimento de email com campos de data personalizados](email-enrichment-with-custom-date-fields.md).
* [Enriquecimento de dados](enrich-data.md)
* [Criação da lista de resumo](create-a-summary-list.md)

## Adição de informações {#adding-information}

Use a atividade **[!UICONTROL Enrichment]** para adicionar colunas a uma tabela de trabalho: essa atividade pode ser usada como um complemento para uma atividade de consulta.

A configuração de colunas adicionais é apresentada em [Adding data](query.md#adding-data).

O campo **[!UICONTROL Primary set]** permite selecionar a transição de entrada: os dados da tabela de trabalho dessa atividade serão enriquecidos.

Clique no link **[!UICONTROL Add data]** e selecione o tipo de dados a serem adicionados. A lista de tipos de dados oferecidos depende dos módulos e das opções instalados na sua plataforma. Em uma configuração mínima, é sempre possível adicionar dados vinculados à dimensão do filtro e um link.

![Atividade de Enriquecimento Adicionar link de dados abrindo o Assistente de dados adicionais com os cinco tipos de dados a serem adicionados.](assets/enrichment_edit.png)

No exemplo abaixo, a transição de saída será enriquecida com informações sobre a idade dos perfis de destino.

![Dados para adicionar a página com o campo Idade selecionado na Targeting dimension e listado em Output columns.](assets/enrichment_add_data.png)

Clique com o botão direito na transição de entrada da atividade de enriquecimento para visualizar os dados antes da fase de enriquecimento.

![Menu de contexto na transição após Union 2 com a opção Exibir o destino realçada.](assets/enrichment_content_before.png)

A tabela de trabalho contém os seguintes dados e o esquema associado:

![Visualize a população com os dados da tabela de trabalho antes do enriquecimento e seu esquema com chave primária e dimensão de Direcionamento.](assets/enrichment_content_before_a.png)

Repita esta operação na saída da fase de enriquecimento.

![Menu de contexto na transição após a atividade Enrichment 3 com a opção Display the target realçada.](assets/enrichment_content_after.png)

Veja que os dados relacionados ao perfil idades foram adicionados:

![Visualize a população com a coluna Age adicionada e o esquema enriquecido com Age, Primary key e Targeting dimension.](assets/enrichment_content_after_a.png)

O esquema correspondente também foi enriquecido.

## Gerenciamento de dados adicionais {#managing-additional-data}

Desmarque a opção **[!UICONTROL Keep all additional data from the main set]** se não quiser manter os dados adicionais definidos anteriormente. Neste caso, somente as colunas adicionais que foram selecionadas na atividade de enriquecimento serão adicionadas na tabela de trabalho de saída. As informações adicionais adicionadas às atividades transmitidas não serão salvas.

![Guia Enriquecimento com Manter todos os dados adicionais do conjunto principal limpos e somente a Idade (Targeting dimension) listada.](assets/enrichment_edit_without_additional.png)

Os dados e o esquema na saída do estágio de enriquecimento serão como a seguir:

![Visualize a janela de população com a coluna Idade e seu esquema após o enriquecimento sem os dados adicionais do conjunto principal.](assets/enrichment_content_after_without_additional.png)

## Criação de um link {#creating-a-link}

É possível utilizar a atividade de enriquecimento para criar um link entre os dados de trabalho e o banco de dados do Adobe Campaign: isto será um link local para o fluxo de trabalho entre os dados de entrada.

Por exemplo, se carregar dados de um arquivo que contenha o número da conta, o país e o e-mail dos destinatários, será necessário criar um link para a tabela do país para atualizar essas informações em seus perfis.

Para fazer isso, siga as etapas abaixo:

1. Colete e carregue o seguinte tipo de arquivo:

   ```
   Account number;Country;Email
   18D65;FRANCE;agnes@gmail.com
   243PP;RUSSIA;paul@gmail.com
   55H87;CROATIA;dave@gmail.com
   56U81;USA;susan@gmail.com
   853PI;ITALY;anna@gmail.com
   890LP;FRANCE;robert@gmail.com
   83TY2;SWITZERLAND;mike@gmail.com
   ```

1. Edite a atividade de enriquecimento e clique no link **Add data...** para criar uma ligação com a tabela País.

   ![Fluxo de trabalho com File collector, Data loading (file) e Enrichment, com o link Add data da atividade Enrichment.](assets/enrichment_edit_after_file_box.png)

1. Selecione a opção **[!UICONTROL Link definition]** e clique no botão **[!UICONTROL Next]**. Especifique o tipo de link a ser criado. Neste exemplo, devemos reconciliar o país do destinatário do arquivo com um país na lista de países disponíveis na tabela dedicada do banco de dados. Escolha a opção **[!UICONTROL Define a link by searching for a reference among several options]**. Selecione a tabela do país no campo **[!UICONTROL Target schema]**.

   ![Definição de link com Definir um link procurando uma referência entre várias opções e o destino País (nms).](assets/enrichment_add_a_link_select_option4.png)

1. Finalmente, selecione os campos que permitirão vincular os valores do arquivo de origem àqueles no banco de dados.

   ![Condições de associação de definição de link que mapeiam o País de origem para o campo de rótulo em inglês do esquema País.](assets/enrichment_add_a_link_select_join.png)

Na saída desta atividade de enriquecimento, o esquema temporário conterá o link para a tabela de países:

![Guia Esquema da janela de resultados mostrando a estrutura gerada com a chave estrangeira e o link de País e seus campos.](assets/enrichment_external_link_schema.png)

## Reconciliação dos dados {#data-reconciliation}

A atividade de enriquecimento pode ser usada para configurar a reconciliação de dados, incluindo quando os dados tiverem sido carregados no banco de dados. Nesse caso, a guia **[!UICONTROL Reconciliation]** permite definir o link entre os dados no banco de dados do Adobe Campaign e os dados na tabela de trabalho.

Selecione a opção **[!UICONTROL Identify the targeting document based on work data]**, especifique o esquema em que deseja criar um link e defina as condições de ligação: para fazer isto, selecione os campos a serem reconciliados nos dados de trabalho (**[!UICONTROL Source expression]**) e na dimensão de direcionamento (**[!UICONTROL Destination expression]**).

É possível usar um ou mais critérios de reconciliação.

![Guia Reconciliação com Identificar o documento a partir dos dados de trabalho e das expressões de origem e destino.](assets/enrichment_reconciliations_tab_01.png)

Se várias condições de associação forem especificadas, TODAS elas deverão ser verificadas para que os dados possam ser vinculados.

## Inserção de uma proposta de oferta {#inserting-an-offer-proposition}

A atividade de enriquecimento permite adicionar ofertas ou links para ofertas de destinatários de entrega.

Para obter mais informações sobre a atividade de enriquecimento, consulte esta [seção](enrichment.md).

Por exemplo, é possível enriquecer os dados de uma consulta de destinatário antes de uma entrega.

![Fluxo de trabalho com uma atividade Query, uma atividade Enrichment e uma atividade Direct mail delivery conectada em sequência.](assets/int_enrichment_offer1.png)

Após configurar sua consulta (consulte esta [seção](query.md)):

1. Adicione e abra uma atividade de enriquecimento.
1. Na guia **[!UICONTROL Enrichment]**, selecione **[!UICONTROL Add data]**.
1. Selecione **[!UICONTROL An offer proposition]** nos tipos de dados para adicionar.

   ![Selecione o tipo de dados para adicionar a página com uma apresentação de oferta selecionada.](assets/int_enrichment_offer2.png)

1. Especifique um identificador e um rótulo para a proposta que será adicionada.
1. Especifique a seleção da oferta. Há duas opções possíveis para isso:

   * **[!UICONTROL Search for the best offer in a category]**: marque esta opção e especifique os parâmetros de chamada do mecanismo de oferta (espaços de oferta, categoria ou tema(s), data de contato, número de ofertas a serem mantidas). O mecanismo calculará automaticamente as ofertas para adicionar de acordo com esses parâmetros. Recomendamos completar o campo **[!UICONTROL Category]** ou o campo **[!UICONTROL Theme]**, em vez de ambos ao mesmo tempo.

     ![Página de apresentação da oferta com campos de identificador, rótulo, Espaço, Categoria da oferta e Data de contato para a melhor pesquisa de oferta.](assets/int_enrichment_offer3.png)

   * **[!UICONTROL A predefined offer]**: marque esta opção e especifique um espaço de ofertas, uma oferta específica e uma data de contato para configurar diretamente a oferta que deseja adicionar, sem chamar o mecanismo de oferta.

     ![Página de apresentação da oferta com identificador, rótulo, Espaço, uma Oferta específica e data de contato para uma oferta predefinida.](assets/int_enrichment_offer4.png)

1. Em seguida, configure uma atividade de entrega que corresponda ao canal escolhido. Consulte [Entregas entre canais](cross-channel-deliveries.md).

   O número de propostas disponíveis para pré-visualizar depende da configuração executada na atividade de enriquecimento, ao invés de qualquer configuração possível executada diretamente na entrega.

Para especificar propostas de oferta, também é possível optar por referenciar um link para uma oferta. Para obter mais informações, consulte a seguinte seção [Referência a um link para uma oferta](#referencing-a-link-to-an-offer).

## Referenciar um link para uma oferta {#referencing-a-link-to-an-offer}

Também é possível referenciar um link para uma oferta em uma atividade de enriquecimento.

Para fazer isso:

1. Selecione **[!UICONTROL Add data]** na guia **[!UICONTROL Enrichment]** da atividade.
1. Na janela onde você escolhe o tipo de dados a serem adicionados, selecione **[!UICONTROL A link]**.
1. Selecione o tipo de link que deseja estabelecer, assim como seu target. Nesse caso, o target é o esquema de oferta.

   ![Página de definição de link com um link cujo destino está sempre disponível e Ofertas de marketing (nms) como esquema de destino.](assets/int_enrichment_link1.png)

1. Especifique a ligação entre os dados da tabela de entrada na atividade de enriquecimento (aqui a tabela de destinatários) e a tabela de ofertas. Por exemplo, é possível vincular um código de oferta a um destinatário.

   ![Condições de associação de definição de link que vinculam a cryptedId de origem ao código de oferta, com a oferta do Identificador.](assets/int_enrichment_link2.png)

1. Em seguida, configure uma atividade de entrega que corresponda ao canal escolhido. Consulte [Entregas entre canais](cross-channel-deliveries.md).

   >[!NOTE]
   >
   >O número de propostas disponíveis para a pré-visualização depende da configuração realizada na entrega.

## Armazenamento de classificações e pesos de ofertas {#storing-offer-rankings-and-weights}

Por padrão, quando uma atividade de **enriquecimento** é usada para entrega de ofertas, suas classificações e seus pesos não são armazenados na tabela de propostas.

A atividade **[!UICONTROL Offer engine]** armazena essas informações por padrão.

No entanto, é possível armazenar essas informações da seguinte maneira:

1. Crie uma chamada para o mecanismo de oferta em uma atividade de enriquecimento feita após uma consulta e antes de uma atividade de entrega.
1. Na janela principal da atividade, selecione **[!UICONTROL Edit additional data...]**.

   ![Guia Enrichment listando as colunas de apresentação de oferta, com o link Edit additional data realçado.](assets/ita_enrichment_rankweight_1.png)

1. Adicione as colunas **[!UICONTROL @rank]** para a classificação e **[!UICONTROL @weight]** para o peso da oferta.

   ![Selecione a janela de colunas adicional com colunas de Peso e Classificação adicionadas à proposta usando Adicionar um subitem.](assets/ita_enrichment_rankweight_2.png)

1. Confirme sua adição e salve seu fluxo de trabalho.

A entrega armazena automaticamente a classificação e o peso das ofertas. Essas informações estão visíveis na guia **[!UICONTROL Offers]** da entrega.
