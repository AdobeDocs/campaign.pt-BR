---
product: campaign
title: Definir propriedades de formulários web
description: Definir propriedades de formulários web
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 37aaaa03-0656-4a9b-bcae-74de33e3737b
TQID: 'https://experienceleague.adobe.com/noM8sS3EYxAkGQdb3nLaXLIIXZ-jIKvD56BCz-pNhj0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1743'
ht-degree: 76%
---
# Definição das propriedades dos formulários web{#defining-web-forms-properties}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como definir o armazenamento de dados de formulário, uma página de erro, renderização, controle de acesso e parâmetros de URL para poder configurar e personalizar totalmente os formulários web para atender aos seus requisitos.

>[!ENDSHADEBOX]

Você pode configurar e personalizar totalmente os formulários web para atender aos seus requisitos. Os parâmetros devem ser inseridos na janela de propriedades.

A janela de propriedades é acessível por meio do botão **[!UICONTROL Properties]** na barra de ferramentas do formulário web. Essa janela permite que você acesse um intervalo de configurações específicas ao formulário web. Algumas configurações podem resultar da configuração do modelo.

![Editor de aplicativo web com o botão Propriedades, que abre a janela de propriedades do formulário, realçada na barra de ferramentas](assets/s_ncs_admin_survey_properties_general.png)

## Propriedades gerais do formulário {#overall-form-properties}

Na guia **[!UICONTROL General]** da janela de propriedades, você pode modificar o **Label** do formulário. É extremamente recomendável não alterar o **nome Interno**.

![Guia Geral da janela Propriedades do formulário com Rótulo, Nome interno, Natureza, Status, Data inicial e final, Controle de acesso](assets/s_ncs_admin_survey_properties_general_tab.png)

O modelo de formulário é escolhido durante a criação do formulário. Ele não pode ser alterado posteriormente. Para obter mais informações sobre como criar e gerenciar modelos de formulário, consulte [Uso de um modelo de formulário web](using-a-web-form-template.md).

## Armazenamento de dados do formulário {#form-data-storage}

Por padrão, os campos de formulários Web são armazenados na tabela de destinatários. Você pode alterar a tabela usada selecionando uma nova tabela no campo **[!UICONTROL Document type]**. O ícone **[!UICONTROL Zoom]** permite visualizar o conteúdo da tabela selecionada.

Por padrão, as respostas são armazenadas na tabela **Formulário de resposta de um destinatário**.

## Configuração de uma página de erro {#setting-up-an-error-page}

Você pode configurar uma página de erro: essa página será exibida caso ocorra erros durante a execução do formulário.

A página de erro é definida na guia correspondente da janela de propriedades do formulário.

Por padrão, ela exibe as seguintes informações:

![Página do navegador mostrando a mensagem de erro padrão: ocorreu um erro. Se o problema persistir, contate o administrador](assets/s_ncs_admin_survey_default_error_page.png)

O conteúdo das strings exibidas é definido na guia **[!UICONTROL Error page]** da janela de propriedades. A guia **[!UICONTROL HTML]** exibe a renderização e a guia **[!UICONTROL Texts]** permite modificar as strings de texto e adicionar texto se necessário:

![Guia Página de erro de Propriedades, com a guia Textos listando as cadeias de caracteres linha1 e linha2 da mensagem de erro](assets/s_ncs_admin_survey_error_page.png)

## Localização do formulário {#form-localization}

A guia **[!UICONTROL Localization]** permite selecionar os idiomas de design e exibição para o formulário web.

Consulte [Tradução de um formulário Web](translating-a-web-form.md).

## Navegação e renderização de formulários {#form-browsing-and-rendering}

A guia **[!UICONTROL Rendering]** permite definir o tipo de navegação entre páginas do formulário web e o modelo de renderização usado.

Você pode escolher navegar por meio de links ou botões.

![Opções de navegação: um botão Avançar e um link Avançar, as duas maneiras de se mover entre páginas de formulário](assets/s_ncs_admin_survey_wz_02_navig_type.png)

Os botões são os elementos de navegação por padrão. Eles permitem executar as seguintes ações:

* Aprove a página atual e exiba a próxima página clicando em **[!UICONTROL Next]**. Esse botão é exibido em todas as páginas, exceto o último.
* Exiba a página anterior clicando em **[!UICONTROL Previous]**. Esse botão é exibido em todas as páginas, exceto o primeiro.
* Salve as respostas do formulário clicando no botão **[!UICONTROL Approve]**. Esse botão só é exibido na última página.

Esses elementos são exibidos na parte inferior de cada página. Suas posições podem ser alteradas. Para fazer isso, você deve modificar a folha de estilos.

>[!NOTE]
>
>É possível ocultar o botão **[!UICONTROL Previous]** em algumas páginas. Para fazer isso, vá para a página relacionada e marque a opção **[!UICONTROL Disallow returning to the previous page]**. Essa opção é acessível quando a raiz da árvore de página é selecionada.

O campo **[!UICONTROL Template]** da guia **[!UICONTROL Rendering]** permite selecionar um tema entre os disponíveis.

Os temas são salvos no nó **[!UICONTROL Administration>Configuration>Form rendering]** da árvore. Consulte [Seleção do modelo de renderização do formulário](form-rendering.md#selecting-the-form-rendering-template)

Uma renderização de amostra é exibida na parte inferior da janela de propriedades. O ícone **[!UICONTROL Edit link]** permite visualizar a configuração do tema selecionado.

![Guia Renderização de Propriedades com botões Usar ou Usar links, Posição do rótulo e pré-visualização de Modelo com o ícone Editar link](assets/s_ncs_admin_survey_properties_render.png)

## Logotipo no formulário {#logo-in-the-form}

Você pode alterar o logotipo usado no formulário para seu próprio logotipo.

Na guia **[!UICONTROL Rendering]** dentro do **[!UICONTROL Properties]** do seu aplicativo Web, clique no ícone de vidro do seu modelo:

![Guia Renderização de Propriedades com o ícone de lupa ao lado do campo Modelo realçado para abrir o modelo](assets/logo_glass.png)

Na nova janela, clique no link **[!UICONTROL Page layout]**:

![Janela de modelo de geração de formulário com o link de layout de Página realçado](assets/logo_pagelayout.png)

É possível alterar o caminho da imagem do logotipo aqui:

![Janela de layout de página com o campo Imagem sob Logotipo realçado, mantendo o caminho da imagem do logotipo](assets/logo_path.png)

As imagens disponíveis estão em **[!UICONTROL Administration]** > **[!UICONTROL Configuration]** > **[!UICONTROL Images]**. É possível adicionar seu logotipo aqui.

Essas imagens são colocadas no diretório de back-end da instância *datakit\nms\fra\img\activities* ou *datakit\nms\eng\img\activities* (eng ou fra, dependendo do idioma da instância).

Para ter uma nova imagem disponível nesse diretório (e em Imagens), entre em contato com o suporte da Adobe para fazer alterações nos diretórios de back-end.

Para instâncias locais, você mesmo pode adicionar imagens ao datakit.

A imagem enviada não precisa estar visível no cliente do Campaign. O caminho correto é suficiente para ser usado como um novo logotipo.

## Textos no formulário {#texts-in-the-form}

A guia **[!UICONTROL Page]** permite definir o conteúdo do cabeçalho e rodapé do formulário. Consulte [Definição de cabeçalhos e rodapés](form-rendering.md#defining-headers-and-footers)

Também permite gerenciar traduções. Consulte [Tradução de um formulário web](translating-a-web-form.md).

## Acessibilidade do formulário {#accessibility-of-the-form}

Um formulário web é acessível aos usuários se ele estiver **[!UICONTROL Online]** e se a data atual estiver dentro de seu período de validade. O status do formulário é modificado durante o estágio de publicação (consulte [Publicação de um formulário](publishing-a-web-form.md#publishing-a-form)). O status é exibido na seção **Project** da guia **[!UICONTROL General]** da janela de propriedades.

O período de validade é executado da data **[!UICONTROL Start]** para a data **[!UICONTROL End date]**. Se nenhuma data for especificada nesses campos, o formulário terá validade permanente.

![Guia Geral de Propriedades com o calendário de Data final aberto para selecionar a data em que o formulário deixa de ser válido](assets/s_ncs_admin_survey_properties_date.png)

>[!NOTE]
>
>Se o formulário estiver fechado e, portanto, seu período de validade não tiver sido atingido ou expirado, ou se ele tiver sido fechado pelo operador do Adobe Campaign, uma mensagem será exibida quando o usuário tentar acessá-lo. É possível personalizar esta mensagem ao clicar em **[!UICONTROL Personalize the message displayed if the form is closed...]**.

## Controle de acesso ao formulário {#form-access-control}

Por padrão, o acesso aos formulários web é realizado no modo anônimo: todos os operadores que acessam o formulário recebem os direitos de operador do WebApp.

Você pode habilitar o controle de acesso para a exibição do formulário, por exemplo, ao entregar um formulário em um site da Intranet para autenticar usuários. Para fazer isso, exiba a janela **[!UICONTROL Properties]** do formulário relacionado e clique na opção **[!UICONTROL Enable access control]**, conforme mostrado abaixo:

![Guia Geral de Propriedades com a opção Habilitar controle de acesso selecionada no Controle de acesso](assets/s_ncs_admin_survey_access_ctrl.png)

Quando a página for acessada, o seguinte formulário de autenticação será exibido:

![Formulário de autenticação com campos de Logon e Senha e um botão de Logon, exibido quando o controle de acesso está habilitado](assets/s_ncs_admin_survey_access_login.png)

O login e a senha são aqueles usados pelos operadores do Adobe Campaign. Para obter mais informações, consulte [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign-classic/using/getting-started/permissions/access-management){target="_blank"}.

A opção **[!UICONTROL Use a specific account]** permite limitar a permissão de leitura ou gravação do operador que acessa o formulário. Use a caixa suspensa para selecionar um operador ou grupo de operadores que estará encarregado de conceder essas permissões.

![Use uma opção de conta específica selecionada, com os operadores da lista suspensa Operador para escolher](assets/s_ncs_admin_survey_access_op_select.png)

## Parâmetros de URL do formulário {#form-url-parameters}

É possível incluir parâmetros adicionais na URL de um formulário para personalizar seu conteúdo e inicializar um contexto (idioma, ID do destinatário criptografada, empresa, fórmula calculada armazenada em uma variável, etc.). Isso permite que você dê acesso a um formulário por meio de várias URLs diferentes e personalize o conteúdo da página com base no valor do(s) parâmetro(s) indicado(s) na URL.

Por padrão, o Adobe Campaign oferece parâmetros para pré-visualizar o formulário e verificar erros. Você pode criar novas configurações vinculadas ao formulário, que pode usar os valores de um campo no banco de dados ou de uma variável local.

## Parâmetros padrão {#standard-parameters}

Os seguintes parâmetros estão disponíveis por padrão:

* **id** para indicar o identificador criptografado.
* **lang** para alterar o idioma de exibição.
* **origin** para especificar a origem do entrevistado.
* **_uuid** permite a exibição de formulário antes da publicação e do rastreamento de erros. Esse parâmetro é para uso interno (criação e depuração): quando você acessa o formulário web por meio dessa URL, os registros criados não são levados em consideração no rastreamento (relatórios). A origem é forçada ao valor **[!UICONTROL Adobe Campaign]**.

  Ele é usado com os parâmetros **_preview** e/ou **_debug**:

  **_preview** para exibir a última versão salva. Esse parâmetro deve ser usado somente na fase de teste.

  **_debug** para exibir o rastreamento da entrada de dados ou calculada nas páginas do formulário. Isso é usado para obter mais informações sobre erros, incluindo uma vez que o formulário foi publicado.

  >[!CAUTION]
  >
  >Quando o formulário é exibido por meio de um URL com o parâmetro **_uuid** , o valor do parâmetro **[!UICONTROL origin]** é forçado ao **Adobe Campaign**.

## Adição de parâmetros {#adding-parameters}

Os parâmetros podem ser adicionados através da guia **[!UICONTROL Parameters...]** na janela Propriedades do formulário. Eles podem ser obrigatórios, conforme mostrado abaixo:

![Guia Parâmetros listando a empresa, o gênero e o status, com a opção de parâmetro Obrigatório marcada para o status](assets/s_ncs_admin_survey_properties_param.png)

Você deve especificar um local de armazenamento a partir do qual o valor do parâmetro será recuperado. Para fazer isso, selecione uma das opções de armazenamento e clique na guia **[!UICONTROL Storage]** para selecionar o campo ou a variável correspondente. As opções de armazenamento são detalhadas nos [Response storage fields](web-forms-answers.md#response-storage-fields).

O status do entrevistado (0, 1 ou qualquer outro valor) pode então ser adicionado ao URL para acessar o formulário. Essas informações podem ser reutilizadas nas páginas do formulário ou em uma caixa de teste. As páginas exibidas podem ser condicionadas com base no valor do contexto, conforme mostrado abaixo:

1. Home page para clientes (**status=1**):

   ![Página Inicial do Cliente do formulário, aberta com o parâmetro de URL status=1 e um campo de ID](assets/s_ncs_admin_survey_test_client.png)

1. Home page para clientes potenciais (**status=0**):

   ![Página Inicial do Prospecto do formulário, aberta com o parâmetro de URL status=0 e os campos name, email e captcha](assets/s_ncs_admin_survey_test_prospect.png)

1. Home page para outros perfis (por exemplo, **status=12**):

   ![Contate a Página Inicial do formulário, aberto com o parâmetro de URL status=12 e os campos de nome, email e mensagem](assets/s_ncs_admin_survey_test_other.png)

Para configurar este formulário, crie uma caixa de teste e coloque-a no início do diagrama, conforme mostrado abaixo:

![Diagrama de formulário onde uma caixa de teste Cliente/Prospecto/Contato se ramifica para as home pages Prospecto, Cliente e Contato](assets/s_ncs_admin_survey_test.png)

A caixa de teste permite configurar as condições de sequenciamento de página:

![Caixa de diálogo da caixa de teste com ramificações definidas pelo status, onde a variável de status é selecionada nos campos de Contexto](assets/s_ncs_admin_survey_test_box.png)
