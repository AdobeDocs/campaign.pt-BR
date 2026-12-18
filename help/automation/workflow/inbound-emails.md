---
product: campaign
title: Emails de entrada
description: Saiba mais sobre a atividade de fluxo de trabalho de emails de entrada
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 81%
---
# Emails de entrada{#inbound-emails}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como inserir os parâmetros do servidor POP3, criar script do processamento de cada mensagem e definir um agendamento e uma expiração para poder baixar e processar mensagens de email de um servidor de email POP3.

>[!ENDSHADEBOX]

A atividade de **emails de entrada** permite baixar e processar mensagens de email de um servidor de email POP3.

![Caixa de diálogo de atividade de Emails de Entrada com o servidor POP3, Conta Externa e Campos de Script](assets/email_rec_edit_1.png)

A primeira guia da atividade de **Emails de Entrada** permite inserir os parâmetros do servidor POP3 e digitar o script a ser executado no recebimento de cada mensagem. A segunda guia permite atribuir uma agenda à atividade e a terceira guia define as condições de expiração da atividade.

1. **[!UICONTROL Inbound Emails]**

   * **[!UICONTROL Use an external account]**

     Quando essa opção é ativada, você pode selecionar uma conta POP3 externa em vez de inserir os parâmetros de conexão. O campo **[!UICONTROL External account]** especifica a conta do POP3 externa a ser usada para se conectar ao serviço de email. Este campo só estará visível se a opção &#39;Usar uma conta externa&#39; estiver habilitada.

     Se essa opção não estiver selecionada, especifique os seguintes parâmetros:

     ![Seção do servidor POP3 com os campos Servidor POP3, Conta POP3, Senha e Porta](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3 server]**

       Nome do servidor POP3.

     * **[!UICONTROL POP3 account]**

       Nome do usuário.

     * **[!UICONTROL Password]**

       Senha da conta do usuário.

     * **[!UICONTROL Port]**

       Número da porta de conexão POP3. A porta padrão é 110.

   * **[!UICONTROL Stop as soon as email is processed]**

     Essa opção permite processar emails individualmente. A atividade ativa sua transição apenas uma vez e depois conclui o processamento, deixando mensagens não processadas no servidor.

1. **[!UICONTROL Script]**

   O script permite processar a mensagem e executar várias operações que dependem do conteúdo da mensagem. O script é executado para cada mensagem e pode determinar a operação a ser executada nas mensagens (deixe ou excluir a mensagem) e a ativação da transição de saída.

   O código de retorno deve ser um dos seguintes valores:

   * 1 - Exclui a mensagem do servidor e ativa a transição de saída.
   * 2 - Deixa a mensagem no servidor e ativa a transição de saída.
   * 3 - Exclui a mensagem do servidor.
   * 4 - Deixa a mensagem no servidor.

   O conteúdo da mensagem é acessível a partir da variável global **[!UICONTROL mailMessage]**.

1. **[!UICONTROL Schedule]**

   Para definir uma agenda para a atividade, clique na guia **[!UICONTROL Scheduling]** e marque **[!UICONTROL Plan execution]**. Clique no botão **[!UICONTROL Change]** para configurar o cronograma.

   A configuração do cronograma é igual à atividade de agendamento. Consulte [Scheduler](scheduler.md).

1. **[!UICONTROL Expiration]**

   Você pode definir atrasos de expiração por meio da guia **[!UICONTROL Expiration]**.

   ![Guia Expiração de Emails de Entrada com a lista Tipo de expiração mostrando as opções de atraso e expiração](assets/email_rec_edit_3.png)

   A configuração é igual à atividade de agendamento. Consulte [Expirações](define-approvals.md).
