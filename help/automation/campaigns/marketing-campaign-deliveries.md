---
product: campaign
title: Entregas de campanha de marketing
description: Saiba mais sobre entregas de campanha de marketing
feature: Campaigns, Resource Management, Cross Channel Orchestration
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 1d9638cb-0fc9-4d04-a9c5-bcab8f4ebe95
TQID: 'https://experienceleague.adobe.com/2qo8UUeTbMxMJse13-8HOB0dJXoSk0AKpNJamGTaqxs'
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
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '894'
ht-degree: 36%
---
# Entregas de campanha de marketing {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como adicionar entregas a uma campanha, iniciar entregas por email ou celular e iniciar entregas de correspondência direta para poder enviá-las depois que as aprovações forem concedidas.

>[!ENDSHADEBOX]

Orquestrar suas entregas entre canais em suas campanhas: eles simplificam suas comunicações com o Adobe Campaign por meio de emails personalizados, SMS, notificações por push e mensagens no aplicativo. Você pode usar mídia avançada como vídeos, emojis ou GIFs e integrá-los diretamente.

As entregas podem ser criadas por meio do painel da campanha, de um fluxo de trabalho de campanha ou diretamente na visão geral das entregas. Quando criados a partir de uma campanha, as entregas serão vinculadas a essa campanha e consolidadas em seu nível.

## Criar entregas {#create-deliveries}

Você tem duas maneiras de adicionar deliveries às suas campanhas de marketing:

* No link **[!UICONTROL Add a delivery]** no painel de campanha.

  ![Painel de campanha com o link Add a delivery e a nova janela de entrega para selecionar um modelo e um rótulo.](assets/campaign_op_add_delivery.png)

  Depois de salvo, o delivery é adicionado ao painel de campanha.

* Em um fluxo de trabalho da campanha, na guia **[!UICONTROL Targeting and workflows]**, adicionando a entrega.

  ![Guia Direcionamento e fluxos de trabalho com a paleta Entregas e um fluxo de trabalho terminando em uma atividade de entrega.](assets/campaign-wf-delivery.png)

  Depois que o workflow é iniciado, o delivery é adicionado ao painel de campanha.

Saiba como configurar e executar o fluxo de aprovação de entrega [nesta página](marketing-campaign-approval.md).

## Iniciar uma entrega {#start-a-delivery}

Um delivery pode ser enviado assim que todas as aprovações forem concedidas. O processo de execução do delivery depende do canal.

* Para deliveries de email ou canais móveis, consulte [Iniciar um delivery de email ou móvel](#start-an-online-delivery)

* Para deliveries de correspondência direta, consulte [Iniciar um delivery de correspondência direta](#start-an-offline-delivery)

### Iniciar um delivery de email ou móvel {#start-an-online-delivery}

Depois que todas as solicitações de aprovação tiverem sido concedidas, o status do delivery será alterado para **[!UICONTROL Pending confirmation]** e ele poderá ser iniciado. Os revisores que podem iniciar o delivery são notificados de que um delivery está pronto para ser iniciado.

![Resumo da entrega com o botão Confirmar entrega, exibido assim que todas as aprovações forem concedidas e o status for Pending.](assets/confirm-delivery.png)

As informações também aparecem no painel de campanha. O link **[!UICONTROL Confirm delivery]** permite iniciar a entrega.

![Painel do Campaign com o link Confirmar entrega em uma entrega com confirmação Pendente.](assets/confirm-delivery-from-dashboard.png)

A confirmação do delivery é restrita aos administradores e ao operador ou grupo de operadores explicitamente mencionados nas propriedades de delivery ou campanha. Se nenhum operador for projetado, os administradores e o proprietário da campanha poderão aprovar.

![Guia Aprovações de propriedades de entrega mostrando os revisores para cada aprovação e para o início da entrega.](assets/select-delivery-reviewers.png)

No entanto, também é possível permitir que o proprietário da campanha confirme o envio, mesmo que revisores específicos tenham sido definidos nas propriedades de entrega ou campanha. Para fazer isso, como Administrador, crie a opção **NmsCampaign_Ativate_OwnerConfirmation** e defina-a como **1**. As opções são gerenciadas na pasta **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]** do explorador do Campaign.


### Iniciar um delivery de correspondência direta {#start-an-offline-delivery}

Após todas as aprovações serem concedidas, o status da entrega será alterado para **[!UICONTROL Pending extraction]**. Os arquivos de extração são criados por meio de um [fluxo de trabalho técnico](../workflow/technical-workflows.md) dedicado que, em uma configuração padrão, inicia automaticamente quando uma entrega de correspondência direta está com extração pendente. Quando um processo está em andamento, ele é exibido no painel e pode ser editado através do link.

Após executar o fluxo de trabalho de extração com sucesso, o arquivo de extração deve ser aprovado (fornecido de forma que a aprovação do arquivo de extração tenha sido selecionada nas configurações da entrega). [Saiba mais](marketing-campaign-approval.md#approve-an-extraction-file).

Siga as etapas abaixo para validar o conteúdo e enviar o arquivo para o provedor:

1. Depois que o arquivo de extração for aprovado, é possível gerar a prova do email de notificação do roteador. Esta mensagem de email é construída com base em um modelo de entrega. Deve ser aprovado.

   Esta etapa só estará disponível se a opção **[!UICONTROL Enable the sending and validation of proofs (Direct mail)]** tiver sido habilitada na guia **[!UICONTROL Approvals]** dos parâmetros avançados da campanha.

   ![Janela de validação de prova com Habilitar o envio e a validação de provas (correspondência direta) selecionadas e um grupo de prova.](assets/enable-proof-validation.png)

1. Clique no botão **[!UICONTROL Send a proof]** para criar as provas.

   O target da prova deve ser definido com antecedência.

   Você pode criar quantas provas forem necessárias. Elas são acessadas por meio do link **[!UICONTROL Direct mail...]** dos detalhes de entrega.

1. O status da entrega é alterado para **[!UICONTROL To submit]**. Clique no botão **[!UICONTROL Submit proofs]** para iniciar o processo de aprovação.

1. O status da entrega muda para **[!UICONTROL Proof to validate]**, e um botão permite aceitar ou rejeitar a aprovação.

   Você pode aceitar ou rejeitar esta aprovação ou retornar à etapa de extração.

1. Depois que a prova for aprovada, o arquivo de extração será enviado ao roteador e o delivery será concluído.

### Orçamento e cálculo de custos {#compute-costs-and-stocks}

A extração de arquivo inicia dois processos: cálculo de orçamento e cálculo de estoque. As entradas do orçamento são atualizadas.

* A guia **[!UICONTROL Budget]** permite gerenciar os orçamentos da campanha. O total das entradas de custo é exibido no campo **[!UICONTROL Calculated cost]** da guia principal da campanha e o programa ao qual ele pertence. Os montantes também são refletidos no orçamento da campanha.

  ![Guia Orçamento da Campanha mostrando o orçamento relacionado, o custo calculado e a lista de linhas de Custo por entrega.](assets/campaign-budget-tab.png)

  O custo real será calculado de acordo com as informações fornecidas pelo roteador. Apenas mensagens enviadas são faturadas.

* Os estoques são definidos no nó **[!UICONTROL Administration > Campaign management > Stocks]** da árvore.

  ![Nó de ações no explorador do Campaign com o painel de ações de folhetos de vendas e suas linhas de ações.](assets/campaign-stocks.png)

  Estruturas de custo no nó **[!UICONTROL Administration > Campaign management > Service providers]**.

  ![Nó de provedores de serviços no explorador do Campaign com o provedor Blue Print e sua lista de serviços.](assets/campaign-service-providers.png)

  As linhas de estoque estão visíveis na seção de estoque. Para definir o estoque inicial, abra uma linha de estoque. O estoque é reduzido sempre que uma entrega ocorre. Você pode definir um nível de alerta e notificações.


  >[!NOTE]
  >
  >Saiba mais sobre orçamentos [nesta seção](providers-stocks-and-budgets.md).
