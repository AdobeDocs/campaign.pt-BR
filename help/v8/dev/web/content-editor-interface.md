---
product: campaign
title: Interface do editor de conteúdo
description: Interface do editor de conteúdo
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: cb76f3dc-7f3a-49de-89cb-c106865ecb17
TQID: 'https://experienceleague.adobe.com/azxivK9YlO8E7jQzYWJX-8BechsrZiY51DNy2q6n8bw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '691'
ht-degree: 74%
---
# Interface do editor de conteúdo{#content-editor-interface}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como usar a janela de edição, as opções globais, as opções de bloqueio e a barra de ferramentas de conteúdo para exibir, modificar e verificar o estado do conteúdo.

>[!ENDSHADEBOX]

## Janela de edição {#editing-window}

A janela de edição do DCE está dividida em três seções diferentes. Elas permitem visualizar, modificar e verificar o status do conteúdo.

![Janela de edição do DCE com três seções numeradas: mensagem de status, área de conteúdo e painel de opções direito](assets/dce_decoupe_window_nb.png)

1. A seção **superior** é uma área de exibição para mensagens do usuário. Essas mensagens indicam o status da aplicação web ou o delivery que está sendo criado, bem como avisos e mensagens de erro relacionadas ao conteúdo. Para obter mais informações, consulte [Status de conteúdo HTML](content-editing-best-practices.md#html-content-statuses).
1. A seção à **esquerda** da janela é a área para edição de conteúdo. Nesta área, o usuário pode interagir diretamente com o conteúdo usando a barra de ferramentas pop-up: inserir um link em uma imagem, alterar a fonte, excluir um campo etc. Para mais informações sobre isso, consulte [Edição de formulários](editing-content.md#editing-forms).
1. A seção à **direita** da janela é a área do painel de controle. Esta área reúne as diferentes opções do editor, especialmente aquelas relacionadas à configuração do cabeçalho da página e às opções gerais de um bloco: adicionar uma borda, vincular um campo do banco de dados a um campo de entrada, acessar as propriedades da página da web etc. Para mais informações sobre o assunto, consulte as seções [Opções globais](#global-options) e [Edição de conteúdo](editing-content.md).

## Opções globais {#global-options}

A seção superior direita do editor permite que você acesse opções globais que possibilitam controlar o conteúdo que está sendo criado no momento.

![Parte superior direita do editor com quatro ícones de opção global acima do painel de opções de bloco](assets/dce_global_options.png)

Ela tem quatro ícones:

![Ícones de opção globais: Exibir / Ocultar blocos, Escolher outro conteúdo, Salvar como modelo e Propriedades da página](assets/dce_icons_sidebar.png)

* O ícone **Display/Hide blocks** permite exibir quadros azuis ao redor dos blocos de conteúdo (correspondentes à tag HTML `<div>`).

* O ícone **Escolher outro conteúdo** permite que o usuário carregue o novo conteúdo de um modelo (modelo existente ou modelo pronto para uso).

  ![Escolha uma caixa de diálogo de conteúdo com De um arquivo e modelos disponíveis, como Contato e Clickthrough](assets/dce_popup_templatechoice.png)

  >[!CAUTION]
  >
  >O conteúdo selecionado substitui o conteúdo atual.

* O ícone **Salvar como modelo** permite salvar o conteúdo atual como modelo. Você deve inserir o rótulo e o nome interno do modelo. Os modelos são armazenados no nó **[!UICONTROL Resources > Templates > Content templates]**.

  ![Caixa de diálogo Salvar como modelo com os campos Rótulo, Nome interno e Pasta](assets/dce_popup_savetemplate.png)

  Depois de salvo, o modelo está disponível e pode ser selecionado ao criar o novo conteúdo.

  ![Guia Conteúdo do HTML de entrega de email com o modelo Música e Artes salvo, disponível entre os modelos de conteúdo](assets/dce_create_fromtemplate.png)

* O ícone **Propriedades da página** permite selecionar informações de conteúdo na parte superior da página HTML.

  ![Propriedades da caixa de diálogo da página com os campos Título, Palavras-chave e Descrição do cabeçalho da página do HTML](assets/dce_popup_headerhtml.png)

  >[!NOTE]
  >
  >Essas informações correspondem à **`<title>`** e **`<meta>`** às tags HTML na página.
  >
  >As palavras-chave devem ser separadas por vírgulas.

## Opções de bloco {#block-options}

A seção à direita do editor agrupa as principais opções que permitem que você atue de acordo com o conteúdo. Para exibir essas opções, você deve selecionar um bloco: a natureza dessas opções depende do bloco selecionado.

![Seção direita do editor com as opções de Bloco: Condição de visibilidade, Bordas e Cor de fundo](assets/dce_right_section.png)

É possível:

* Determine a exibição de um ou vários blocos, consulte [Definição de uma condição de visibilidade](editing-content.md#defining-a-visibility-condition),
* Defina as bordas e os quadros, consulte [Adição de uma borda e um plano de fundo](editing-content.md#adding-a-border-and-background),
* Defina os atributos da imagem (tamanho, legenda), consulte [Edição de propriedades da imagem](editing-content.md#editing-image-properties),
* Vincule o banco de dados a um elemento de formulário (zona de entrada, caixa de seleção); consulte [Alteração das propriedades dos dados de um formulário](editing-content.md#changing-the-data-properties-for-a-form),
* Torne uma parte de um formulário obrigatória, consulte [Alteração das propriedades dos dados de um formulário](editing-content.md#changing-the-data-properties-for-a-form),
* Defina uma ação para um botão, consulte [Adição de uma ação a um botão](editing-content.md#adding-an-action-to-a-button).

## Barra de ferramentas Conteúdo {#content-toolbar}

A barra de ferramentas é um **elemento pop-up** da interface do DCE que apresenta funções diferentes de acordo com o bloco selecionado.

>[!CAUTION]
>
>Certas funções de barra de ferramentas permitem formatar o conteúdo HTML. No entanto, se a página contiver uma folha de estilos CSS, as **instruções** da folha de estilos podem provar a **prioridade** sobre as instruções especificadas com a barra de ferramentas.
