---
product: campaign
title: Configurar e gerenciar o processo de aprovação
description: Saiba como gerenciar aprovações de campanhas de marketing
feature: Approvals, Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 03be5058-436e-4de9-99a7-91d799aa17f6
TQID: 'https://experienceleague.adobe.com/YuwN3F1QHL4OR3KLaq2D2j-xxAGsuw4433TgKvMMzsI'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2662'
ht-degree: 50%
---
# Configurar e gerenciar o processo de aprovação {#approval-marketing-campaigns}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como habilitar aprovações, selecionar revisores, revisar e aprovar entregas para poder notificar os operadores quando uma ação for necessária.

>[!ENDSHADEBOX]

Métodos e pessoas envolvidas na criação e aprovação de campanhas de marketing são específicos para cada organização. O processo de aprovação de campanha envolve a coordenação de várias partes interessadas: profissionais de marketing digital, gerentes de delivery, gerentes de conteúdo e proprietários externos, como parceiros ou fornecedores.

Com o Adobe Campaign, você pode configurar um fluxo de aprovação para suas campanhas e notificar os operadores quando uma ação for necessária. Você pode definir aprovações para cada etapa de um delivery: direcionamento, conteúdo, orçamento, extração e envio de prova. À medida que os deliveries da campanha passam pelas várias etapas de validação, o Adobe Campaigns compila um histórico de modificações e aprovações, incluindo feedback, comentários, solicitações de alteração e comentários.

As mensagens de notificação são enviadas aos operadores do Adobe Campaign designados como revisores para informá-los de uma solicitação de aprovação.


Os operadores podem aprovar de várias maneiras:

* Na mensagem de notificação. O link no email leva o operador para o Campaign por meio de um navegador da Web. Após a conexão, o revisor pode optar por aprovar ou não o conteúdo.
  ![Email de notificação de aprovação de conteúdo com o link Aprovar ou rejeitar o link de conteúdo de entrega e detalhes de entrega.](assets/approval-content-email.png)

* No painel de campanha.
  ![Painel de campanha no console do cliente com o menu de Aprovação aberto e a opção de direcionamento Aprovar realçada.](assets/approval-from-dashboard.png)

* No painel de delivery.
  ![Painel de entrega com o menu Aprovação aberto, listando Enviar conteúdo, Aprovar direcionamento e Aprovar orçamento.](assets/approval-from-delivery-dashboard.png)

Os operadores podem acessar a campanha e o delivery a partir da janela de aprovação. Eles também podem inserir um comentário.

![Ação na janela de entrega com as opções Aceitar ou Rejeitar, um campo Comentário e o botão Aprovação do público alvo.](assets/approval-target-confirm.png)

Depois que um operador é validado, as informações são exibidas nos painéis da campanha e do delivery, bem como nos logs.

![Seção de aprovações do painel de entrega mostrando o direcionamento aprovado e o orçamento a ser aprovado com seu prazo final.](assets/approvals-from-delivery.png)

As informações também estão disponíveis nos logs de aprovação do delivery e no journal de aprovação da campanha. Esses logs são acessados pelas guias **[!UICONTROL Edit > Audit > Approvals]**.

![Guia Aprovações de Auditoria de Entrega com o agendamento de prazos de aprovação e uma entrada de log Aprovações para direcionamento.](assets/approval-logs.png)


## Ativar aprovações{#enable-approvals}

As notificações de aprovação são enviadas aos operadores afetados para cada processo para o qual a aprovação foi habilitada.

Eles podem ser ativados para o template de campanha, para cada campanha individualmente ou para um delivery.

Todas as tarefas que exigem aprovação são selecionadas no modelo de campanha, por meio da guia **[!UICONTROL Properties]** > **[!UICONTROL Advanced campaign parameters...]** > **[!UICONTROL Approvals]**. Os revisores ou grupos de revisores são selecionados nessa guia. Eles recebem notificações, a menos que essa opção não esteja ativada. [Saiba mais](#approving-processes).

Essas configurações podem ser substituídas para cada campanha criada usando este modelo e individualmente para cada delivery. Procure o botão **[!UICONTROL Properties]** da entrega e, em seguida, a guia **[!UICONTROL Approvals]**.

No seguinte exemplo, o conteúdo da entrega não exigirá aprovações:

![Guia Aprovações de propriedades de entrega com a opção Habilitar aprovação de conteúdo desmarcada enquanto as aprovações de destino e orçamento estiverem habilitadas.](assets/approval-not-enabled.png)


>[!CAUTION]
>
>Verifique se os revisores têm as **permissões apropriadas** para aprovação e se sua zona de segurança está definida corretamente. [Saiba mais](#selecting-reviewers).

O processo de aprovação de entregas está detalhado em [Revisar e aprovar entregas](#review-and-approve-deliveries).

## Selecionar revisores {#select-reviewers}

Para cada tipo de aprovação, os operadores ou grupos de operadores encarregados da aprovação são selecionados na lista suspensa na entrega. Mais operadores podem ser adicionados usando o link **[!UICONTROL Edit...]**. Essa janela também permite editar o prazo de aprovação. Por padrão, os revisores têm três dias a partir da data de envio para aprovar um processo. Para adicionar um lembrete automático, use o link **[!UICONTROL Add a reminder]**.

![Guia Aprovações de configurações avançadas e janela Editar revisores com revisores adicionais, atraso e Adicionar um lembrete.](assets/add-reviewers.png)

Se nenhum revisor for especificado, o proprietário da campanha será responsável pelas aprovações e receberá as notificações. O proprietário da campanha é especificado na guia **[!UICONTROL Edit > Properties]** da campanha:

![Guia de Edição de Campanha com o campo Atribuído a realçado para definir o proprietário da campanha.](assets/campaign-owner.png)

Todos os outros operadores do Adobe Campaign com direitos de **[!UICONTROL Administrator]** também podem aprovar trabalhos, mas não recebem notificações.

>[!NOTE]
>
>Por padrão, o proprietário da campanha não pode realizar a aprovação ou iniciar as remessas se os operadores de aprovação tiverem sido definidos. Como administrador do Adobe Campaign, você pode modificar esse comportamento e permitir que os proprietários da campanha aprovem/iniciem entregas criando a opção **NmsCampaign_Ativate_OwnerConfirmation**, definida como **1**.


Se uma lista de revisores for definida, uma tarefa será aprovada quando um revisor aprová-la. Em seguida, o link de aprovação não fica mais disponível nos painéis da campanha e do delivery. Quando o envio de notificações estiver habilitado, se outro revisor clicar no link de aprovação na mensagem de notificação, será exibida uma notificação de que outro operador já aprovou o processo.

![Email de notificação confirmando que o direcionamento da entrega já foi aprovado por outro operador.](assets/delivery-target-already-approved.png)


## Revisar e aprovar entregas {#review-and-approve-deliveries}

Para cada campanha você pode aprovar o target, [conteúdo de entrega](#approving-content) e custos de entrega. Os operadores do Adobe Campaign responsáveis pela aprovação podem ser notificados por email, podendo aceitar ou rejeitar a aprovação por meio do Console do cliente ou por meio de uma conexão com a web. [Saiba mais](#approving-processes).

Para entregas de correspondência direta, os operadores do Adobe Campaign podem exibir o arquivo de extração antes que seja enviada ao roteador e, se necessário, podem alterar o formato e reenviar a extração. [Saiba mais](#approve-an-extraction-file).

Quando essas fases de validação estiverem concluídas, a entrega poderá ser iniciada. [Saiba mais](marketing-campaign-deliveries.md#start-a-delivery).

>[!NOTE]
>
>Os processos que exigem uma aprovação são selecionados no template de campanha. [Saiba mais](marketing-campaign-templates.md).
>

### Etapas para aprovar uma entrega {#approving-processes}

Os estágios que exigem aprovação aparecem no painel de campanha (por meio do Console do cliente ou da interface da Web). Eles também aparecem na tabela de rastreamento de entrega e no painel da entrega.

![Resumo da entrega com a lista do menu de Aprovação Enviar conteúdo, Aprovar direcionamento e Aprovar orçamento.](assets/delivery-approval-actions.png)

Para cada entrega na campanha, você pode aprovar os seguintes processos:

* **Direcionamento, conteúdo e orçamento**

  Quando as opções **[!UICONTROL Enable target approval]**, **[!UICONTROL Enable content approval]** ou **[!UICONTROL Enable budget approval]** são selecionadas na janela de configurações de aprovação, os links relacionados são mostrados nos painéis da campanha e da entrega.

  ![Guia Aprovações de configurações avançadas com as opções Habilitar aprovação de conteúdo, destino, orçamento e extração e seus revisores.](assets/template-activate-6.png)

  >[!NOTE]
  >
  >A aprovação de orçamento só estará disponível se a aprovação de target estiver habilitada na janela de configurações de aprovação. O link para aprovação do orçamento é exibido somente após o target ter sido analisado.

  Se as opções **[!UICONTROL Assign content editing]** ou **[!UICONTROL External content approval]** forem selecionadas na janela de configurações de aprovação, o painel exibirá os links **[!UICONTROL Available content]** e **[!UICONTROL External content approval]**.

  A aprovação de conteúdo permite que você acesse as provas enviadas.

* **Aprovação de extração (entrega de correspondência direta)**

  Quando a opção **[!UICONTROL Enable extraction approval]** está selecionada na janela de configurações de aprovação, o arquivo extraído deve ser aprovado antes que o roteador possa ser notificado.

  A opção **[!UICONTROL Approve file]** está disponível nos painéis da campanha e do delivery.

  ![Página de entrega da Web com o botão Aprovar arquivo e a janela Ação na entrega para aceitar ou rejeitar o arquivo.](assets/approve-file-preview.png)

  Você pode visualizar o arquivo de saída antes da validação. A pré-visualização do arquivo de extração mostra apenas uma amostra de dados. O arquivo inteiro não está carregado.

* **Aprovar remessas associadas**

  A opção **[!UICONTROL Enable individual approval of each associated delivery]** é usada para uma entrega primária associada a entregas secundárias. Por padrão, essa opção não está selecionada, para que uma aprovação geral da entrega principal possa ser realizada. Se essa opção estiver selecionada, cada entrega deverá ser aprovada individualmente.

  ![Guia Aprovações de configurações avançadas com a opção Habilitar aprovação individual de cada entrega associada selecionada.](assets/enable-ind-approval.png)


>[!NOTE]
>
>Em um fluxo de trabalho de segmentação, se um erro vinculado a um problema de configuração ocorrer durante a preparação da mensagem, o link **[!UICONTROL Restart message preparation]** será mostrado no painel. Corrija o erro e use este link para reiniciar a preparação da mensagem, ignorando o estágio de definição de metas.


### Aprovar um conteúdo {#approve-content}

>[!CAUTION]
>
>Para aprovar um conteúdo, um ciclo de prova é obrigatório. As provas permitem aprovar a exibição de informações e dados de personalização e verificar se os links estão funcionando.
>
>As funcionalidades de aprovação de conteúdo detalhadas abaixo estão relacionadas à entrega de prova.

É possível configurar um ciclo de aprovação de conteúdo. Para fazer isso, selecione a opção **[!UICONTROL Enable content approval]** na janela de configurações de aprovação. As principais etapas do ciclo de aprovação de conteúdo são:

1. Depois de criar uma nova entrega, o gerente de campanha clica no link **[!UICONTROL Submit content]** no painel de campanha para iniciar o ciclo de aprovação de conteúdo.

   >[!NOTE]
   >
   >Se a opção **[!UICONTROL Enable the sending of proofs]** (para entregas de email) ou **[!UICONTROL Enable the sending and approval of proofs]** (para entregas de correspondência direta) foi selecionada na janela de configurações de aprovação, as provas serão enviadas automaticamente.

1. Um email de notificação é enviado para a pessoa responsável pelo conteúdo, que pode escolher se deve ou não aprová-lo:

   * pelo email de notificação: o email de notificação contém um link para as provas já enviadas e possivelmente a renderização da mensagem para os vários webmails se o complemento **Deliverability** estiver habilitado para esta instância.

   * por meio do console do cliente ou da interface da Web, do rastreamento de delivery, do painel de delivery ou do painel de campanha. Este painel da campanha permite exibir a lista de provas que foram enviadas, clicando no link **[!UICONTROL Inbox rendering...]**. Para exibir o conteúdo, clique no ícone **[!UICONTROL Detail]** à direita da lista.

1. Um email de notificação é enviado para a pessoa responsável pela campanha informando se o conteúdo foi aprovado ou não. A pessoa responsável pela campanha pode reiniciar o ciclo de aprovação de conteúdo a qualquer momento. Para fazer isso, clique no link da linha **[!UICONTROL Content status]** do painel da campanha (no nível de entrega) e, em seguida, clique em **[!UICONTROL Reset content approval to submit it again]**.

#### Atribuir edição de conteúdo {#assign-content-editing}

Essa opção permite que você defina uma pessoa encarregada da edição de conteúdo, como um webmaster. Se a opção **[!UICONTROL Assign content editing]** estiver selecionada na janela de configurações de aprovação, várias etapas de aprovação serão adicionadas entre a criação da entrega e a entrega do e-mail de notificação à pessoa encarregada do conteúdo:

1. Depois de criar uma nova entrega, a pessoa responsável pela campanha clica no link **[!UICONTROL Submit content editing]** no painel de campanha para iniciar o ciclo de edição de conteúdo.

1. A pessoa responsável pela edição de conteúdo receberá um email informando que o conteúdo está disponível.

1. Eles podem fazer logon no console do cliente, abrir o delivery e editá-lo usando um assistente simplificado para alterar o assunto, o conteúdo do HTML e do texto e enviar provas.

   >[!NOTE]
   >
   >Se a opção **[!UICONTROL Enable the sending of proofs]** (para entregas de email) ou **[!UICONTROL Enable the sending and approval of proofs]** (para entregas de correspondência direta) foi selecionada na janela de configurações de aprovação, as provas serão enviadas automaticamente.

1. Depois que a pessoa encarregada da edição de conteúdo terminar de fazer alterações no conteúdo da entrega, ela poderá tornar o conteúdo disponível.

   Para fazer isso, é possível usar:

   * o link **[!UICONTROL Available content]** no Console do Cliente do Adobe Campaign.
   * o link na mensagem de notificação.
     O operador pode adicionar um comentário antes de enviar o conteúdo para a pessoa responsável pela campanha.
     A mensagem de notificação permite que o revisor aprove ou rejeite o conteúdo.

#### Aprovação de conteúdo externo {#external-content-approval}

Esta opção permite definir um operador externo responsável por aprovar a renderização da entrega, como a consistência da comunicação da marca, taxas etc. Quando a opção **[!UICONTROL External content approval]** é selecionada na janela de configurações de aprovação, várias etapas de aprovação são adicionadas entre a aprovação do conteúdo e a entrega da notificação à pessoa responsável pela campanha:

1. O gerente de conteúdo externo recebe um e-mail de notificação informando que o conteúdo foi aprovado e solicitando aprovação externa.
1. O e-mail de notificação contém links para as provas enviadas, o que permite visualizar a renderização de entrega e um botão para aprovação ou rejeição do conteúdo da entrega.

Esses links só estarão disponíveis se uma ou mais provas tiverem sido enviadas. Caso contrário, a renderização do delivery só estará disponível através do Console do cliente ou da interface da Web.

### Aprovar um arquivo de extração {#approve-an-extraction-file}

Para entregas offline, o Adobe Campaign gera um arquivo de extração que, dependendo de como é configurado, é enviado ao roteador. Seu conteúdo depende do modelo de exportação usado.

Quando o conteúdo, a segmentação e o orçamento são aprovados, a entrega é alterada para **[!UICONTROL Extraction pending]** até que o fluxo de trabalho de extração das campanhas seja iniciado.

Na data da solicitação de extração, o arquivo de extração é criado, e o status da entrega muda para **[!UICONTROL File to approve]**.

É possível visualizar o conteúdo do arquivo extraído (clicando no nome), aprová-lo ou, se necessário, alterar o formato e iniciar novamente a extração utilizando os links no painel.

Depois que o arquivo for aprovado, você poderá enviar o email de notificação para o roteador. [Saiba mais](marketing-campaign-deliveries.md#start-an-offline-delivery).

## Modos de aprovação {#approval-modes}

As tarefas podem ser aprovadas no painel de campanha, na guia de rastreamento de delivery, no painel de delivery ou na notificação por email enviada aos revisores.

### Aprovar no painel {#approval-via-the-dashboard}

Para aprovar uma tarefa através do Console do cliente ou da interface da Web, clique no link apropriado no painel de campanha.

Por exemplo, após a execução da análise de delivery:

1. Selecione **[!UICONTROL Approve targeting]**.

![Painel de campanha com o menu suspenso Aprovação aberto e as opções de direcionamento Aprovar conteúdo e Aprovar.](assets/target-validation-from-console.png)

1. Na janela pop-up, verifique as informações a serem aprovadas.
1. Selecione **[!UICONTROL Accept]** ou **[!UICONTROL Reject]** e insira um comentário se necessário. Este comentário será exibido nos logs de validação.
1. Confirme sua escolha com o botão **[!UICONTROL Target approval]**.

![Ação na janela de entrega com a opção Aceitar selecionada, um comentário inserido e o botão Aprovação de público alvo realçado.](assets/confirm-validation-from-console.png)


Se um processo já tiver sido aprovado por outro operador, o link de aprovação não estará disponível.

Se um processo tiver sido rejeitado, as informações serão exibidas no painel de delivery da seguinte maneira:

![O painel de entrega que mostra a aprovação do Target foi rejeitado com o botão de direcionamento Aprovar e o status Direcionamento rejeitado.](assets/target-approval-rejected.png)


### Aprovar nas mensagens de notificação {#approval-via-notification-messages}

Para aprovar um trabalho da [mensagem de notificação](#notifications):

1. Clique no link na notificação.
1. Faça logon no Adobe Campaign.
1. Verifique as informações a serem aprovadas
1. Selecione **[!UICONTROL Accept]** ou **[!UICONTROL Reject]** e insira um comentário se necessário.
1. Validar. Sua escolha e comentário são exibidos nos logs de validação.

>[!NOTE]
>
>Se avisos forem gerados durante o processo, um aviso será exibido na notificação.

### Rastrear a aprovação{#approval-tracking}

Os logs de aprovação estão disponíveis na interface do usuário:

* No log de aprovação da campanha, na subguia **[!UICONTROL Approvals]** da guia **[!UICONTROL Edit > Audit]**:

  ![Subguia Campaign Edit > Audit > Approvals listando o diário Approvals com entrega, ação, tipo e aprovador.](assets/approval-tracking-from-campaign.png)

* No log de entrega da campanha, na subguia **[!UICONTROL Deliveries]** da guia **[!UICONTROL Edit > Audit]**:

  ![Editar campanha > Auditoria > Subguia Deliveries listando cada delivery com seu status de direcionamento e conteúdo.](assets/approval-tracking-from-campaign-deliveries.png)

* Para aprovar o status de aprovação de cada entrega, clique na opção **[!UICONTROL Hide/display logs]** da guia **[!UICONTROL Summary]**.

  ![Guia Resumo da Entrega com o link Ocultar/exibir logs realçado e os logs de aprovação mostrados abaixo de Aprovações.](assets/approval-tracking-delivery-dashboard.png)

* Essas informações também podem ser acessadas através da guia **[!UICONTROL Audit > Approvals]** de cada entrega:

  ![Auditoria de entrega > Guia Aprovações listando o log de aprovações com data, ação, tipo, aprovador e comentário.](assets/approval-tracking-delivery-tab.png)

>[!NOTE]
>
>Depois que um operador aprovar ou rejeitar uma tarefa, os outros revisores não poderão mais alterá-la.

### Aprovações automáticas/manuais {#automatic-and-manual-approval}

Ao criar um fluxo de trabalho de segmentação, se a aprovação for automática (modo padrão), o Adobe Campaign exibe o link de aprovação ou envia uma notificação assim que uma aprovação é necessária.

Para escolher o modo de aprovação (manual ou automático), clique na guia **[!UICONTROL Edit > Properties]** da campanha ou do modelo da campanha e em seguida em **[!UICONTROL Advanced campaign parameters...]** e, por fim, na guia **[!UICONTROL Approvals]**.
par
![Guia Aprovações de configurações avançadas, com o menu suspenso Modo de aprovação aberto, mostrando Automático e Manual.](assets/approval-mode.png)

>[!NOTE]
>
>O modo de aprovação se aplica a todos os deliveries da campanha.

Quando um fluxo de trabalho de segmentação está sendo criado, a aprovação manual permite que você evite criar links de aprovação ou enviar notificações automaticamente. O painel de campanha oferece um link **[!UICONTROL Submit targeting for approval]** para iniciar o processo de aprovação manualmente.

As mensagens de confirmação permitem autorizar aprovações nos processos selecionados para essa entrega.

Os botões de aprovação são exibidos no painel de campanha (para essa entrega), no painel de entrega e no controle de entrega. Se as notificações estiverem habilitadas, elas serão enviadas em paralelo.

Esse método de ativação de aprovações permite que você trabalhe com o direcionamento sem enviar notificações falsas para os revisores.

## Notificações {#notifications}

As notificações são mensagens de e-mail específicas enviadas para os revisores para informá-los de que um processo está pendente de aprovação. Quando o operador clica no link da mensagem, é exibida uma página de autenticação. Após fazer logon, o operador pode exibir as informações e aprovar ou rejeitar o processo. Um comentário também pode ser inserido na janela de aprovação.

O conteúdo dos e-mails de notificação pode ser personalizado. Consulte [Conteúdo de notificação](#notification-content).

### Habilitar/desabilitar notificação {#enabling-disabling-notification}

Por padrão, as mensagens de notificação são enviadas se a aprovação do processo relacionado estiver habilitada no modelo de campanha, da campanha ou da entrega. As notificações podem, no entanto, estar desativadas para autorizar aprovações somente do Console do cliente.

Para fazer isso, edite a janela de aprovação da campanha ou do modelo da campanha (guias **[!UICONTROL Edit > Properties]** > **[!UICONTROL Advanced campaign parameters...]** > **[!UICONTROL Approvals]**) e selecione **[!UICONTROL Do not enable notification sending]**.

![Guia Aprovações de configurações avançadas com Não habilitar envio de notificação selecionado.](assets/enable-disable-notifications.png)

### Conteúdo de notificação {#notification-content}

O conteúdo da notificação é definido em um modelo específico: **[!UICONTROL Notification of validations for the marketing campaign]**. Esse modelo é salvo na pasta **[!UICONTROL Administration > Campaign management > Technical delivery templates]** da árvore do Adobe Campaign.
