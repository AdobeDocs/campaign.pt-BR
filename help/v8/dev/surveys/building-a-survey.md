---
product: campaign
title: Criar uma pesquisa
description: Conheça as principais etapas para criar uma pesquisa
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 8d83dfd5-70ec-4656-965b-f6b5e6f9eec1
TQID: https://experienceleague.adobe.com/aeRP0GoE5lu3eUsJ4kg8DoUnqFeipazoax--zX8Lv60
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1033'
ht-degree: 73%
---
# Criar uma pesquisa{#building-a-survey}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como criar uma pesquisa, adicionar campos e configurar controles de múltipla escolha e contêineres de perguntas para disponibilizar a pesquisa aos usuários e coletar e arquivar respostas no banco de dados.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>As pesquisas não estão disponíveis para [implantações do FFDA do Campaign](../../architecture/enterprise-deployment.md).



## Criar uma nova pesquisa {#creating-a-new-survey}

Este capítulo detalha o design de um formulário do tipo de **Pesquisa** usando o Adobe Campaign, bem como as opções e configurações disponíveis. O Adobe Campaign permite disponibilizar essa pesquisa aos usuários e coletar e arquivar respostas no banco de dados.

Os formulários web são acessados por meio do nó **[!UICONTROL Resources > Online > Web applications]** da árvore. Para criar uma pesquisa, clique no botão **[!UICONTROL New]** acima da lista de aplicativos ou clique com o botão direito do mouse na lista e escolha **[!UICONTROL New]**.

Selecione o modelo de pesquisa (**[!UICONTROL newSurvey]** por padrão).

![Caixa de diálogo Novo aplicativo Web com a lista de modelos aberta para escolher uma pesquisa ou um modelo de formulário Web.](assets/s_ncs_admin_survey_select_template.png)

As páginas do formulário são criadas usando um editor especial que permite definir e configurar campos de entrada (texto), campos de seleção (listas, caixas de seleção etc.) e elementos estáticos (imagens, conteúdo do HTML etc.). Elas podem ser coletadas em &quot;containers&quot; e dispostas de acordo com os requisitos. [Saiba mais](#adding-questions).

>[!NOTE]
>
>Para obter mais informações sobre como definir conteúdo e criar layouts de tela para um formulário Web, consulte [este documento](../web/about-web-forms.md).

## Adicionar campos {#adding-fields}

Os campos em um formulário permitem aos usuários inserir informações e selecionar opções. Para cada página no formulário, eles são criados por meio do primeiro botão na barra de ferramentas através do menu **[!UICONTROL Add using the assistant]**.

![O assistente de criação de campos foi aberto em Adicionar usando o assistente, com quatro opções de campo de Responder uma pergunta a Importar.](assets/s_ncs_admin_survey_add_field_menu.png)

>[!NOTE]
>
>Você também pode usar um clique com o botão direito do mouse e inserir uma zona de entrada. Por padrão, a zona é inserida no final da árvore selecionada. Use as setas na barra de ferramentas para movê-la.

### Tipos de campos {#types-of-fields}

Ao adicionar um campo a uma pesquisa, você precisa selecionar seu tipo. As seguintes opções estão disponíveis:

1. **[!UICONTROL Answer a question]**: essa opção permite declarar um novo campo (conhecido como &quot;campo arquivado&quot;) para armazenar respostas. Nesse caso, todos os valores coletados são salvos, até mesmo quando um participante preenche um formulário mais de uma vez. Este modo de armazenamento está disponível somente em **Pesquisas**. [Saiba mais](managing-answers.md#storing-collected-answers).
1. **[!UICONTROL Edit a recipient]**: essa opção permite selecionar um campo no banco de dados. Nesse caso, as respostas do usuário serão armazenadas nesse campo. Para cada participante, somente o último valor salvo é mantido e adicionado aos dados do perfil.
1. **[!UICONTROL Add a variable]**: essa opção permite criar uma configuração para que as informações não sejam armazenadas no banco de dados. As variáveis locais podem ser declaradas como upstream. Você também pode adicioná-las diretamente ao criar o campo.
1. **[!UICONTROL Import an existing question]**: essa opção permite importar perguntas existentes criadas em outras pesquisas.

   >[!NOTE]
   >
   >Os modos de armazenamento e as importações de campo são detalhados em [Armazenar respostas coletadas](managing-answers.md#storing-collected-answers).

A natureza do campo a ser adicionado (lista suspensa, campo de texto, caixas de seleção etc.) adapta-se ao modo de armazenamento selecionado. É possível alterá-lo por meio do campo **[!UICONTROL Type]** da guia **[!UICONTROL General]**, mas mantenha a consistência com o tipo de dados.

![Guia Geral do editor de páginas com a lista Tipo aberta, mostrando Multiple choice, caixa de combinação e outros tipos de campo.](assets/s_ncs_admin_survey_change_type.png)

Os vários tipos de campos disponíveis são detalhados em [Introdução aos formulários web](../web/about-web-forms.md).

## Elementos específicos da pesquisa {#survey-specific-elements}

As pesquisas online são baseadas nos recursos de aplicativos Web. Os recursos específicos da pesquisa são detalhados abaixo.

### Múltipla escolha {#multiple-choice}

Para controles do tipo **[!UICONTROL Multiple choice]**, é possível definir um número mínimo e máximo de seleções. Por exemplo, essa opção permite forçar a seleção de pelo menos **2** valores e no máximo **4** valores das opções disponíveis:

![Página de pesquisa Selecione seus interesses com caixas de seleção, três a quatro opções selecionadas.](assets/s_ncs_admin_survey_multichoice_ex1.png)

Se o número de seleções for muito grande ou muito pequeno, a mensagem apropriada será exibida.

![Página de pesquisa de interesses mostrando a mensagem de erro. Não escolha mais de quatro interesses.](assets/s_ncs_admin_survey_multichoice_ex2.png)

>[!NOTE]
>
>Nesse caso, as opções são selecionadas usando caixas de seleção. Quando apenas uma opção é possível, os botões de opção são usados.

A configuração correspondente é a seguinte:

![Campo de múltipla escolha definido para permitir várias seleções, com 2 seleções necessárias e 4 permitidas.](assets/s_ncs_admin_survey_multichoice_ex3.png)

Além disso, o local de armazenamento para esse campo de entrada deve ser de **[!UICONTROL Multiple values]** do tipo **archived field**:

![Criar nova caixa de diálogo de campo arquivado com a opção Valores múltiplos marcada para o campo Interesses.](assets/s_ncs_admin_survey_multiple_values_field.png)

>[!CAUTION]
>
>* Essa funcionalidade só está disponível para formulários do tipo **Pesquisa**.
>* Essa opção não é compatível com a exibição de pergunta aleatória. [Saiba mais](#adding-questions).

### Adicionar perguntas {#adding-questions}

Há dois tipos de containers: padrão e pergunta. Os containers padrão são usados para configurar o layout da página e a exibição condicional em uma página. [Saiba mais](../web/about-web-forms.md).

Use um container **Pergunta** para adicionar uma pergunta à página e inserir as respostas possíveis abaixo na hierarquia. As respostas do usuário às perguntas colocadas nesse tipo de container podem ser analisadas em relatórios.

>[!CAUTION]
>
>Nunca insira um container **Pergunta** abaixo de outro container **Pergunta** na hierarquia.

![Guia Geral do contêiner de perguntas com a opção Inserir o título no formato HTML marcada e o editor do HTML exibido.](assets/s_ncs_admin_question_label.png)

O rótulo da pergunta é inserido no campo de rótulo. Nesse caso, o estilo da folha de estilos do formulário será aplicado. Selecione a opção **[!UICONTROL Enter the title in HTML format]** para personalizar. Isso dará acesso ao editor de HTML.

>[!NOTE]
>
>Consulte [este documento](../web/about-web-forms.md) para obter informações sobre como usar o editor de HTML.

Por exemplo:

![Árvore de páginas com contêineres Pergunta para contratos e formato de email e as configurações da guia Geral da página.](assets/s_ncs_admin_survey_containers_qu_arbo.png)

No exemplo acima, a renderização será a seguinte:

![Página de pesquisa renderizada com campos, uma lista suspensa de formato de email e uma pergunta de caixa de seleção de contratos.](assets/s_ncs_admin_survey_containers_qu_ex.png)

>[!NOTE]
>
>Todas as perguntas têm um container do tipo **Pergunta**.

Você pode habilitar o desenho aleatório de perguntas pelo Adobe Campaign. É possível especificar o número de perguntas a serem exibidas na página, no campo localizado na parte inferior da janela de configuração.

![Guia Geral de Página com Exibição verificada aleatoriamente e o número de perguntas a serem exibidas definido como 1.](assets/s_ncs_admin_survey_containers_qu_display.png)

A renderização terá esta aparência:

![Página renderizada mostrando apenas duas perguntas selecionadas aleatoriamente, Pergunta 2 e Pergunta 3, com o botão Avançar.](assets/s_ncs_admin_survey_containers_qu_display_rendering.png)

Quando a página é atualizada, as perguntas exibidas não são as mesmas.

>[!CAUTION]
>
>Ao exibir uma pergunta aleatória (opção **[!UICONTROL Display randomly]** marcada na página), não use perguntas de múltipla escolha para as quais uma ou mais seleções são obrigatórias.
