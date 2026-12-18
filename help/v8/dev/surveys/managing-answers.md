---
product: campaign
title: Gerenciar respostas
description: Saiba como gerenciar respostas de pesquisas
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 0b5dc602-e16f-4bf1-bd8f-352e0bc78996
TQID: 'https://experienceleague.adobe.com/-xjK3nxUc4Lz-mWyVoUbbIJ8HQvyLRInYk-w8zYLYE4'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1205'
ht-degree: 71%
---
# Gerenciar respostas{#managing-answers}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como armazenar respostas coletadas em campos arquivados, arquivar respostas brutas e atribuir pontuações para poder salvar uma cópia bruta das respostas coletadas e usar pontuações em testes ou scripts.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>As pesquisas não estão disponíveis para [implantações do FFDA do Campaign](../../architecture/enterprise-deployment.md).



## Armazenar respostas coletadas {#storing-collected-answers}

Além dos modos de armazenamento padrão comuns a todos os formulários Web no Adobe Campaign (campo de banco de dados e variável local), as pesquisas permitem a extensão dinâmica do modelo de dados usando campos arquivados.

>[!CAUTION]
>
>Esta opção está disponível somente para aplicações Web do tipo **Pesquisa.** Não é oferecido para outros tipos de formulários Web.

### Armazenamento em um campo arquivado {#storing-in-an-archived-field}

É fácil estender o modelo de dados adicionando novos espaços de armazenamento para salvar as respostas fornecidas em pesquisas. Para fazer isso, marque a opção **[!UICONTROL Store answers to a question]** ao criar o campo de entrada. Clique no link **[!UICONTROL New field...]** e forneça suas propriedades:

![Caixa de diálogo Armazenar respostas a uma pergunta selecionada e a caixa de diálogo Criar novo campo arquivado para um campo Contrato.](assets/s_ncs_admin_survey_new_space.png)

Insira o rótulo e o nome do campo e selecione o tipo de campo: Texto, Booliano, Número inteiro ou decimal, Data, etc.

O tipo de campo selecionado envolve um controle dos dados quando as respostas são inseridas por usuários. Para campos de **texto**, é possível adicionar uma restrição (letra maiúscula, formato) ou um link a uma enumeração existente para forçar a seleção.

Para adicionar uma restrição, selecione-a na lista suspensa. Há dois tipos de restrições:

1. Caixa de caracteres

   As informações inseridas podem ser armazenadas no campo nos seguintes formatos: todas maiúsculas, todas minúsculas ou com letra inicial maiúscula. Essa restrição não exige que o usuário insira os dados no formato selecionado, mas o conteúdo inserido no campo será convertido quando salvo.

1. Formato dos dados

Se esse campo for usado em uma lista, os valores da enumeração poderão ser recuperados automaticamente na tabela de valores usando o link **[!UICONTROL Initialize the list of values from the database]**, acima da lista de valores.

Por exemplo, é possível criar uma lista suspensa para o usuário selecionar seu idioma nativo. O campo arquivado correspondente pode ser associado à enumeração de **idioma** que contém uma lista de idiomas:

![Criar nova caixa de diálogo de campo arquivado com a enumeração de idioma selecionada e o ícone Editar link realçado.](assets/s_ncs_admin_survey_database_values_2b.png)

O ícone **[!UICONTROL Edit link]**, localizado à direita do campo, permite editar o conteúdo desta enumeração:

![Editor de Idioma de Enumeração (idioma) listando os valores inglês, francês e alemão.](assets/s_ncs_admin_survey_database_values_2c.png)

Na guia **[!UICONTROL General]** do campo, o link **[!UICONTROL Initialize the list of values from the database]** permite inserir automaticamente a lista de rótulos oferecidos.

![Guia Geral do campo suspenso, Inicialize a lista de valores do link do banco de dados preenchendo os rótulos de idioma.](assets/s_ncs_admin_survey_database_values_2.png)

**Exemplo**: armazenamento dos contratos de um destinatário em um campo

Para armazenar diferentes tipos de contratos em um campo, crie um campo de entrada **[!UICONTROL Text]** e selecione a opção **[!UICONTROL Store answers to a question]**.

Clique no link **[!UICONTROL New field...]** e insira as propriedades do campo. Selecione a opção **[!UICONTROL Multiple values]** para habilitar o armazenamento de vários valores.

![Criar nova caixa de diálogo de campo arquivado para Contratos com a opção Vários valores selecionada.](assets/s_ncs_admin_survey_storage_multi_ex1.png)

Crie campos de entrada para outros contratos e armazene os dados no mesmo campo arquivado.

![Caixa de diálogo de armazenamento e seletor de campo vinculando um campo de entrada ao campo arquivado de Contratos.](assets/s_ncs_admin_survey_storage_multi_ex2.png)

Quando os usuários aprovarem a pesquisa, suas respostas serão armazenadas no campo **[!UICONTROL Contracts]**.

Em nosso exemplo, para as seguintes respostas:

![Página de pesquisa de contratos com quatro campos de contrato preenchidos com os valores M, L, T e V.](assets/s_ncs_admin_survey_storage_multi_ex3.png)

O perfil do entrevistado conterá os quatro contratos inseridos.

Elas podem ser visualizadas na guia **[!UICONTROL Answers]** da pesquisa ao exibir as colunas relevantes.

![Guia Respostas listando respostas com as colunas Contrat_1 a Contrat_4 mostrando os valores de respostas de vários valores.](assets/s_ncs_admin_survey_storage_multi_ex4.png)

Você também pode filtrar destinatários com base em respostas para exibir apenas os usuários que interessam a você. Para fazer isso, crie um fluxo de trabalho de segmentação e use a caixa **[!UICONTROL Survey responses]**.

![Fluxo de trabalho de direcionamento com a atividade Survey responses arrastada da paleta Targeting para o diagrama.](assets/s_ncs_admin_survey_read_responses_wf.png)

Crie a consulta com base nos perfis que você deseja recuperar. No exemplo a seguir, a consulta permite selecionar perfis com pelo menos dois contratos, incluindo um contrato do tipo A.

![A atividade de respostas da pesquisa e sua caixa de diálogo de consulta são filtradas em Contract_1 igual a E e Contract_2 igual a R.](assets/s_ncs_admin_survey_read_responses_edit.png)

Para cada formulário, as respostas fornecidas podem ser usadas em campos ou rótulos. Use a sintaxe a seguir para o conteúdo armazenado em um campo arquivado:

```html
<%= ctx.webAppLogRcpData.name of the archived field %
```

>[!NOTE]
>
>Para outros tipos de campos, a sintaxe é detalhada [nesta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/query/query-editor){target="_blank"} (documentação do Campaign v8).

### Configurações de armazenamento {#storage-settings}

É possível arquivar respostas de pesquisas em formato XML. Isso permite salvar uma cópia bruta das respostas coletadas, o que pode ser útil caso haja uma padronização excessiva dos dados em uma lista discriminada. [Saiba mais](publish-track-and-use-collected-data.md#standardizing-data)

>[!CAUTION]
>
>O arquivamento de respostas brutas interfere no espaço de armazenamento necessário. Use essa opção com cuidado.

Para fazer isso:

* Edite as propriedades da pesquisa por meio do botão **[!UICONTROL Properties]** da guia **[!UICONTROL Edit]**.
* Clique no link **[!UICONTROL Advanced parameters]** e marque a opção **[!UICONTROL Save a copy of raw answers]**.

![Caixa de diálogo Parâmetros avançados do aplicativo Web com a opção Salvar uma cópia de respostas brutas selecionada.](assets/s_ncs_admin_survey_xml_archive_option.png)

Você pode habilitá-lo por padrão para todas as pesquisas (esta opção é aplicada quando a pesquisa é publicada). Para fazer isso, crie a opção **[!UICONTROL NmsWebApp_XmlBackup]** e atribua o valor **[!UICONTROL 1]** a ela, conforme mostrado abaixo:

Nó ![Options em Administration, Platform com a opção NmsWebApp_XmlBackup criada com o valor 1.](assets/s_ncs_admin_survey_xml_global_option.png)

## Gerenciamento de pontuação {#score-management}

Você pode atribuir uma pontuação às opções oferecidas nas páginas do formulário. As pontuações só podem ser vinculadas a perguntas fechadas: caixa de seleção, valor de uma lista suspensa, subscrição e etc.

![Campo de caixa de combinação Guia geral listando valores de cartão-fidelidade Padrão para VIP com uma coluna de Pontuação de 2,00 a 10,00.](assets/s_ncs_admin_survey_score_create.png)

As pontuações são acumuladas e salvas no lado do servidor ao confirmar a página, ou seja, quando o usuário clica no botão **[!UICONTROL Next]** ou **[!UICONTROL Finish]**.

>[!NOTE]
>
>Você pode usar valores positivos ou negativos, inteiros ou não inteiros.

As pontuações podem ser usadas em testes ou scripts.

>[!CAUTION]
>
>As pontuações não podem ser usadas nas condições de visibilidade para campos que estão na mesma página. No entanto, elas podem ser usadas nas páginas subsequentes.

* Para usar pontuações em testes, use o campo **[!UICONTROL Score]** na fórmula de cálculo de teste, conforme mostrado abaixo:

  ![Teste a atividade com uma condição na pontuação maior que 6, selecionando o campo Pontuação no documento de Contexto.](assets/s_ncs_admin_survey_score_in_a_test.png)

* Você pode usar a pontuação em um script.

**Exemplo**: calcule uma pontuação e use-a como uma condição para a exibição da próxima página:

* Em uma pesquisa, a próxima página permite atribuir pontuações diferentes aos usuários, dependendo do valor selecionado na lista suspensa:

  ![Campo suspenso de níveis de classe, Pré-escola para Faculdade, com pontuações de 2,00 a 7,00.](assets/s_ncs_admin_survey_score_exa.png)

* Você pode combinar essa pontuação com um segundo valor, dependendo da opção selecionada:

  ![Campo de múltipla escolha Você está... com o Pai pontuado 7,00 e o Aluno pontuado 2,00.](assets/s_ncs_admin_survey_score_exb.png)

* Quando o usuário clica no botão **[!UICONTROL Next]**, os dois valores são somados.

  ![Página de boas-vindas com Junior high selecionado na lista Nível e a opção Pai selecionada em Status.](assets/s_ncs_admin_survey_score_exe.png)

* As condições podem ser aplicadas para que a página seja exibida de acordo com a pontuação. Isso é configurado da seguinte maneira:

  ![Atividade Test com uma condição Edit branch: pontuação maior que 7,00.](assets/s_ncs_admin_survey_score_exd.png)

  ![A atividade de teste é roteada para o Nível 1 quando a pontuação estiver abaixo de 7, para o Nível 2 quando for igual a 7 e para o Nível 3 acima de 7.](assets/s_ncs_admin_survey_score_exg.png)
