---
product: campaign
title: Gerenciar recursos de marketing
description: Saiba como gerenciar recursos de marketing
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4d91fb7d-f846-4644-b83d-5a6a988ae297
TQID: 'https://experienceleague.adobe.com/YowEClSN-SSHkR3yXX57hKjwXY-6JUjakGlccGKS6V8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1372'
ht-degree: 37%
---
# Gerenciar recursos de marketing{#managing-marketing-resources}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como adicionar, bloquear, aprovar e publicar recursos de marketing e vinculá-los a campanhas para poder acompanhar o status e o histórico de cada recurso a qualquer momento.

>[!ENDSHADEBOX]

Use o Adobe Campaign para gerenciar e rastrear os recursos de marketing envolvidos no ciclo de vida da campanha. Esses recursos de marketing podem ser um whitepaper, um arquivo de dados, um logotipo ou qualquer outro ativo relacionado a uma campanha.

Para cada recurso de marketing gerenciado pelo Adobe Campaign, você pode acompanhar o status e o histórico a qualquer momento e visualizar a versão atual.

Por padrão, os recursos de marketing são armazenados na pasta **[!UICONTROL MRM > Marketing resources]** do explorador do Campaign.

## Adicionar um recurso de marketing {#adding-a-marketing-resource}

Para adicionar um recurso de marketing, siga as etapas abaixo:

1. Navegue até a guia **[!UICONTROL Campaigns]** e selecione **[!UICONTROL Marketing resouces]**.

1. Clique no botão **[!UICONTROL Create]**.
   ![Lista de recursos de marketing na guia Campanhas com o botão Criar realçado.](assets/add-a-mkt-resource.png)
1. Arraste e solte o arquivo na janela Marketing resource para carregá-lo no servidor do Campaign. Você também pode usar o link **[!UICONTROL Upload file to server...]**.
   ![Janela de criação de recursos de marketing com o link Carregar arquivo no servidor para adicionar o arquivo.](assets/mkt-resource-creation.png)

Quando o upload estiver concluído, o recurso será adicionado à lista de recursos disponíveis.

## Gerenciar recursos de marketing {#manage-marketing-resources}

Depois de carregado, o recurso de marketing fica disponível para todos os operadores do Adobe Campaign. Eles podem exibi-lo, fazer uma cópia para modificá-lo ou atualizar o arquivo no servidor.

![Painel de recursos de marketing com guias Dashboard, Editar e Visualizar, status, arquivo e operador atribuído.](assets/open-a-marketing-resource.png)

Use a lista suspensa **[!UICONTROL Assigned to]** na guia **[!UICONTROL Edit]** para selecionar o operador responsável pelo recurso.

![Guia Editar de um recurso de marketing com a lista suspensa Atribuído a de operadores aberta.](assets/assign-a-mkt-resource.png)

Você também pode selecionar os operadores ou grupos de operadores responsáveis pela validação e publicação de recursos. Para acessar essas opções, clique no link **[!UICONTROL Advanced parameters]**.

Esses operadores são notificados por email quando o processo de validação de recursos é iniciado.

Se nenhum revisor estiver selecionado, o recurso **[!UICONTROL cannot be]** fica sujeito a aprovação.

Use a guia **[!UICONTROL Audit]** para adicionar um leitor de prova e definir uma data de disponibilidade para o recurso. Além dessa data, ele aparecerá com o status **[!UICONTROL Late]**.

>[!NOTE]
>
>A guia **[!UICONTROL History]** contém os logs de download e de atualização do recurso. O botão **[!UICONTROL Details]** permite visualizar a versão selecionada.
>
>A guia **[!UICONTROL Audit]** permite monitorar qualquer ação realizada no recurso: aprovações, rejeições de aprovações, comentários relacionados ou publicações.

### Bloquear/desbloquear um recurso {#locking-unlocking-a-resource}

Depois de criado, os recursos estão disponíveis no painel de recursos de marketing e os operadores podem editá-los e modificá-los.

Quando um operador começa a trabalhar em um recurso, a prática recomendada é bloqueá-lo para impedir que outros operadores o modifiquem ao mesmo tempo. O recurso é então reservado: ele permanece acessível, mas não pode ser publicado ou atualizado no servidor por outro operador.

Um recurso de marketing só poderá ser bloqueado se não tiver sido aprovado.

Para bloquear um recurso, é necessário clicar no botão **[!UICONTROL Lock]** no painel de recursos.

![Painel de recursos de marketing com uma seta apontando para o botão Bloquear.](assets/lock-a-resource.png)


Quando o recurso for atualizado, clique no botão **[!UICONTROL Lock]** no painel de recursos para disponibilizar novamente para todos os operadores.

Uma mensagem especial notifica todos os operadores que tentarem acessá-lo:

![Edite a mensagem da guia informando que o arquivo está no servidor e está sendo editado por outro operador.](assets/mkt-resource-locked.png)

A guia **[!UICONTROL Tracking]** indica o nome do operador que bloqueou o recurso.

![Guia Auditoria de um recurso de marketing com o leitor de prova, a data de disponibilidade, o proprietário e a entrada de bloqueio no diário.](assets/mkt-resource-audit-tab.png)


>[!NOTE]
>
>Somente o operador que bloqueou o recurso e os operadores com direitos de Administrador estão autorizados a desbloquearem um recurso.

### Fóruns de discussão {#discussion-forums}

Para cada recurso, a guia **[!UICONTROL Forum]** permite que os participantes compartilhem informações.

![Caixa de diálogo do fórum de discussão em um recurso de marketing com Assunto, Mensagem e Operador para notificar campos.](assets/mkt-resource-forum.png)

Saiba mais na seção [Fóruns de discussão](discussion-forums.md).

### Processo de aprovação {#approval-process}

A data esperada de disponibilidade é exibida nos detalhes do recurso, se ela foi especificada na guia **[!UICONTROL Tracking]**. Depois que essa data for atingida, é possível executar o processo de aprovação usando o botão **[!UICONTROL Submit for approval]** no painel de recursos. O status do recurso é alterado para **[!UICONTROL Approval in progress]**.

Para aprovar um recurso, clique no botão **[!UICONTROL Approve the resource]** em seu painel.

![Painel de recursos de marketing com uma seta apontando para o botão Approve the resource.](assets/mkt-resouce-approve.png)

Os operadores autorizados podem aceitar ou rejeitar aprovações. Essa ação é possível: por meio da mensagem de email enviada (clicando no link da mensagem de notificação) ou pelo Console do Cliente (clicando no botão **[!UICONTROL Approve]** ).

A janela de aprovação permite inserir um comentário.

![Ação na caixa de diálogo de recursos com as opções Aceitar e Rejeitar, um campo Comentário e o botão Aprovação.](assets/mkt-resource-approval-confirmation.png)

Navegue até a guia **[!UICONTROL Tracking]** para verificar as aprovações.

>[!NOTE]
>
>Além do revisor especificado para cada recurso de marketing, os operadores com direitos de administrador e o gerente de recursos estão autorizados a aprovar um recurso de marketing.

### Publicar um recurso {#publishing-a-resource}

Quando aprovado, o recurso de marketing deve ser publicado. O processo de publicação deve estar sujeito à implementação específica de acordo com os requisitos da empresa. Isso significa que os recursos podem ser publicados em uma extranet ou em qualquer outro servidor, informações específicas podem ser enviadas para um provedor de serviços externo etc.

Para publicar um recurso, clique no botão **[!UICONTROL Publish]** na zona de edição do painel de recursos de marketing.

![Painel de recursos de marketing aprovado com uma seta apontando para o botão Publicar.](assets/mkt-resource-publish.png)

É possível também automatizar a publicação de um recurso por meio de um fluxo de trabalho.

Publicar um recurso significa torná-lo disponível para uso (por outra tarefa, por exemplo). Publicações como tal variam dependendo da natureza do seu recurso: para um panfleto, publicar pode significar enviar o arquivo para uma impressora, para uma agência da Web, pode significar publicá-lo em um site etc.

Para que o Adobe Campaign publique, você precisa criar um fluxo de trabalho adequado e vinculá-lo ao recurso. Para fazer isso, abra a caixa do recurso **[!UICONTROL Advanced settings...]** e selecione o fluxo de trabalho desejado no campo **[!UICONTROL Post-processing]**.

![Caixa de diálogo de parâmetros avançados com o campo de fluxo de trabalho Pós-processamento em Publicação de recurso.](assets/mkt-resource-post-processing-wf.png)

O fluxo de trabalho é executado:

* Quando o revisor clicar no link **[!UICONTROL Publish resource]** (ou, se nenhum revisor foi definido, a pessoa encarregada do recurso).
* Se o recurso for gerenciado por meio de uma tarefa de criação de recurso de marketing, ele será executado quando a tarefa for definida como **[!UICONTROL Finished]**, desde que a caixa **[!UICONTROL Publish the marketing resource]** esteja marcada na tarefa. [Saiba mais](creating-and-managing-tasks.md#marketing-resource-creation-task))

Se um fluxo de trabalho não for iniciado imediatamente (se ele for interrompido, por exemplo), o status do recurso será alterado para **[!UICONTROL Pending publication]**. Quando o fluxo de trabalho for iniciado, o status do recurso será alterado para **[!UICONTROL Published]**. Este status não leva em conta os possíveis erros no processo de publicação. Verifique o status do seu fluxo de trabalho para verificar se ele foi executado corretamente.

## Vincular um recurso a uma campanha {#linking-a-resource-to-a-campaign}

### Referência a um recurso de marketing {#referencing-a-marketing-resource}

Os recursos de marketing podem ser associados a campanhas, desde que este recurso tenha sido selecionado no [template de campanha](../campaigns/marketing-campaign-templates.md).

Navegue até a guia **[!UICONTROL Edit > Documents > Resources]** no painel de campanha e clique em **[!UICONTROL Add]** para selecionar o recurso relacionado.

![Guia Recursos de uma campanha com o botão Adicionar e a caixa de diálogo de seleção de recursos de marketing.](assets/link-a-mkt-resource-to-a-campaign.png)

Você pode filtrar recursos por status, natureza ou tipo ou aplicar um filtro personalizado.

Use o botão **[!UICONTROL Details]** para editar e visualizar o recurso.

### Adicionar um recurso de marketing a um delivery outline {#adding-a-marketing-resource-to-a-delivery-outline}

Os recursos de marketing podem ser associados a entregas por meio de descrições da entrega.

Saiba mais sobre delivery outlines em [Deliveries de campanha de marketing](../campaigns/marketing-campaign-deliveries.md).

Para fazer isso, clique com o botão direito em uma estrutura de entrega e selecione **Novo > Recurso**.

![Menu de contexto de delivery outlines com a opção New e a opção Resource selecionada.](assets/mkt-resource-add-in-del-outline.png)

Insira o nome do ativo e selecione-o na lista suspensa **Recurso de marketing**.

![Lista suspensa de recursos de Marketing da estrutura de entrega mostrando os recursos disponíveis para seleção.](assets/mkt-resource-select-in-del-outline.png)


## Gerenciamento de estoque {#stock-management}

Você pode associar um recurso de marketing a um ou mais estoques para gerenciar seus suprimentos e exibir um aviso no painel em caso de estoque insuficiente.


Para associar um recurso de marketing a um estoque, siga as etapas abaixo:

1. Editar um estoque ou criar um novo estoque. Saiba mais sobre ações em [Gerenciamento de ações](../campaigns/providers-stocks-and-budgets.md#stock-management).

1. Adicione uma linha de estoque e selecione o recurso de marketing correspondente.

   ![Caixa de diálogo da linha de estoque com o campo de recurso Marketing, nível de alerta e estoque inicial.](assets/mkt-resource-in-a-stock-line.png)

   Você pode editar o recurso selecionado por meio do ícone **[!UICONTROL Edit the link]** localizado à direita do recurso depois de selecioná-lo.

1. Especifique o estoque inicial e o alerta de estoque e salve.

O estoque é indicado na guia **Estoques** do recurso de marketing.
