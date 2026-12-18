---
product: campaign
title: Criar campanhas de marketing
description: Saiba como criar e executar campanhas de marketing
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 43%
---
# Criar programas e campanhas{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar a hierarquia de planos e programas, criar uma campanha e usar o painel de campanha para gerenciar e orquestrar ações de marketing.

>[!ENDSHADEBOX]

Os componentes da orquestração de campanha são encontrados na guia **[!UICONTROL Campaigns]**: aqui você pode ter uma visão geral dos programas e campanhas de marketing, e seus elementos associados.

Um programa de marketing é composto por campanhas, que são compostas por deliveries, recursos etc. Todas as informações relacionadas aos deliveries, orçamentos, revisores e documentos vinculados são agrupadas na campanha.

![Página inicial das campanhas com a lista Campanhas de marketing, o botão Criar e o menu Calendário da campanha](assets/campaigns-create-from-home.png)

![Ícone Reproduzir para o vídeo sobre programas e campanhas](assets/do-not-localize/how-to-video.png) [Descubra programas e campanhas em vídeo](#video)

## Trabalhar com programas e planos{#work-with-plan-and-program}

### Criar a hierarquia de planos e programas {#create-plan-and-program}

Cada campanha faz parte de um programa que, por sua vez, pertence a um plano. Todos os planos, programas e campanhas estão disponíveis através do menu **[!UICONTROL Campaign calendar]** na guia **Campanhas**.

Antes de começar a criar suas campanhas e deliveries, configure a hierarquia de pastas para planos de marketing e programas.

1. Clique no ícone do **Explorer** na home page.
1. Clique com o botão direito na pasta em que deseja criar o plano.
1. Selecione **Add new folder > Campaign Management > Plan**.

   ![Adicionar novo menu de pasta no Explorer, com Gerenciamento de campanha > Plano selecionado](assets/create-new-plan-folder.png)

1. Renomeie o plano.
1. Clique com o botão direito do mouse no plano recém-criado e selecione **Properties...**.
1. Na guia **General** , modifique o **nome interno** para evitar duplicidades durante exportações de pacote.

   ![Caixa de diálogo de propriedades da pasta, guia Geral, com os campos Rótulo e Nome interno e o botão Salvar](assets/plan-properties.png)

1. Clique em **Save**.
1. Clique com o botão direito do mouse no plano recém-criado e selecione **Create a new &#39;Program&#39; folder**.

   ![Clique com o botão direito do mouse na pasta de planos com a opção Criar uma nova pasta &#39;Programa&#39; selecionada](assets/program-folder.png)

1. Repita as etapas acima para renomear a nova pasta do programa e seu nome interno.


### Configurar um programa {#edit-a-program}

Ao editar um programa, use as guias descritas abaixo para procurar e configurar.

* A guia **Agendar** exibe o calendário de programas de um mês, semana ou dia, dependendo da guia que você clicar no cabeçalho do calendário. Você pode criar uma campanha, um programa ou uma tarefa nesta página. [Saiba mais](#campaign-calendar)

* A guia **Editar** permite personalizar o programa: nome, datas inicial e final, orçamento, documentos vinculados etc.

  ![Guia Editar Programa com Rótulo, Nome interno, Datas de agendamento, Orçamento e Objetivos relacionados](assets/new-program-edit-tab.png)

## Trabalhar com campanhas{#work-with-campaigns}

### Criar uma campanha {#create-a-campaign}

Você pode criar uma campanha por meio da lista de campanhas. Para exibir esta exibição, selecione o menu **[!UICONTROL Campaigns]** no painel **[!UICONTROL Campaigns]** e clique em **[!UICONTROL Create]**.

O campo **[!UICONTROL Program]** permite selecionar o programa ao qual a campanha será anexada. Essas informações são obrigatórias.

![Nova caixa de diálogo de campanha de marketing com os campos Modelo, Rótulo e Programa, e o botão Ok](assets/new-campaign-settings.png)

As campanhas também podem ser criadas por meio do calendário da campanha ou do programa. [Saiba mais](#campaign-calendar)

Na janela de criação da campanha, selecione o modelo da campanha e adicione um nome e uma descrição da campanha. Você também pode especificar as datas inicial e final da campanha.

Clique em **[!UICONTROL OK]** para criar a campanha. Ele é adicionado à programação e à lista de campanhas.

Você pode editar a campanha que acabou de criar e definir seus parâmetros. Para abrir e configurar essa campanha, você pode:

1. Navegue pelo calendário da campanha, selecione a campanha que deseja exibir e clique no link **[!UICONTROL Open]**.
1. Navegue pela guia **[!UICONTROL Schedule]** do programa, selecione a campanha e a abra.
1. Navegue pela lista de campanhas e clique no nome da campanha a ser editada.

Todas essas ações direcionam você ao painel de campanha.

![Painel de campanha com o menu de Aprovação em uma oferta de entrega Aprovar conteúdo e Aprovar direcionamento](assets/campaigns-dashboard-approve.png)

Acesse as seguintes seções para saber como configurar a campanha:

* [Adicionar entregas](marketing-campaign-deliveries.md)
* [Gerenciar ativos e documentos](marketing-campaign-assets.md)
* [Criar o público-alvo](marketing-campaign-target.md)
* [Configurar o processo de aprovação](marketing-campaign-approval.md)
* [Gerenciar estoques e orçamentos](providers-stocks-and-budgets.md)


### Editar configurações da campanha {#campaign-settings}

As campanhas são criadas por meio de modelos de campanha. É possível configurar modelos reutilizáveis para os quais algumas opções estão selecionadas e outras configurações já estão salvas.

Para cada campanha, os seguintes recursos estão disponíveis:

* Documentos e recursos de referência: é possível associar documentos à campanha (resumo, relatório, imagens etc.). Todos os formatos de documento são suportados. [Saiba mais](marketing-campaign-deliveries.md).
* Definir custos: para cada campanha, o Adobe Campaign permite definir entradas de custo e estruturas de cálculo de custo que podem ser usadas ao criar a campanha de marketing. Por exemplo: custos de impressão, uso de uma agência externa, aluguel de sala etc. [Saiba mais](providers-stocks-and-budgets.md#define-cost-categories).
* Definir objetivos: é possível definir objetivos quantificáveis para uma campanha, por exemplo, número de assinantes, volume de negócios etc. Essas informações são usadas posteriormente nos relatórios de campanha.
* Gerenciar seed addresses e grupos de controle. [Saiba mais](marketing-campaign-deliveries.md).
* Gerenciar aprovações: é possível selecionar os tratamentos a serem aprovados e, se necessário, selecionar os operadores de revisão ou grupos de operadores. [Saiba mais](marketing-campaign-approval.md#review-and-approve-deliveries).

>[!NOTE]
>
>Para acessar e atualizar as configurações da campanha, navegue até o link **[!UICONTROL Advanced campaign parameters...]** na guia **[!UICONTROL Edit]**.

### Monitorar uma campanha {#monitor-a-campaign}

Para cada campanha, as tarefas, os recursos e as entregas são centralizados em um painel. Essa interface permite gerenciar e orquestrar ações de marketing.

Com o Adobe Campaign, você pode configurar processos colaborativos para a criação e aprovação das várias etapas de suas campanhas: aprovação do orçamento, destino, conteúdo etc. Esta orquestração está detalhada em [Configurar e gerenciar o processo de aprovação](marketing-campaign-approval.md).

![Painel de entrega do painel de campanha com menu de Aprovação, conteúdo e status de direcionamento](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>Os componentes disponíveis em uma campanha dependem do seu template. A configuração do modelo de campanha é apresentada em [Criar e configurar modelos de campanha](marketing-campaign-templates.md#campaign-templates).

Depois que a campanha for realizada, use o link **[!UICONTROL Reports]** para acessar os relatórios da campanha.

![Guia Relatórios do painel de campanha listando relatórios de campanha como Despesas de campanha e Resumo da entrega](assets/campaigns-reports-dashboard.png)

## Calendário da campanha {#campaign-calendar}

O calendário da campanha mostra todos os programas, planos, campanhas e deliveries.

Para editar um plano, programa, campanha ou entrega, navegue até o nome no calendário e use o link **[!UICONTROL Open]**. Ele é exibido em uma nova guia, conforme mostrado abaixo:

![Calendário da campanha com um pop-up para uma campanha mostrando o link, a programação e o status Abertos](assets/campaign-calendar.png)

Você pode filtrar as informações exibidas no calendário da campanha. Para fazer isso, clique no link **[!UICONTROL Filter]** e selecione os critérios de filtragem.

![Link de filtro do calendário da campanha expandindo as opções de filtro para campanhas, entregas, tarefas e programas](assets/campaign_planning_filter.png)

>[!NOTE]
>
>Quando você filtrar em uma data, todas as campanhas com uma data inicial posterior à data especificada e/ou com uma data final anterior à data especificada serão exibidas. As datas são selecionadas usando os calendários à direita de cada campo.

Também é possível usar o campo **[!UICONTROL Search]** para filtrar os itens exibidos.

Os ícones vinculados a cada item permitem visualizar o status: concluído, em andamento, sendo editado etc.

Para filtrar as campanhas a serem exibidas, clique no link **[!UICONTROL Filter]** e selecione o status das campanhas a serem exibidas.

![Filtro de calendário de campanha com status de listagem suspensa de Tarefas, como Editando, Iniciado e Concluído](assets/calendar-filter-options.png)

Como navegar pelo calendário, você também pode criar um programa ou uma campanha.

![Guia Agenda de Programas com a oferta de menu Adicionar Adicione um programa e Adicione uma campanha](assets/campaign-create-from-calendar.png)

Ao criar uma campanha por meio da guia **[!UICONTROL Schedule]** de um programa, a campanha é vinculada automaticamente ao programa relacionado. O campo **[!UICONTROL Program]** está oculto nesse caso.


## Usar a interface da Web {#use-the-web-interface-}

Você pode acessar as telas do Console do cliente do Adobe Campaign por meio de um navegador da Internet para exibir todas as campanhas e deliveries, bem como relatórios e informações sobre os perfis em seu banco de dados. Este acesso não habilita a criação de registros. Dependendo dos direitos do operador, você pode visualizar e/ou agir nos dados do banco de dados. Por exemplo, você pode aprovar conteúdo de campanha e direcionamento, reiniciar ou parar uma entrega etc.

1. Faça logon como de costume via https://`<your instance>:<port>/view/home`.
1. Use os menus para acessar as exibições.

   ![Lista de campanhas de marketing na interface da Web com status de campanha e o menu Ações](assets/web-access-campaigns.png)

Além de navegar entre campanhas e visualizá-las, é possível executar esses tipos de tarefas:

* Monitorar atividade em uma instância
* Participar de processos de validação como, por exemplo, aprovar ou rejeitar o conteúdo de uma entrega
* Executar outras ações rápidas como, por exemplo, pausar um fluxo de trabalho
* Acessar todos os recursos de relatório
* Participar das discussões do fórum

Esta tabela resume as ações que você pode realizar nas campanhas a partir de um navegador:

| Página  | Ação |
| --- | --- |
| Lista de campanhas, entregas, ofertas, etc. | Excluir um item da lista |
| Campanha | Cancelar uma campanha |
| Entrega | Aprovar o conteúdo e o target da entrega<br/>Enviar o conteúdo da entrega<br/>Confirmar uma entrega<br/>Pausar e parar uma entrega |
| Aplicativo web | Criar um aplicativo web<br/>Editar o conteúdo e as propriedades do aplicativo<br/>Salvar o conteúdo do aplicativo como um modelo<br/>Publicar o aplicativo |
| Oferta | Aprovar o conteúdo e a elegibilidade da oferta<br/>Desabilitar uma oferta online |
| Tarefa | Concluir uma tarefa<br/>Cancelar uma tarefa |
| Recursos de marketing | Aprovar um recurso<br/>Bloquear e desbloquear um recurso |
| Pacote de campanha | Enviar um pacote para aprovação<br/>Aprovar ou rejeitar um pacote<br/>Cancelar um pacote |
| Pedidos da campanha | Criar um pedido<br/>Aceitar ou rejeitar um pedido |
| Estoque | Excluir uma linha do estoque |
| Simulação de oferta | Iniciar e parar uma simulação |
| Fluxo de trabalho de direcionamento | Iniciar, pausar e parar um fluxo de trabalho |
| Relatórios | Salvar os dados atuais no histórico do relatório |
| Fórum | Adicionar uma discussão<br/>Responder a uma mensagem em uma discussão<br/>Seguir uma discussão e cancelar a inscrição nela |

### Gerenciar aprovações

Aprovações de um target ou conteúdo de delivery podem ser realizadas via acesso à web.

![Ação na caixa de diálogo de entrega na interface da Web com opções Aceitar e Rejeitar e um campo Comentário](assets/web-access-approval.png)

Você também pode usar o link contido nas mensagens de notificação. Para obter mais informações, consulte [Revisar e aprovar remessas](marketing-campaign-approval.md#review-and-approve-deliveries).


## Tutorial em vídeo {#video}

Este vídeo mostra como criar um plano de marketing, programas e campanhas.

>[!VIDEO](https://video.tv.adobe.com/v/3449904?captions=por_br&quality=12)
