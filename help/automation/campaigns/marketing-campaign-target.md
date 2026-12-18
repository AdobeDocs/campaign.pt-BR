---
product: campaign
title: Público-alvo da campanha de marketing
description: Saiba como definir o público-alvo das campanhas de marketing
feature: Campaigns, Audiences
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 70a63632-f66d-40f2-806d-bde89303936a
TQID: 'https://experienceleague.adobe.com/vSbY229FQjQL7M44gjs3WgYbYwMkcts98tuVVhS1LEw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1882'
ht-degree: 61%
---
# Selecionar o público-alvo das campanhas {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como enviar para um grupo, criar a audiência em um fluxo de trabalho de campanha e adicionar um grupo de controle para que você possa monitorar o comportamento dos destinatários após a entrega da mensagem.

>[!ENDSHADEBOX]

Em uma campanha de marketing, para cada entrega, é possível definir:

* O público-alvo. Você pode enviar mensagens para uma [lista de destinatários](#send-to-a-group) ou criar um [público-alvo em um fluxo de trabalho](#build-the-main-target-in-a-workflow)
* Um grupo de controle. Você pode [adicionar um grupo de controle](#add-a-control-group) para monitorar o comportamento dos destinatários após a entrega da mensagem
* Seed addresses - saiba mais em [Criar perfis de teste no Campaign](../../v8/audiences/test-profiles.md).

Algumas dessas informações podem ser herdadas do [modelo de campanha](marketing-campaign-templates.md#campaign-templates).

<!--
To build the delivery target, you can define filtering criteria for the recipients in the database. This recipient selection mode is presented in [this section](../../delivery/using/steps-defining-the-target-population.md).
-->

## Enviar para um grupo{#send-to-a-group}

Você pode importar uma população para uma lista e, depois, direcionar essa lista nas entregas. Para fazer isso, siga as etapas abaixo:

1. Edite a entrega e clique no link **[!UICONTROL To]** para alterar a população direcionada.
1. Na guia **[!UICONTROL Main target]**, selecione a opção **[!UICONTROL Defined via the database]** e clique em **[!UICONTROL Add]** para selecionar os destinatários.

   ![Caixa de diálogo Selecionar destino, guia Destino principal, com Definido no banco de dados selecionado e o link Adicionar para a população de destino](assets/select-main-target.png)

1. Escolha **[!UICONTROL A list of recipients]**.

   ![Caixa de diálogo Selecionar elemento de destino, etapa Tipo de Destino, com uma lista de destinatários selecionada na lista de filtros de restrição](assets/target-a-list.png)


1. Clique em **[!UICONTROL Next]** para selecionar a lista.

   ![Caixa de diálogo Selecionar elemento de destino, etapa Elemento de destino, com uma lista selecionada na pasta Listas](assets/select-the-list.png)

   Você pode refinar o target adicionando novos critérios de filtragem.

1. Clique em **[!UICONTROL Finish]** depois que todos os critérios forem definidos e salve o público alvo principal.

## Criar o público-alvo em um fluxo de trabalho de campanha {#build-the-main-target-in-a-workflow}

O objetivo principal de uma entrega também pode ser definido no fluxo de trabalho da campanha: este ambiente gráfico permite que você crie um destino usando consultas, testes e operadores: união, desduplicação, compartilhamento etc.

>[!IMPORTANT]
>
>Você não deve adicionar mais de 28 fluxos de trabalho a uma campanha. Acima desse limite, os fluxos de trabalho adicionais não ficam visíveis na interface e podem gerar erros.

### Criar o fluxo de trabalho {#create-a-targeting-workflow}

A segmentação pode ser criada por meio de uma combinação de condições de filtragem em uma sequência gráfica em um fluxo de trabalho. Você pode criar populações e subpopulações que serão direcionadas de acordo com suas necessidades. Para exibir o editor de fluxo de trabalho, clique na guia **[!UICONTROL Targeting and workflows]** no painel de campanha.

![Painel de campanha com a guia Targeting and workflows realçada ao lado das guias Dashboard e Edit](assets/targeting-and-wf-tab.png)

A população do target é extraída do banco de dados do Adobe Campaign através de uma ou mais consultas colocadas em um fluxo de trabalho. Saiba como criar uma consulta em [esta seção](../workflow/query.md).

Você pode iniciar queries e compartilhar populações por meio de caixas como União, Intersecção, Compartilhamento, Exclusão, etc.

Selecione os objetos nas listas à esquerda do espaço de trabalho e vincule a eles para construir o target.

![Guia Direcionamento e fluxos de trabalho com um diagrama: Consulta A e B, União, Desduplicação, Enriquecimento, Divisão, Entregas](assets/campaign-wf.png)

No diagrama, vincule as queries de direcionamento e agendamento necessárias para a construção de target no diagrama. Você pode executar o direcionamento enquanto a construção está em andamento para verificar a população extraída do banco de dados.

>[!NOTE]
>
>Os exemplos e o procedimento para definir consultas estão detalhados em [esta seção](../workflow/query.md).

A seção à esquerda do editor contém uma biblioteca de objetos gráficos que representam atividades. A primeira guia contém as atividades de direcionamento e a segunda contém as atividades de controle de fluxo, que são usadas ocasionalmente para coordenar as atividades de direcionamento.

As funções de execução e formatação do fluxo de trabalho de segmentação são acessíveis pela barra de ferramentas do editor de diagrama.

![Barra de ferramentas do diagrama de fluxo de trabalho com uma seta apontando para o botão Alinhamento horizontal acima do diagrama de direcionamento](assets/wf-diagram.png)

>[!NOTE]
>
>As atividades disponíveis para criar o diagrama e todos os recursos de exibição e layout estão detalhados em [esta seção](../workflow/about-workflows.md).

Você pode criar vários fluxos de trabalho de segmentação para uma única campanha. Para adicionar um fluxo de trabalho:

1. Acesse a seção superior esquerda da área de criação do fluxo de trabalho, clique com o botão direito do mouse e clique em **[!UICONTROL Add]**. Você também pode usar o botão **[!UICONTROL New]** localizado acima dessa área.

   ![Clique com o botão direito do mouse no menu do fluxo de trabalho padrão na guia Targeting and workflows, com a opção Add realçada](assets/add-a-wf.png)

1. Selecione o modelo **[!UICONTROL New workflow]** e o nome deste fluxo de trabalho.
1. Clique em **[!UICONTROL OK]** para confirmar a criação do fluxo de trabalho e, em seguida, crie o diagrama para esse fluxo de trabalho.

### Executar o fluxo de trabalho {#execute-a-workflow}

Os fluxos de trabalho de segmentação podem ser iniciados manualmente por meio do botão **[!UICONTROL Start]** na barra de ferramentas, desde que você tenha os direitos apropriados.

O direcionamento pode ser programado para execução automática de acordo com um agendamento (scheduler) ou um evento (sinal externo, importação de arquivo, etc.).

As ações relacionadas à execução do fluxo de trabalho de direcionamento (iniciar, parar, pausar etc.) são processos **assíncronos**: o comando é salvo e entrará em vigor assim que o servidor estiver disponível para aplicá-lo.

Os ícones da barra de ferramentas permitem realizar a ação referente à execução do fluxo de trabalho de segmentação.

* Iniciar ou reiniciar

  * O ícone **[!UICONTROL Start]** permite iniciar o fluxo de trabalho de segmentação. Quando você clica nesse ícone, todas as atividades sem uma transição de entrada são ativadas (exceto saltos de ponto de extremidade).

    ![Barra de ferramentas do fluxo de trabalho com o ícone Iniciar realçado e a dica de ferramenta Iniciar exibida](assets/start.png)

    O servidor considera a solicitação, conforme mostrado pelo status: **[!UICONTROL Start as soon as possible]**.

  * Você pode reiniciar o fluxo de trabalho de segmentação por meio do ícone de barra de ferramentas apropriado. Esse comando pode ser útil se o ícone **[!UICONTROL Start]** não estiver disponível, por exemplo, quando a interrupção do fluxo de trabalho para construção do target estiver em andamento. Nesse caso, clique no ícone **[!UICONTROL Restart]** para antecipar a reinicialização. O servidor considera a solicitação, como mostra o status: **[!UICONTROL Restart requested]**.

* Parar ou pausar

  * Os ícones da barra de ferramentas permitem interromper ou pausar um fluxo de trabalho de direcionamento em andamento.

    Ao clicar em **[!UICONTROL Pause]**, as operações em andamento **[!UICONTROL are not]** são pausadas, mas nenhuma outra atividade é iniciada até a próxima reinicialização.

    ![Barra de ferramentas do fluxo de trabalho com o ícone Pausar realçado e a dica de ferramenta Pausar exibida](assets/pause.png)

    O servidor considera o comando, como mostra seu status: **[!UICONTROL Pause requested]**.

    Você também pode pausar um fluxo de trabalho de segmentação automaticamente quando a execução atinge uma atividade específica. Para fazer isso, clique com o botão direito do mouse na atividade a partir da qual o fluxo de trabalho de segmentação deve ser pausado e selecione **[!UICONTROL Enable but do not execute]**.

    ![Menu de contexto de atividade com a opção Habilitar mas não executar realçada](assets/donotexecute.png)

    Essa configuração é exibida por um ícone especial.

    ![Diagrama de Fluxo de Trabalho onde a atividade de Desduplicação mostra um ícone de pausa após Habilitar, mas não executa](assets/pause_activity.png)

    >[!NOTE]
    >
    >Essa opção é útil durante as fases avançadas de criação e teste de campanhas de direcionamento.

    Clique em **[!UICONTROL Start]** para retomar a execução.

  * Clique no ícone **[!UICONTROL Stop]** para interromper a execução em andamento.

    ![Barra de ferramentas do fluxo de trabalho com o ícone Parar realçado e sua dica de ferramenta Parar exibida](assets/stop.png)

    O servidor considera o comando, como mostra seu status: **[!UICONTROL Stop requested]**.

  Você também pode interromper um fluxo de trabalho de definição de metas automaticamente quando a execução atinge uma atividade. Para fazer isso, clique com o botão direito do mouse na atividade a partir da qual o fluxo de trabalho para construção do target será interrompido e selecione **[!UICONTROL Do not activate]**.

  ![Menu de contexto de atividade com a opção Não habilitar realçada](assets/donotactivate.png)

  Essa configuração é exibida por um ícone especial.

  ![Diagrama de Fluxo de Trabalho onde a atividade de Desduplicação mostra um ícone vermelho proibido após Não habilitar](assets/unactivation.png)


  >[!NOTE]
  >
  >Essa opção é útil durante as fases avançadas de criação e teste de campanhas de direcionamento.

* Interrupção incondicional

  No Explorer, selecione **[!UICONTROL Administration > Production > Object created automatically > Campaign workflows]** para acessar e atuar em todos os fluxos de trabalho da campanha.

  Você pode interromper o fluxo de trabalho definitivamente clicando no ícone **[!UICONTROL Actions]** e selecionando a interrupção **[!UICONTROL Unconditional]**. Esta ação encerra o fluxo de trabalho da campanha.

  ![Menu Ações de Fluxo de Trabalho com a opção de interrupção Incondicional realçada](assets/stop_unconditional.png)

  >[!CAUTION]
  >
  >A interrupção incondicional é restrita aos usuários administradores.

## Adicionar um grupo de controle {#add-a-control-group}

Um grupo de controle é uma população que não receberá a entrega; ele é usado para rastrear o comportamento após a entrega e o impacto da campanha fazendo uma comparação com o comportamento da população do target, que recebeu a entrega.

O grupo de controle pode ser extraído do target principal e/ou vir de um grupo ou consulta específica.

>[!CAUTION]
>
>Não é possível usar grupos de controle ao carregar a população do público-alvo de um arquivo externo.

### Ativar o grupo de controle para uma campanha {#activate-the-control-group-for-a-campaign}

Você pode definir um grupo de controle no nível da campanha. Nesse caso, o grupo de controle será aplicado a cada entrega da campanha em questão.

1. Edite a campanha relacionada e clique na guia **[!UICONTROL Edit]**.
1. Clique em **[!UICONTROL Advanced campaign parameters...]**.

   ![Configurações avançadas, guia Controlar população, com Habilitar e editar configuração de grupo de controle selecionada e Editar link](assets/enable-control-group.png)

1. Selecione a opção **[!UICONTROL Enable and edit control group configuration]**.
1. Clique em **[!UICONTROL Edit...]** para configurar o grupo de controle.

   ![Caixa de diálogo de população de controle, Tipo de etapa de limite, com amostragem aleatória selecionada e a lista Grupo de controle de população extra](assets/edit-control-group.png)

O procedimento completo está detalhado em [Extrair o grupo de controle do destino principal](#extract-the-control-group-from-the-main-target). Saiba mais sobre grupos de controle em [Use uma nova população como grupo de controle](#add-a-population).

### Ativar o grupo de controle para uma entrega {#activate-the-control-group-for-a-delivery}

Você pode definir um grupo de controle no nível da entrega, nesse caso, o grupo de controle será aplicado a cada entrega da campanha relacionada.

Por padrão, a configuração do grupo de controle definida no nível da campanha se aplica a cada entrega dessa campanha. Entretanto, você pode adaptar o grupo de controle de uma entrega individual.

>[!NOTE]
>
>Se você tiver definido um grupo de controle para uma campanha e também configurá-lo para uma entrega vinculada a essa campanha, somente o grupo de controle definido para a entrega será aplicado.

1. Edite a entrega relacionada e clique no link **[!UICONTROL To]**.
1. Clique na guia **[!UICONTROL Control group]** e selecione **[!UICONTROL Enable and edit control group configuration]**.

   ![Caixa de diálogo de destino do Select, guia Grupo de controle, com Habilitar e editar configuração de grupo de controle selecionada e o link Editar](assets/enable-control-group-for-a-delivery.png)

1. Clique em **[!UICONTROL Edit...]** para configurar o grupo de controle.

O procedimento completo está detalhado em [Extrair o grupo de controle do destino principal](#extract-the-control-group-from-the-main-target).

### Usar uma nova população como grupo de controle {#add-a-population}

Você pode usar uma população específica para o grupo de controle. Nesse caso, selecione a lista a ser usada como um grupo de controle no campo relacionado.

Essa população pode vir de uma lista de recipients ou você pode defini-la por meio de uma query específica.

![Caixa de diálogo Controlar população com a seção População extra destacada: Lista de grupos de controle e condição dinâmica](assets/new-population-as-control-group.png)

>[!NOTE]
>
>O editor de consultas do Adobe Campaign é apresentado em [Trabalhar com o editor de consultas](../../v8/start/query-editor.md).

### Extração do grupo de controle do target principal {#extract-the-control-group-from-the-main-target}

Você também pode extrair recipients do target principal do delivery. Nesse caso, os destinatários serão retirados do target das ações de entrega afetadas por essa configuração. Essa extração pode ser aleatória ou pode ser resultado da classificação de destinatários.

![Caixa de diálogo Controlar população com Manter apenas os primeiros registros após a classificação selecionada na seção de extração de Destino](assets/extract-control-group-from-target.png)

Para extrair um grupo de controle, habilite o grupo de controle para a campanha ou entrega e selecione uma das seguintes opções: **[!UICONTROL Activate random sampling]** ou **[!UICONTROL Keep only the first records after sorting]**.

* Use a opção **[!UICONTROL Activate random sampling]** para aplicar amostragem aleatória aos recipients na população principal. Se você definir o limite como 100, o grupo de controle será constituído de 100 destinatários selecionados aleatoriamente da população direcionada. A amostragem aleatória depende do mecanismo de banco de dados.
* Use a opção **[!UICONTROL Keep only the first records after sorting]** para definir uma limitação baseada em uma ou mais ordens de classificação. Se você selecionar o campo **[!UICONTROL Age]** como um critério de classificação e, em seguida, definir 100 como limite, o grupo de controle será constituído dos 100 destinatários mais jovens. Por exemplo, pode ser interessante definir um grupo de controle que inclua destinatários que façam poucas compras ou destinatários que façam compras frequentes e comparar seu comportamento com os destinatários contatados.

Clique em **[!UICONTROL Next]** para definir a ordem de classificação (se necessário) e selecione o modo de limitação do destinatário.

![Controlar população Limita a etapa com o Tamanho como uma porcentagem definida como 5,00, além das opções de Tamanho fixo e Por agrupamento de dados](assets/limit-control-group.png)

Esta configuração é equivalente a uma atividade **[!UICONTROL Split]** no fluxo de trabalho, que permite dividir o público alvo em subconjuntos. O grupo de controle é um desses subconjuntos.


### Tutorial em vídeo {#create-email-video}

Este vídeo explica como adicionar um grupo de controle a uma campanha.

>[!VIDEO](https://video.tv.adobe.com/v/3446923?captions=por_br&quality=12)

Vídeos explicativos extras sobre o Campaign estão disponíveis [aqui](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=pt-BR){target="_blank"}.
