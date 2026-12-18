---
product: campaign
title: Enviar um relatório a uma lista
description: Saiba como enviar um relatório para uma lista com um fluxo de trabalho
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 5bc576d0-cab7-4d26-a3a5-91982a00e356
TQID: 'https://experienceleague.adobe.com/d8vslZcVX8-e0GRGP4PVRB4opH11d-1B33nGO3uei3s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '834'
ht-degree: 30%
---
# Enviar um relatório a uma lista{#send-a-report-to-a-list}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar uma lista de destinatários, um modelo de entrega e um fluxo de trabalho para poder gerar o relatório de Indicadores de rastreamento no formato PDF a cada mês e enviá-lo para uma lista de destinatários.

>[!ENDSHADEBOX]

Esse caso de uso detalha como gerar um relatório mensal imediato **[!UICONTROL Tracking indicators]** em formato PDF e como enviá-lo para uma lista de destinatários.

![Fluxo de trabalho de relatório mensal com Scheduler, código e entrega do JavaScript e email com indicators.pdf anexado.](assets/use_case_report_intro.png)

As principais etapas de implementação para este caso de uso são:

* Criar uma lista de destinatários para este relatório. [Saiba mais](#step-1--create-the-recipient-list).
* Crie um template de delivery que crie um novo delivery toda vez que o workflow for executado. [Saiba mais](#step-2--create-the-delivery-template).
* Crie um workflow que gere o relatório no formato PDF e o envie para a lista de recipients. [Saiba mais](#step-3--create-the-workflow)).

## Etapa 1: criar a lista de recipients {#step-1--create-the-recipient-list}

Para criar a lista de recipients alvos, siga as etapas abaixo:

1. Navegue até a guia **[!UICONTROL Profiles and targets]** e clique no link **[!UICONTROL Lists]**.
1. Clique no botão **[!UICONTROL Create]**.
1. Selecione **[!UICONTROL New list]** e crie uma nova lista de destinatários para a qual o relatório será enviado.

Para obter mais informações sobre como criar listas, consulte [Criar públicos-alvo de perfil no Campaign](../../v8/audiences/create-audiences.md).

## Etapa 2: criar o template do delivery {#step-2--create-the-delivery-template}

Para criar o template do delivery, siga as etapas abaixo:

1. Navegue até o nó **[!UICONTROL Resources > Templates > Delivery templates]** do explorador do Adobe Campaign e duplique o modelo interno **[!UICONTROL Email delivery]**.

   Para obter mais informações sobre como criar um modelo de entrega, consulte [Trabalhar com modelos de entrega](../../v8/send/create-templates.md).

1. Insira os parâmetros do template: rótulo, target (a lista de recipients criados anteriormente), assunto e conteúdo.

   Cada vez que o fluxo de trabalho é executado, o relatório **[!UICONTROL Tracking indicators]** é atualizado conforme explicado em [Etapa 3: criar o fluxo de trabalho](#step-3--creating-the-workflow)).

1. Para incluir a versão mais recente do relatório na entrega é necessário adicionar um **[!UICONTROL Calculated attachment]**:

   * Clique no link **[!UICONTROL Attachments]** e clique na seta ao lado do botão **[!UICONTROL Add]**. Selecione **[!UICONTROL Calculated attachment...]**.

     ![Janela Editar arquivos anexados com o menu Adicionar aberto e o anexo Calculado selecionado.](assets/use_case_report_4.png)

   * Na lista suspensa **[!UICONTROL Type]**, selecione a opção mais recente: **[!UICONTROL File name is computed during delivery of each message (it may then depend on the recipient profile)]**.

     ![Definição de anexo com Type definido como nome de arquivo computada durante a entrega de cada mensagem e Label Report.](assets/use_case_report_5.png)

     O valor inserido no campo **[!UICONTROL Label]** não aparecerá na entrega final.

   * Na zona de texto, digite o caminho de acesso e o nome do arquivo.

     ![Guia Geral de definição de anexo com o caminho do arquivo /tmp/indicators.pdf inserido na zona de texto.](assets/use_case_report_6.png)

     >[!CAUTION]
     >
     >O caminho e o nome devem ser idênticos aos inseridos na atividade do tipo **[!UICONTROL JavaScript code]** do fluxo de trabalho, conforme explicado em [Etapa 3: crie o fluxo de trabalho](#step-3--creating-the-workflow).

   * Selecione a guia **[!UICONTROL Advanced]** e marque **[!UICONTROL Script the name of the file name displayed in the mails sent]**. Na zona de texto, digite o nome do anexo no delivery final.

     ![Guia Avançado de definição de anexo com Script do nome do arquivo verificado e latest-report.pdf inserido.](assets/use_case_report_6b.png)

## Etapa 3: criar o fluxo de trabalho {#step-3--creating-the-workflow}

Crie o fluxo de trabalho a seguir para este caso de uso.

![Indicadores de relatórios mensais do fluxo de trabalho: Agendador, código JavaScript e Entrega.](assets/use_case_report_8.png)

Ele usa três atividades:

* Uma atividade **[!UICONTROL Scheduler]** que executa o fluxo de trabalho uma vez por mês,
* Uma atividade **[!UICONTROL JavaScript code]** que gera o relatório no formato PDF,
* Uma atividade **[!UICONTROL Delivery]** que faz referência ao modelo de entrega criado anteriormente.

Para criar esse workflow, siga as etapas abaixo:

1. Navegue até o nó **[!UICONTROL Administration > Production > Technical workflows]** do Campaign Explorer e crie uma nova pasta para armazenar seus fluxos de trabalho.
1. Crie um novo workflow.

   ![Caixa de diálogo Novo fluxo de trabalho em Administração > Produção > Fluxos de trabalho técnicos com um campo Rótulo e botão Salvar.](assets/use_case_report_7.png)

1. Comece adicionando uma atividade do tipo **[!UICONTROL Scheduler]** e a configure para que o fluxo de trabalho seja executado na primeira segunda-feira do mês.

   ![A atividade do Agendador está mostrando o Acionamento às 12h00 da manhã, na primeira segunda-feira de cada mês.](assets/use_case_report_9.png):00:

   Para obter mais informações sobre a configuração do scheduler, consulte [Scheduler](scheduler.md).

1. Em seguida, adicione uma atividade tipo **[!UICONTROL JavaScript code]**.

   ![Atividade de código JavaScript com o script definindo reportName, path, exportFormat e a chamada xtk.report.export.](assets/use_case_report_10.png)

   Insira o seguinte código na zona de edição:

   ```sql
   var reportName = "indicators";
   var path = "/tmp/indicators.pdf";
   var exportFormat = "PDF";
   var reportURL = "<PUT THE URL OF THE REPORT HERE>";
   var _ctx = <ctx _context="global" _reportContext="deliveryFeedback" />
   var isAdhoc = 0;
   
   xtk.report.export(reportName, _ctx, exportFormat, path, isAdhoc);
   ```


   com as seguintes variáveis:

   * **var reportName**: insira o nome interno do relatório em aspas duplas. Nesse caso, o nome interno do relatório **Tracking indicator** é &quot;deliveryFeedback&quot;.
   * **caminho var**: insira o caminho de salvamento do arquivo (&quot;tmp&quot;), o nome que deseja dar ao arquivo (&quot;deliveryFeedback&quot;) e a extensão de arquivo (&quot;.pdf&quot;). Nesse caso, usamos o nome interno como o nome do arquivo. Os valores precisam estar entre aspas duplas e separados pelo caractere &quot;+&quot;.

     >[!CAUTION]
     >
     >O arquivo deve ser salvo no servidor. Insira o mesmo caminho e o mesmo nome da guia **[!UICONTROL General]** da janela de edição do anexo calculado, conforme detalhado [Etapa 2: criar o modelo de entrega](#step-2--create-the-delivery-template)).

   * **var exportFormat**: insira o formato de exportação do arquivo (&quot;PDF&quot;).
   * **var _ctx** (contexto): neste caso, estamos usando o relatório **[!UICONTROL Tracking indicators]** em seu contexto global.

1. Conclua adicionando uma atividade **[!UICONTROL Delivery]** com as seguintes opções:

   ![Atividade de entrega: novo do modelo, Preparar e iniciar, transição de saída e erros de Processo desmarcados.](assets/use_case_report_11.png)

   * **[!UICONTROL Delivery]**: selecione **[!UICONTROL New, created from a template]** e selecione o modelo de entrega criado anteriormente.
   * Para os campos **[!UICONTROL Recipients]** e **[!UICONTROL Content]**, selecione **[!UICONTROL Specified in the delivery]**.
   * **[!UICONTROL Action to perform]** : selecione **[!UICONTROL Prepare and start]**.
   * Desmarque as opções **[!UICONTROL Generate an outbound transition]** e **[!UICONTROL Process errors]**.

1. Salve as alterações e inicie o workflow. A mensagem é enviada para a lista de recipients a cada primeira segunda-feira do mês, com o relatório anexado.
