---
title: Criar públicos-alvo de perfil no Campaign
description: Saiba como criar listas e um público-alvo
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 6fbe5616-7b8b-4504-988b-2bbbfd062548
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/FOcEqR6kXaTUyLHSjaxXk2AhErFunD7JNokBzNiOJVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1026'
ht-degree: 28%
---
# Criar um público-alvo em uma lista {#create-segments}

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a criar uma lista de contatos, converter contatos filtrados em uma lista e criar uma lista com um fluxo de trabalho para criar um conjunto estático de contatos para segmentar nas ações de entrega.

>[!ENDSHADEBOX]

Use listas do Campaign para criar e organizar seus públicos.

Uma lista é um conjunto estático de contatos que pode ser direcionado em ações de entrega ou atualizado durante uma importação ou outra ação de fluxo de trabalho. Por exemplo, uma população extraída do banco de dados por meio de uma consulta pode ser armazenada como uma lista.

As listas são criadas e gerenciadas pelo link **[!UICONTROL Lists]** na guia **[!UICONTROL Profiles and targets]**. Estas listas são baseadas na tabela de perfil padrão do Adobe Campaign (nms:recipient). [Saiba mais](../dev/datamodel.md#ootb-profiles)

![Página Listas em Perfis e Destinos mostrando listas existentes e o botão Criar](assets/list-dashboard.png)

Você pode criar uma lista usando a atividade **Atualizar lista** em um fluxo de trabalho. Esta atividade armazena a população resultante em uma lista. Use-a para criar uma nova lista ou atualizar uma lista existente. Para criar listas contendo outros tipos de dados além da tabela de perfil integrada, você deve executar um workflow. Por exemplo, usando uma consulta na tabela de visitantes e atualizando a lista, é possível criar uma lista de visitantes. [Saiba mais](#create-a-list-wf).

Assista a este vídeo para saber mais sobre o Gerenciamento de listas no Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3426464?captions=por_br&quality=12)


## Criar uma lista de contatos {#create-a-list-of-contacts}

Para criar uma lista de contatos, siga as etapas abaixo:

1. Clique no botão **[!UICONTROL Create]** e selecione **[!UICONTROL New list]**.

   ![Criar menu na página Listas com a opção Nova lista](assets/new-list.png)

1. Insira as informações na guia **[!UICONTROL Edit]** da janela de criação da lista.

   ![Guia Editar da janela de criação de lista com os campos Rótulo, Nome interno, Tipo de lista, Esquema e Pasta](assets/list-details.png)

   * Insira o nome da lista no campo **[!UICONTROL Label]** e, se necessário, altere o nome interno.
   * Adicione uma descrição para esta lista.
   * É possível especificar uma data de expiração: quando essa data é atingida, a lista é removida e excluída automaticamente.


1. Na guia **[!UICONTROL Content]**, clique em **[!UICONTROL Add]** para selecionar os perfis que pertencem à lista.

   ![Adicionar destinatários à caixa de diálogo da lista com vários destinatários selecionados da pasta Conjunto de Dados](assets/add-profiles-to-a-list.png)

   Você pode criar um novo perfil e adicioná-lo à lista diretamente desta janela usando o ícone **[!UICONTROL Create]**. O perfil será adicionado ao banco de dados.

1. Clique em **[!UICONTROL Save]** para salvar a lista. Ela é então adicionada à visão geral das listas.


## Converter contatos filtrados em uma lista {#convert-data-to-a-list}

É possível selecionar perfis e adicioná-los a uma lista. Para fazer isso, siga as etapas abaixo:

1. No Campaign Explorer, selecione os perfis e clique com o botão direito do mouse.

   Esses perfis podem ser filtrados para atender a critérios específicos.

1. Selecione **[!UICONTROL Actions > Associate selection with a list...]**.

   ![Menu de ações com a opção Associar seleção a uma lista para destinatários selecionados](assets/add-selection-to-a-list.png)

1. Select uma lista existente ou crie uma nova lista e clique em **[!UICONTROL Next]**.

   ![Etapa de lista do Select do Assistente de Destinatários e Listas com uma lista selecionada e o botão Avançar](assets/select-the-list.png)

1. Clique no botão **[!UICONTROL Start]**.

   ![Grave em uma etapa de lista do assistente com a opção Recriar a lista e o botão Iniciar](assets/record-a-list.png)

Select a opção **[!UICONTROL Recreate the list]** para excluir o conteúdo existente da lista e otimizar a criação da lista (nenhuma consulta é necessária para verificar se os perfis já estão vinculados à lista).

Se você desmarcar a opção **[!UICONTROL No trace of this job is saved in the database]**, será possível selecionar (ou criar) a pasta de execução onde as informações vinculadas a esse processo serão armazenadas.

A seção superior da janela permite monitorar a execução. O botão **[!UICONTROL Stop]** permite interromper o processo. Os contatos já processados são vinculados à lista.

Quando a execução for concluída, acesse o menu **[!UICONTROL Profiles and Targets > Lists]** e selecione a lista: a guia **[!UICONTROL Content]** mostra os perfis vinculados a esta lista.


## Criar uma lista com um fluxo de trabalho  {#create-a-list-wf}

Você pode usar a atividade **[!UICONTROL List update]** para criar uma lista ou adicionar uma população a uma lista de destinatários.

No exemplo abaixo, você cria uma lista de todos os recipients entre 25 e 40.

1. Select **[!UICONTROL Profiles and targets]** e **[!UICONTROL Targeting workflows]**, em seguida, crie um novo fluxo de trabalho pelo botão **[!UICONTROL Create]**.
1. Insira um rótulo para este fluxo de trabalho, por exemplo, &quot;25-40 contatos&quot;, adicione uma descrição e clique em **[!UICONTROL Next]**.

   ![Caixa de diálogo Novo fluxo de trabalho em fluxos de trabalho de Direcionamento com o Rótulo e a Descrição preenchidos para 25-40 contatos](assets/targeting-wf-sample.png)

1. Insira uma atividade **[!UICONTROL Query]** para definir o público alvo e editar a consulta.

   ![Atividade Query com o link Edit query e a etapa Targeting and filtering dimension com condições Filtering](assets/targeting-wf-edit-query.png)

1. Defina as condições do filtro, conforme abaixo:

   ![Etapa de filtro da consulta com idade maior ou igual a 25 e menor ou igual a 40](assets/targeting-wf-age-filter.png)

   Saiba como criar uma consulta em um fluxo de trabalho em [esta seção](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=pt-BR){target="_blank"}.

1. Adicione um rótulo para esta consulta e salve as alterações.
1. Adicione uma atividade **[!UICONTROL List update]** e edite-a.

   ![Configurações de atividade de atualização de lista no fluxo de trabalho, com criação de lista e opções de pasta e o botão Ok](assets/list-update-activity.png)

1. Insira um rótulo para a atividade.
1. Selecione a opção **[!UICONTROL Create the list if necessary (Computed name)]** para mostrar que a lista é criada quando o primeiro fluxo de trabalho é executado e, em seguida, atualizada com as execuções seguintes.
1. Select uma pasta e insira um rótulo para a lista.
1. Select o **[!UICONTROL Database of the targeting dimension]** para armazenar a tabela.
1. Deixe a opção **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** marcada para excluir os recipients que não correspondem aos critérios de direcionamento e para inserir os novos na lista.
1. Deixe a opção **[!UICONTROL Create or use a list with its own table]** também marcada.
1. Deixe a opção **[!UICONTROL Generate an outbound transition]** desmarcada.
1. Clique em **[!UICONTROL Ok]** e salve o fluxo de trabalho.
1. Inicie o fluxo de trabalho.

   A lista de recipients correspondentes é então criada. Você pode acessar esta lista a partir da entrada **[!UICONTROL Lists]** da home page.

   ![Página Listas mostrando a nova lista de 25-40 contatos na parte superior, acessada a partir da entrada Listas](assets/access-new-list.png)

   Você pode tornar esse workflow recorrente adicionando um scheduler ao workflow. [Saiba mais](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/flow-control-activities/scheduler.html?lang=pt-BR){target="_blank"}.

## Remover um perfil de uma lista {#remove-a-profile-from-a-list}

Para remover um perfil de uma lista, edite a lista, selecione o perfil na guia **[!UICONTROL Content]** e clique no ícone **[!UICONTROL Delete]**.

## Excluir uma lista de perfis {#delete-a-list-of-profiles}

Para excluir uma lista, navegue até ela no Campaign Explorer, selecione-a e clique com o botão direito do mouse. Escolha **[!UICONTROL Delete]**. Uma mensagem de aviso solicita que você confirme a exclusão.

>[!NOTE]
>
>Quando você exclui uma lista, os perfis na lista não são afetados, mas os dados nesses perfis são atualizados.
