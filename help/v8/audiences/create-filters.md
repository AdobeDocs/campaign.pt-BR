---
title: Trabalhar com filtros no Adobe Campaign
description: Saiba como filtrar seus dados e salvar filtros no Campaign
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 873578f6-6af9-4d0c-8df3-cce320fc6a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ZhEye69T-u--8tgV8ONBX9nRkdJFUSvx8RIKqq0bFsI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2431'
ht-degree: 32%
---
# Trabalhar com filtros{#create-filters}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar filtros predefinidos, filtros rápidos e filtros avançados para acessar rapidamente um subconjunto definido, criar filtros personalizados em campos específicos e salvar e compartilhar filtros avançados com outros usuários do Campaign.

>[!ENDSHADEBOX]

A filtragem de dados é o processo de restringir um conjunto de dados somente aos registros que correspondam a critérios específicos. Esse subconjunto pode ser usado para ações direcionadas (como atualizações ou criação de públicos-alvo) ou para análise.

Ao navegar pelo Campaign, os dados são exibidos em listas. Aplique filtros integrados para acessar rapidamente um subconjunto definido, como endereços em quarentena, destinatários não direcionados ou registros dentro de uma faixa etária ou com uma data de criação específica.

Além disso, você pode criar filtros personalizados, salvá-los para uso futuro e compartilhá-los com outros usuários do Campaign.

Os filtros são aplicados **dinamicamente**: sempre que os dados são alterados, os resultados filtrados são atualizados automaticamente.

>[!NOTE]
>
>As configurações da interface do usuário são definidas localmente no nível do dispositivo. Às vezes, poderá ser necessário limpar esses dados, principalmente se surgirem problemas ao atualizar dados. Para fazer isso, use o menu **[!UICONTROL File > Clear the local cache]**.

Os seguintes tipos de filtros estão disponíveis no Adobe Campaign:

* [Filtros predefinidos](#predefined-filters)
* [Filtros rápidos](#quick-filters)
* [Filtros personalizados avançados](#advanced-filters)

## Filtros predefinidos{#predefined-filters}

### Filtros predefinidos nos painéis

Por padrão, o Adobe Campaign exibe todos os registros do banco de dados que o operador tem permissão para ler. É possível filtrar esses dados usando as opções disponíveis na seção superior da janela do navegador.

![Painel de destinatários com a área de filtro realçada: ícone de pasta, campo de pesquisa rápida e lista de classificação](assets/filter_web_zone.png)

Há várias maneiras de filtrar os dados a serem exibidos. Se necessário, eles podem ser usados juntos. Navegue pelas guias abaixo para saber mais sobre as opções de filtragem.


>[!BEGINTABS]

>[!TAB Filtrar por pasta]

Para filtrar dados com base em sua pasta, clique no ícone **[!UICONTROL Folder]** e selecione a pasta que contém os dados a serem exibidos.

![Menu Pasta expandido de Perfis e Destinos para Destinatários, Clientes e Novo](assets/filter_web_select_folder.png)

Somente os perfis na pasta são exibidos:

![Lista de destinatários filtrada em Perfis e Destinos > Destinatários > Clientes > Nova pasta](assets/filter_web_folder_display.png)

Utilize o xis à direita do campo de seleção da pasta para retornar ao modo de exibição padrão.

>[!TAB Filtrar por status]

Dependendo do tipo de informação exibida, é possível aplicar um filtro por status ou por estado.

Por exemplo, para deliveries, você pode optar por exibir somente deliveries concluídos como mostrado abaixo:

![Lista suspensa de status do painel de entregas listando Todos, Em edição, Concluído e outros estados](assets/filter_delivery.png)

>[!TAB Solicitar por]

É possível selecionar a ordem de classificação dos dados oferecidos nas páginas por meio da lista suspensa à direita do campo de filtragem &#39;por pasta&#39;. O conteúdo desse campo depende do tipo de dados na página.

Por exemplo, você pode classificar tarefas por prioridade, data de criação ou ordem alfabética.

![Lista suspensa de classificação do painel de tarefas com rótulo de A a Z, Mais novo primeiro, Mais antigo primeiro e Por prioridade](assets/order_data_sample.png)

>[!TAB Pesquisa rápida]

Use o campo de pesquisa para acessar rapidamente o item que procura: insira os caracteres incluídos no rótulo ou nome interno do item que deseja exibir e, em seguida, confirme para aplicar um filtro automático aos dados na página.

![Painel de entregas filtrado ao inserir notícias no campo de pesquisa](assets/filter_search.png)

Para exibir todos os itens novamente, clique no xis para excluir o conteúdo do campo de pesquisa.

>[!ENDTABS]

### Filtros predefinidos no Explorer

Filtros predefinidos estão disponíveis no botão **Filtros** acima de cada lista.

Por exemplo, para os perfis, os seguintes filtros integrados estão disponíveis:

![Lista suspensa de filtros da lista de destinatários mostrando filtros internos como Abertos, mas não clicados](assets/built-in-filters.png)

Você pode acessar os detalhes dos filtros no nó **[!UICONTROL Profiles and Targets > Pre-defined filters]** do Explorer.

>[!NOTE]
>
>Para todas as outras listas de dados, os filtros predefinidos são armazenados no nó **[!UICONTROL Administration > Configuration > Predefined filters]**.

Select um filtro para exibir sua definição.

![Nó de filtros predefinidos no Explorer com o filtro Aberto selecionado e suas condições de filtro exibidas](assets/predefined-filter-list.png)

Use a última guia para visualizar os dados filtrados.

![Guia Visualizar do filtro predefinido Por intervalo de idade, com idade mínima de 25 e máxima de 45 anos e destinatários correspondentes](assets/built-in-filter-preview.png)


+++  Filtros predefinidos embutidos para perfis

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Rótulo</strong><br /> </td> 
   <td> <strong>Consulta</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Aberto<br /> </td> 
   <td> Seleciona destinatários que abriram uma entrega.<br /> </td> 
  </tr> 
  <tr> 
   <td> Aberto, mas não clicado<br /> </td> 
   <td> Seleciona destinatários que abriram uma entrega, mas não clicaram em um link.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatários inativos<br /> </td> 
   <td> Seleciona destinatários que não abriram uma entrega em X meses.<br /> </td> 
  </tr> 
  <tr> 
   <td> Última atividade por tipo de dispositivo<br /> </td> 
   <td> Seleciona destinatários que clicaram em ou abriram a entrega Y usando o dispositivo X nos últimos Z dias.<br /> </td> 
  </tr> 
  <tr> 
   <td> Última atividade por tipo de dispositivo (rastreamento)<br /> </td> 
   <td> Seleciona destinatários que clicaram em ou abriram a entrega Y usando o dispositivo X nos últimos Z dias.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatários não direcionados<br /> </td> 
   <td> Seleciona destinatários que nunca foram direcionados por canal Y em X meses.<br /> </td> 
  </tr> 
  <tr> 
   <td> Destinatários muito ativos<br /> </td> 
   <td> Seleciona destinatários que clicaram em uma entrega pelo menos X vezes nos últimos Y meses.<br /> </td> 
  </tr> 
  <tr> 
 <td> Incluir endereço de email na lista de bloqueios<br /> </td> 
    <td> Seleciona os destinatários cujo endereço de email está na lista de bloqueios.<br/> </td>
  </tr> 
  <tr> 
   <td> Endereço de email na quarentena<br /> </td> 
   <td> Seleciona destinatários cujo endereço de email está em quarentena.<br /> </td> 
  </tr> 
  <tr> 
   <td> Endereços de email duplicados na pasta<br /> </td> 
   <td> Seleciona destinatários cujo endereço de email está duplicado na pasta.<br /> </td> 
  </tr> 
  <tr> 
   <td> Não aberto nem clicado<br /> </td> 
   <td> Seleciona destinatários que não abriram ou não clicaram em uma entrega.<br /> </td> 
  </tr> 
  <tr> 
   <td> Novos destinatários (dias)<br /> </td> 
   <td> Seleciona destinatários que foram criados nos últimos X dias.<br /> </td> 
  </tr> 
  <tr> 
   <td> Novos destinatários (minutos)<br /> </td> 
   <td> Seleciona destinatários que foram criados nos últimos X minutos.<br /> </td> 
  </tr> 
  <tr> 
   <td> Novos destinatários (meses)<br /> </td> 
   <td> Seleciona destinatários que foram criados nos últimos X meses.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por assinatura<br /> </td> 
   <td> Seleciona destinatários por assinatura.<br /> </td> 
  </tr> 
  <tr> 
   <td> Ao clicar em um link específico<br /> </td> 
   <td> Seleciona destinatários que clicaram em um determinado URL em uma entrega.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por comportamento pós-entrega<br /> </td> 
   <td> Seleciona destinatários de acordo com seu comportamento após receber uma entrega.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por data de criação<br /> </td> 
   <td> Seleciona destinatários por data de criação, por um período variando de X meses (data atual menos n meses) para Y meses (data atual menos n meses).<br /> </td> 
  </tr> 
  <tr> 
   <td> Por lista<br /> </td> 
   <td> Seleciona destinatários por lista.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por número de cliques<br /> </td> 
   <td> Seleciona destinatários que clicaram em uma entrega nos últimos X meses.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por número de mensagens recebidas<br /> </td> 
   <td> Seleciona destinatários de acordo com o número de mensagens recebidas.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por número de aberturas<br /> </td> 
   <td> Seleciona destinatários que abriram entregas entre X e Y ao longo da quantidade Z de tempo.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por nome ou email<br /> </td> 
   <td> Seleciona destinatários de acordo com seu nome ou email.<br /> </td> 
  </tr> 
  <tr> 
   <td> Por faixa etária<br /> </td> 
   <td> Seleciona destinatários de acordo com sua idade.<br /> </td> 
  </tr> 
 </tbody> 
</table>

+++

#### Filtros padrão{#default-filters}

Os campos acima de cada lista permitem usar o **filtro padrão predefinido** para esta lista. Para a lista de recipients, você pode filtrar pelo nome e endereço de email por padrão.

![Lista de destinatários filtrada com Lucas no campo Sobrenome padrão, retornando dois perfis](assets/filter-recipient-name.png)


>[!NOTE]
>
>O caractere **%** substitui qualquer cadeia de caracteres. Por exemplo, digite `%@gmail.com` no campo Email para exibir todos os perfis com um endereço do Gmail. Digite `%@L` no campo Sobrenome para exibir todos os perfis com um L no sobrenome.

Para alterar o filtro padrão de uma lista de destinatários, navegue até o nó **[!UICONTROL Profiles and Targets > Predefined filters]**.

Para todos os outros tipos de dados, configure o filtro padrão por meio do nó **[!UICONTROL Administration > Configuration > Predefined filters]**.

Siga as etapas abaixo:

1. Selecione o filtro que deseja usar como padrão.
1. Clique na guia **[!UICONTROL Parameters]** e selecione **[!UICONTROL Default filter for the associated document type]**.

   ![Guia Parâmetros de um filtro predefinido com o Filtro padrão para o tipo de documento associado selecionado](assets/change-default-filter.png)

1. Desmarque essa mesma opção para o filtro predefinido padrão atual.
1. Clique em **[!UICONTROL Save]** para aplicar o filtro.
1. Navegue até a pasta Recipient e clique no ícone **[!UICONTROL Remove this filter]** à direita do filtro atual: o novo filtro padrão está disponível.
   ![Lista de destinatários com o filtro padrão Por assinatura e seu menu suspenso Campo de serviço](assets/updated-default-filter.png)


## Filtros rápidos{#quick-filters}

Você pode definir e combinar **Filtros rápidos** para criar filtros personalizados em campos específicos.

Depois de adicionados, os campos de filtro rápido são exibidos acima da lista de dados, um após o outro. Eles podem ser excluídos de maneira independente.

Os filtros rápidos são específicos para cada operador e são reiniciados sempre que o operador limpa o cache do console do cliente.

Se precisar reutilizar um filtro, crie um **filtro avançado** e salve-o. [Saiba mais](#advanced-filters).

Para criar um **filtro rápido**, siga estas etapas:

1. Clique com o botão direito do mouse no campo que deseja filtrar e selecione **[!UICONTROL Filter on this field]**.

   ![Clique com o botão direito do mouse no campo Idioma com o Filtro neste campo realçado](assets/quick-filter-on-this-field.png)

   Os campos de filtro padrão são exibidos acima da lista.

   ![Lista de destinatários com um filtro Idioma igual a Inglês adicionado acima da lista](assets/quick-filter-above-list.png)

1. Select as opções de filtro.
1. Se necessário, use o ícone cinza no lado direito de um filtro para removê-lo.
1. É possível combinar filtros para refiná-los.

   ![Filtros rápidos de Idioma e Email combinados acima da lista, com o menu suspenso do operador de Email aberto](assets/add-filter-above-the-list.png)


Se você precisar filtrar em um campo que não está disponível no formulário, mas está nas colunas, filtre nessa coluna. Para fazer isso,

1. Clique no ícone **[!UICONTROL Configure list]**.

   ![Lista de destinatários com o ícone Configurar lista na parte inferior direita da lista](assets/configure-list.png)

1. Select a coluna a ser exibida, por exemplo, a idade dos destinatários, e clique em **Ok**.

   ![Caixa de diálogo de configuração de lista com o campo Idade adicionado às colunas de Saída](assets/add-age-column.png)

1. Clique com o botão direito do mouse na coluna **Age** na lista de destinatários, e depois selecione **[!UICONTROL Filter on this column]**.

   ![Clique com o botão direito do mouse no menu na lista de destinatários com Filtro nesta coluna realçado. Coluna Idade exibida](assets/age-filter-on-this-column.png)

   Em seguida, é possível selecionar as opções de filtragem por idade. Adicione outro filtro na página para definir um intervalo.

   ![Dois filtros de idade, maiores que 20 e menores que 30, que retornam quatro destinatários](assets/filter-on-age.png)

## Filtros avançados{#advanced-filters}

Combine critérios complexos em **Filtros avançados** personalizados. Use esses filtros para criar uma consulta complexa ou uma combinação de consultas sobre seus dados. Esses filtros podem ser salvos e compartilhados com outros usuários do Campaign.

### Criar um filtro avançado{#create-adv-filters}

Para criar um **filtro avançado**, clique no botão **[!UICONTROL Filters]** e selecione **[!UICONTROL Advanced filter...]**.

![Menu suspenso Filtros da lista de destinatários com filtro Avançado... realçado na parte inferior](assets/adv-filter.png)

Você também pode clicar com o botão direito do mouse na lista de dados e selecionar **[!UICONTROL Advanced filter...]**.

Defina as condições de filtragem. No exemplo abaixo, você filtrará por recipients cujo número de conta não começa com NL e que vivem em Paris ou Los Angeles.

1. Clique no ícone **[!UICONTROL Edit expression]** da coluna **[!UICONTROL Expression]**.

   ![Caixa de diálogo de filtro avançado com o ícone Editar expressão na coluna Expressão](assets/edit-exp.png)

1. Select o campo para filtrar.
1. Select é o operador a ser aplicado na lista suspensa.

   ![Caixa de diálogo de filtro avançado com a expressão Account # e a lista suspensa Operator aberta](assets/select-operator.png)

1. Selecione um valor esperado na coluna **[!UICONTROL Value]**. Você pode combinar vários filtros para refinar a consulta. Para adicionar uma condição de filtro, clique em **[!UICONTROL Add]**.

   ![A caixa de diálogo do filtro avançado com Account # começa com NL e uma nova linha And adicionada](assets/add-an-exp.png)

   >[!NOTE]
   >
   >É possível atribuir uma hierarquia para as expressões ou alterar a ordem das expressões de query utilizando as setas da barra de ferramentas.

1. Três operadores estão disponíveis para combinar expressões: **And**, **Or**, **Except**. Clique na seta para alternar para **Ou**.

   ![Caixa de diálogo de filtro avançado com a lista de operadores And, Or e Except aberta na segunda condição Cidade](assets/select-or-operator.png)

1. Clique em **[!UICONTROL Ok]** para criar o filtro e aplicá-lo à lista atual.

O filtro aplicado é exibido acima da lista.

![Lista de destinatários com o filtro avançado aplicado mostrado como um link azul acima da lista](assets/adv-filter-link.png)

Para editar ou modificar esse filtro, clique no link de descrição em azul, acima da lista.


### Salvar um filtro avançado{#save-adv-filters}

Você pode salvar um filtro avançado como um [filtro predefinido](#predefined-filters), para poder reutilizá-lo e compartilhá-lo com outros usuários do Campaign.

Para salvar um filtro avançado, siga as etapas abaixo:

1. Clique na descrição do filtro para editá-lo.
1. Clique no ícone **[!UICONTROL Save as filter]** na seção superior direita da janela.

   ![Caixa de diálogo de filtro avançado com o ícone Salvar como filtro na parte superior direita](assets/save-as-filter.png)

1. Insira um nome para este filtro e salve-o.

   ![Caixa de diálogo de filtro de aplicativo com o rótulo Paris - Novos usuários de LA e as condições de filtro](assets/application-filter-save.png)

O filtro foi adicionado aos [filtros predefinidos](#predefined-filters). Ela pode ser atualizada a partir desse nó.

![Nó de filtros predefinidos listando o novo filtro Paris - LA Novos Usuários com sua definição](assets/added-to-predefined-filters.png)

>[!NOTE]
>
>Você pode adicionar um atalho para o filtro ativá-lo no teclado.



Esse filtro também está disponível nos filtros predefinidos da lista de recipients.

![Lista suspensa de filtros da lista de destinatários com o novo filtro Paris - Novos usuários de LA realçado](assets/access-to-new-predefined-filter.png)



### Usar um filtro para definir um segmento {#filter-as-segment}

Você pode usar e combinar filtros para criar um segmento de população do target.

Depois de salvos, os filtros avançados ficam disponíveis ao selecionar a população de destino de uma mensagem, na seção **[!UICONTROL User filters]**.

![Caixa de diálogo Tipo de Destino com o filtro Paris - Novos Usuários da LA salvo selecionado em Filtros de usuário](assets/adv-filter-target-type.png)


>[!NOTE]
>
>Use o **[!UICONTROL Exclude recipients from this segment]** para direcionar somente contatos que não correspondam aos critérios do filtro.


### Usar funções para criar filtros avançados{#use-functions-adv-filters}

Para executar recursos avançados de filtragem, use funções para definir o conteúdo do filtro. O editor de filtro Avançado aproveita todos os recursos do editor de consulta do Campaign.

Saiba como criar consultas avançadas nestes exemplos completos:

* Saiba como segmentar em atributos de destinatários simples [nesta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=pt-BR){target="_blank"}.
* Saiba como filtrar destinatários não contatados nos últimos 7 dias nesta [página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/query-many-to-many-relationship.html?lang=pt-BR){target="_blank"}.
* Saiba como recuperar a lista de operadores que podem ser filtrados por Contas ativas nesta [página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=pt-BR){target="_blank"}.
* Saiba como criar um público-alvo de email de aniversário na [esta página](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/send-a-birthday-email.html?lang=pt-BR){target="_blank"}.


### Parâmetros avançados para filtros predefinidos {#param-for-data-filters}

Parâmetros avançados estão disponíveis para filtros predefinidos. Para acessá-las, navegue até a guia **[!UICONTROL Parameters]** do filtro.

* Para exibir o filtro por padrão para todas as listas baseadas neste tipo de Documento, selecione a opção **[!UICONTROL Default filter for the associated document type]**.

  Por exemplo, o filtro **[!UICONTROL By name or login]** é aplicado aos operadores. Essa opção está selecionada, de modo que o filtro é sempre exibido em todas as listas de operadores.

* Para disponibilizar um filtro para todos os operadores de campanha, selecione a opção **[!UICONTROL Filter shared with other operators]**.

* Para definir um formulário para selecionar os critérios de filtragem, selecione a opção **[!UICONTROL Use parameter entry form]**. Este formulário deve ser inserido no formato XML na guia **[!UICONTROL Form]**. Por exemplo, o filtro predefinido interno **[!UICONTROL Recipients who have opened]**, disponível na lista de destinatários, exibe um campo de filtro que permite selecionar a entrega à qual o filtro se aplica.

![Guia Parâmetros de um filtro predefinido e a caixa de diálogo Parâmetros Avançados com a opção Não restringir o filtro](assets/predefined-filters-parameters.png)


* O link **[!UICONTROL Advanced parameters]** permite definir configurações adicionais.

  * Você pode associar uma tabela SQL ao filtro para torná-la comum a todos os editores que a compartilham.
  * Para impedir que qualquer usuário substitua o filtro, selecione a opção **[!UICONTROL Do not restrict the filter]**. Por exemplo, essa opção está ativa para os filtros &quot;Destinatários de um delivery&quot; e &quot;Destinatários de deliveries pertencentes a uma pasta&quot; que estão disponíveis no assistente de delivery. Esses filtros não podem ser sobrecarregados.

