---
product: campaign
title: Criar uma campanha local
description: Criar uma campanha local
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: b46530b5-cb81-40d7-b596-c7685359782a
TQID: https://experienceleague.adobe.com/hxeStkXhnSKoLew2gYv3nIDeoRjwgTYINF83w70aFxo
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2272'
ht-degree: 63%
---
# Criar uma campanha local{#creating-a-local-campaign}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um modelo de campanha local, criar o pacote de campanha e solicitar uma campanha para atender a uma necessidade de comunicação local usando um modelo de campanha configurado e configurado pela entidade central.

>[!ENDSHADEBOX]

Uma campanha local é uma instância criada a partir de um modelo referenciado da lista de **[!UICONTROL campaign packages]** com um **cronograma de execução específico**. Seu objetivo é atender a uma comunicação local usando um modelo de campanha que foi criado e configurado pela entidade central. Os principais estágios para a implementação de uma operação local são:

**Para a entidade central**

1. Criar um modelo de campanha local.
1. Criar um pacote de campanha a partir de um modelo.
1. Publicar um pacote de campanha
1. Aprovar pedidos

**Para a entidade local**

1. Solicitar a campanha
1. Executar campanhas

## Criar um modelo de campanha local {#creating-a-local-campaign-template}

Para criar um pacote de campanha, primeiro crie o **modelo de campanha** por meio do nó **[!UICONTROL Resources > Templates]**.

Para criar um novo modelo local, duplique o template padrão **[!UICONTROL Local campaign (opLocal)]**.

![Lista de modelos de campanha com o menu de contexto Campanha local (opLocal) e a opção Duplicar realçada](assets/mkg_dist_local_op_creation.png)

Nomeie seu modelo de campanha e preencha os campos disponíveis.

![Nova caixa de diálogo de campanha de marketing com campos Label, Nature, Operation type, Main channel, duration e description](assets/mkg_dist_local_op_creation1.png)

Na janela da campanha, clique na guia **[!UICONTROL Edit]** e clique no link **[!UICONTROL Advanced campaign parameters...]**.

![Guia Editar da campanha com o link Parâmetros de campanha avançados na seção Propriedades](assets/mkt_distr_4.png)

### Interface da Web {#web-interface}

Na guia **Marketing distribuído**, você pode escolher o tipo de interface da Web e especificar os valores e parâmetros padrões a serem inseridos quando uma entidade local enviar um pedido.

A interface da web corresponde a um formulário a ser preenchido pela entidade local ao solicitar a campanha.

Selecione o tipo de interface da web a ser aplicada às campanhas criadas a partir do modelo:

![Guia Marketing distribuído de configurações avançadas com lista de tipos de interface da Web: Predefinido, Por resumo, Por formulário, Por formulário externo](assets/mkt_distr_1.png)

Há quatro tipos de interfaces da web disponíveis:

* **[!UICONTROL By brief]**: a entidade local deve fornecer uma descrição com as configurações da campanha. Uma vez aprovado o pedido, a entidade central configura e executa a campanha como um todo.

  ![Página da Web de pedido de campanha para o por breve interface com campos de definição de metas e descrição de conteúdo e botão Validar](assets/mkt_distr_6.png)

* **[!UICONTROL By form]**: a entidade local tem acesso a um formulário web onde, dependendo do modelo usado, podem editar o conteúdo, o direcionamento, o tamanho máximo, bem como datas de criação e extração usando campos de personalização. A entidade local pode avaliar o público-alvo e pré-visualizar o conteúdo desse formulário web.

  ![Formulário web de pedido de campanha com data de contato, canal preferencial, segmento de idade, imagem, campos de mensagem e links de avaliação](assets/mkt_distr_8.png)

  O formulário oferecido é especificado em um aplicativo web que deve ser selecionado em uma lista suspensa no campo **[!UICONTROL web Interface]** no link do modelo **[!UICONTROL Advanced campaign parameters...]**. Consulte [Criar uma campanha local (por formulário)](examples.md#creating-a-local-campaign--by-form-).

  >[!NOTE]
  >
  >A aplicação web utilizada é um exemplo. É necessário criar um aplicativo web específico para poder usar um formulário.

  ![Lista suspensa de aplicativos Web da interface da Web de configurações avançadas, como personalização da ordem de campanha](assets/mkt_distr_7.png)

* **[!UICONTROL By external form]**: a entidade local tem acesso aos parâmetros da campanha em sua extranet (não Adobe Campaign). Esses parâmetros são idênticos aos de uma **campanha local (por formulário)**.
* **[!UICONTROL Pre-set]**: entidade local solicita uma campanha usando o formulário padrão, sem localizá-lo.

  ![Formulário de pedido de campanha com campos Start, End, Assigned to, Reviewer 1 e 2 e Description, e um botão Validate](assets/mkt_distr_5.png)

### Valores padrão {#default-values}


Selecione o **[!UICONTROL Default values]** a ser completado por entidades locais. Por exemplo:

* contato e datas de extração,
* características do target (segmento de idade, etc.).

![Tabela de valores padrão de configurações avançadas com os valores Canal preferencial, Data de contato e Quantidade solicitada](assets/mkg_dist_local_op_creation2.png)

Preencha os campos **[!UICONTROL Parent marketing program]** e **[!UICONTROL Charge]**.

![Configurações avançadas com os campos de programa de marketing Pai e Encargo destacados abaixo da tabela de Valores padrão](assets/mkg_dist_local_op_creation3.png)

### Aprovações {#approvals}

No link **[!UICONTROL Advanced parameters for campaign entry]**, é possível especificar o número máximo de revisores.

![Parâmetros avançados para caixa de diálogo de entrada de campanha com campos Número de revisores e Número de documentos](assets/s_advuser_mkg_dist_add_valid_op1.png)

Os revisores serão inseridos pela entidade local ao solicitar a campanha.

![Formulário de pedido de campanha com campos Start, End, Assigned to, Reviewer 1 e 2 e Description, e um botão Validate](assets/mkt_distr_5.png)

Se você não deseja nomear revisores para uma campanha, insira 0.

### Documentos {#documents}

Você pode permitir que operadores de entidades locais vinculem documentos (arquivos de texto, planilhas, imagens, descrições de campanha etc.) à campanha local ao criar o pedido. O link **[!UICONTROL Advanced parameters for campaign entry...]** permite restringir o número de documentos. Para fazer isso, basta inserir o número máximo permitido no campo **[!UICONTROL Number of documents]**.

![Campo Número de documentos definido como 2, o número máximo de documentos definido ao criar a ordem](assets/s_advuser_mkg_dist_local_docs.png)

Ao solicitar um pacote de campanha, o formulário sugere vincular quantos documentos forem indicados no campo correspondente no modelo.

![Formulário web de pedido de campanha com campos de carregamento de arquivo do Documento 1 e Documento 2, além de campos de revisor e orçamento](assets/s_advuser_mkg_dist_add_docs.png)

Para não exibir um campo para fazer upload de documento, digite **[!UICONTROL 0]** no campo **[!UICONTROL Number of documents]**.

>[!NOTE]
>
>O **[!UICONTROL Advanced parameters for campaign entry]** pode ser desativado verificando o **[!UICONTROL Do not display the page used to enter the campaign parameters]**.

![Configurações avançadas com Não exibir a página usada para inserir a opção de parâmetros de campanha marcada](assets/s_advuser_mkg_dist_disable_op_parameters.png)

### Fluxo de trabalho {#workflow}

Na guia **[!UICONTROL Targeting and workflows]**, crie o fluxo de trabalho que coleta os **[!UICONTROL Default values]** especificados nas **[!UICONTROL Advanced campaign parameters...]** e cria as entregas.

![Guia Direcionamento e fluxos de trabalho com um fluxo de trabalho padrão: query, Split, Entrega de email e Entrega por correspondência direta](assets/mkg_dist_local_op_creation4b.png)

Clique duas vezes na atividade **[!UICONTROL Query]** para configurá-la de acordo com os **[!UICONTROL Default values]** especificados.

![Atividade Query com Edit query link abrindo um filtro onde o segmento Age é igual ao segmento Age do pedido atual](assets/mkt_dist_local_campaign_localize_query.png)

### Entrega {#delivery}

Na guia **[!UICONTROL Audit]**, clique no ícone **[!UICONTROL Detail...]** para visualizar o **[!UICONTROL Scheduling]** da entrega selecionada.

![Lista de entregas da guia Auditoria com o botão Detalhe abrindo uma entrega cujo ícone Agendamento está realçado](assets/mkg_dist_local_op_creation4c.png)

O ícone **[!UICONTROL Scheduling]** permite configurar o contato da entrega e a data de execução.

![Caixa de diálogo de agendamento com a opção Agendar entrega selecionada e cálculo de Data de contato com base em campos adicionais](assets/mkg_dist_local_op_creation4d.png)

Se necessário, configure o tamanho máximo da entrega:

![Caixa de diálogo de configurações de exclusão com o campo Limitar entrega a, aberto na guia Selecionar exclusões de destino](assets/mkg_dist_local_op_creation4e.png)

Localize o HTML da sua entrega. Por exemplo, no campo **[!UICONTROL Delivery > Current order > Additional fields]**, use o campo **[!UICONTROL Age segment]** para localizar a entrega de acordo com a idade do público-alvo.

![Caixa de diálogo de seleção de campo mostrando o campo de dados adicionais do código de segmento, inserido via Mensagem e Outros](assets/mkt_dist_local_campaign_localize_html.png)

Salve seu modelo de campanha. Agora você pode usá-lo na visualização **[!UICONTROL Campaign packages]** na guia **[!UICONTROL Campaigns]** clicando no botão **[!UICONTROL Create]**.

![Exibição dos pacotes de campanha com o botão Criar, abrindo a caixa de diálogo do pacote de campanha com o modelo e a campanha de referência](assets/mkt_distr_9.png)

>[!NOTE]
>
>Os modelos de campanha e suas configurações gerais estão detalhados em [Modelos de campanha de marketing](../campaigns/marketing-campaign-templates.md).

## Criação do pacote de campanha {#creating-the-campaign-package}

Para que o modelo de campanha fique disponível para entidades locais, ele precisa ser adicionado à lista. Para fazer isso, a agência central precisa criar um novo pacote.

Siga as etapas abaixo:

1. Na seção **[!UICONTROL Navigation]** da página **Campaigns**, clique no link **[!UICONTROL Campaign packages]**.
1. Clique no botão **[!UICONTROL Create]**.

   ![Caixa de diálogo do pacote de campanha com os campos Template, Reference campaign, Label, Folder e Execution schedule](assets/mkg_dist_add_an_entry.png)

1. A seção acima da janela permite selecionar o modelo do pacote de campanha especificado [anteriormente](#creating-a-local-campaign-template) .

   Por padrão, o modelo **[!UICONTROL New local campaign package (localEmpty)]** é usado para campanhas locais.

1. Especifique o rótulo, a pasta e o cronograma de execução do pacote de campanha.

### Datas {#dates}

As datas de início e término definem o período de visibilidade da campanha na lista de pacotes de campanha.

A data de disponibilidade é a data em que a campanha fica disponível para entidades locais (para solicitar).

>[!CAUTION]
>
>Se uma entidade local não reservar a campanha antes do prazo, ela não poderá usá-la.

Essas informações são encontradas na mensagem de notificação enviada para agências locais, conforme mostrado abaixo:

![Novo email de notificação de entrada de catálogo com o link Solicitar a campanha, a programação do pacote e a data de disponibilidade da campanha](assets/s_advuser_mkg_dist_local_notif.png)

### Público-alvo {#audience}

Para uma campanha local, a entidade central pode especificar as entidades locais envolvidas marcando a opção **[!UICONTROL Limit the package to a set of local entities]**.

![Caixa de diálogo do pacote de campanha com a opção Limit the package to a set of local entities realçada](assets/s_advuser_mkg_dist_create_mutual_entry3.png)

### Configurações adicionais {#additional-settings}

Depois que o pacote é salvo, a entidade central pode editá-la na guia **[!UICONTROL Edit]**.

![Guia Editar do pacote de campanha Seção geral com link de parâmetros de Aprovação, Opções de pedido e Cronograma de execução](assets/mkg_dist_edit_kit.png)

Na guia **[!UICONTROL General]**, a entidade central pode:

* configurar o(s) revisor(es) do pacote de campanha no link **[!UICONTROL Approval parameters...]**,
* revisar o cronograma de execução,
* adicionar ou excluir entidades locais.

>[!NOTE]
>
>Por padrão, cada entidade pode solicitar uma **campanha local** apenas uma vez.
>   
>Marque a opção **[!UICONTROL Enable multiple creation]** para permitir que várias campanhas locais sejam criadas no pacote de campanha.

![Guia Editar do pacote de campanha com Habilitar criação múltipla marcada e a lista de entidades locais](assets/mkg_dist_local_op_multi_crea.png)

### Notificações {#notifications}

Quando uma campanha se torna disponível ou quando o prazo de registro é atingido, uma mensagem é enviada aos operadores do grupo de notificação local. Para obter mais informações, consulte [Entidades organizacionais](about-distributed-marketing.md#organizational-entities).

## Solicitar uma campanha {#ordering-a-campaign}

Os pacotes de campanha ficam acessíveis às entidades locais quando aprovados e quando seu período de implementação começou. As entidades locais recebem um e-mail informando que um novo pacote de campanha está disponível (assim que a data de disponibilidade é atingida).

>[!NOTE]
>
>Se algumas entidades locais foram especificadas ao criar o pacote de campanha, elas serão as únicas a receberem uma notificação. Se nenhuma entidade local tiver sido especificada, todas as entidades locais receberão uma notificação.

![Email notificando que um novo pacote está disponível, com o link Solicitar a campanha e os detalhes de agendamento do pacote](assets/mkg_dist_local_op_notification.png)

Para usar uma campanha oferecida pela entidade central, a entidade local deve solicitá-la.

Para solicitar uma campanha:

1. Clique em **[!UICONTROL Order campaign]** na mensagem de notificação ou no botão correspondente no Adobe Campaign.

   Digite sua ID e senha para solicitar a campanha. A interface é composta de um conjunto de páginas definidas em uma aplicação Web.

1. Insira as informações necessárias na primeira página (rótulo do pedido e comentário) e clique em **[!UICONTROL Next]**.

   ![Página da Web de pedido de campanha com número do pedido, entidade local, Rótulo do pedido, campos de Comentário do pedido e botão Próximo](assets/mkg_dist_subscribe_step1.png)

1. Complete os parâmetros disponíveis e aprove o pedido.

1. Uma notificação é enviada ao gerente da entidade organizacional à qual a entidade local pertence, para aprovar esse pedido.

   ![Página da Web de aprovação de pedidos com opções Aceitar e Rejeitar, campo Comentário e botão Aprovação](assets/mkg_dist_subscribe_step3.png)

1. As informações são retornadas às entidades locais e centrais. Embora entidades locais possam exibir apenas seus próprios pedidos, a entidade central pode visualizar todos os pedidos por qualquer entidade local, conforme mostrado abaixo:

   ![Guia Ordens do pacote de campanha listando quatro ordens de venda de verão com status Disponível, campanha, datas de início e término](assets/mkg_dist_subscribe_central_view.png)

   Os operadores podem exibir detalhes do pedido:

   ![Painel de pedidos aberto na lista Pedidos com status, pacote de campanha, entidade local e detalhes da campanha](assets/mkg_dist_local_op_catalog_detail_1.png)

   A guia **[!UICONTROL Edit]** contém as informações inseridas pela entidade local ao solicitar a campanha.

   ![Guia Edição de Pedido com Etiqueta, Entidade organizacional, Status e comentário inseridos pela entidade local](assets/mkg_dist_local_op_catalog_detail_1b.png)

1. O pedido deve ser aprovado pela entidade central para ser finalizado.

   ![Painel de pedidos com status de aprovação pendente e o botão Aprovar assinatura](assets/mkg_dist_local_op_catalog_detail_3.png)

   Para obter mais informações, consulte a seção [Approval process](#approval-process).

1. O operador local é, então, notificado de que a campanha está disponível: a disponibilidade da campanha pode ser encontrada na lista de pacotes de campanha na guia **Campanhas**. A campanha pode ser usada. Para obter mais informações, consulte [Como acessar campanhas](accessing-campaigns.md).

   A opção **[!UICONTROL Start targeting with order approval]** permite que a entidade local execute a campanha assim que o pedido for aprovado.

   ![Lista de pacotes de campanha na guia Campanhas com um pacote local publicado disponível para uso](assets/mkg_dist_local_op_catalog_use.png)

## Aprovar um pedido {#approving-an-order}

Para confirmar um pedido de campanha, a entidade central deve aprová-lo.

A visão geral **[!UICONTROL Campaign orders]**, acessada pela guia **Campanhas** permite visualizar o status dos pedidos da campanha e aprová-los.

>[!NOTE]
>
>As entidades locais podem fazer alterações no pedido até que ele seja aprovado.

### Processo de aprovação {#approval-process}

#### Notificação por e-mail {#email-notification}

Quando uma campanha é solicitada por uma entidade local, seus revisores são notificados por e-mail, conforme mostrado abaixo:

![Aprovação de email de pedido de campanha com link Aceitar ou rejeitar, detalhes e prazos do pedido e do pacote](assets/mkg_dist_valid_notif_email.png)

>[!NOTE]
>
>A seleção de revisores é apresentada na seção [Revisores](#reviewers). Eles podem aceitar ou rejeitar o pedido.

![Página da Web de aprovação de pedidos com Aceitar selecionado, um comentário e o botão Aprovação](assets/mkg_dist_command_valid_web.png)

#### Aprovar via console do cliente {#approving-via-the-adobe-campaign-console}

O pedido também pode ser aprovado por meio do Console do cliente, na visão geral do pedido de campanha. Para aprovar um pedido, selecione-o e clique em **[!UICONTROL Approve the order]**.

![Painel de pedidos no console com o botão Aprovar assinatura, abrindo a caixa de diálogo Aceitar ou Rejeitar aprovação](assets/mkg_dist_local_order_valid.png)

>[!NOTE]
>
>A campanha ainda pode ser editada e reconfigurada até a data de disponibilidade da campanha. As entidades locais também podem rejeitar a campanha clicando no botão **[!UICONTROL Cancel]**.

#### Criação de uma campanha {#creating-a-campaign}

Uma vez aprovado o pedido de campanha, ele pode ser configurado e executado pela entidade local.

![Lista de pacotes de campanha com status Aprovado, Rejeitado e Em edição; o link da campanha está sendo clicado](assets/mkg_dist_mutual_op_created.png)

Para obter mais informações, consulte [Como acessar campanhas](accessing-campaigns.md).

### Recusar uma aprovação {#rejecting-an-approval}

O operador encarregado da aprovação pode rejeitar um pedido ou um pacote de campanha.

![Ação na caixa de diálogo do pacote com a opção Rejeitar selecionada, um campo Comentário e o botão Aprovação](assets/mkg_dist_do_not_valid.png)

Se o revisor rejeitar um pedido, a notificação relevante será automaticamente enviada às entidades locais relacionadas: ela exibirá o comentário inserido pelo operador que rejeitou a aprovação.

As informações são exibidas na lista da página de pacotes de campanha ou na página do pedido da campanha.. Se tiverem acesso ao Console do cliente do Adobe Campaign, entidades locais serão informadas dessa rejeição.

![Lista de pacotes de campanha com o selo de status Rejeitado destacado em um pacote de campanha local](assets/mkg_dist_do_not_valid_view.png)

Eles podem exibir o comentário relacionado do pacote de campanha na guia **[!UICONTROL Edit]**.

![Guia Auditoria de pacote de campanha com diário de aprovações mostrando uma ação Rejeitada, com coluna Comentário](assets/mkg_dist_do_not_valid_tab.png)

### Revisores {#reviewers}

Toda vez que uma aprovação é necessária, os revisores são notificados por e-mail.

Para cada entidade local, os revisores são selecionados para aprovação de pedido de campanha e aprovação de campanha. Para obter mais informações sobre a seleção de revisores locais, consulte [Entidades organizacionais](about-distributed-marketing.md#organizational-entities).

>[!NOTE]
>
>Para que essa seleção seja possível, a aprovação de pedidos ainda não deve estar ativa.

### Cancelar um pedido {#canceling-an-order}

A agência central pode cancelar um pedido com o botão **[!UICONTROL Delete]**, localizado no painel de pedidos.

![Painel do pacote de campanha com o menu Actions em um pedido e a opção Delete realçada](assets/mkg_dist_local_op_cancel.png)

Isso cancela a campanha na visualização **[!UICONTROL Campaign orders]**.
