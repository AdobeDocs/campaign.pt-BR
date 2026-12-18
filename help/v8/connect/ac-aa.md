---
title: Trabalhar com o Campaign e o Adobe Analytics
description: Saiba como integrar o Campaign e o Analytics
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1873'
ht-degree: 44%
---
# Trabalhar com o Campaign e o Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um conjunto de relatórios, variáveis de conversão, eventos de sucesso e um conjunto de classificações no Adobe Analytics e, em seguida, configure a conta externa do Campaign para enviar indicadores e atributos de campanha de email para o Adobe Analytics.

>[!ENDSHADEBOX]

Você pode configurar o Adobe Analytics para integrar o Campaign e o Analytics.

Essa integração permite que o Adobe Campaign e o Adobe Analytics interajam por meio dos **conectores do Web Analytics**. Essa integração envia indicadores e atributos de campanhas de email entregues pelo Adobe Campaign à Adobe Analytics.

>[!NOTE]
>
>Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support) para conectar o Campaign aos serviços e soluções [!DNL Adobe CX Enterprise]. O complemento do conector do Web Analytics deve ser instalado em seu ambiente, por meio do pacote dedicado.

Usando o Adobe Analytics Connector, o Adobe Campaign tem uma forma de medir o público-alvo da Internet (Web Analytics). As ferramentas do Web Analytics permitem que o Adobe Campaign encaminhe indicadores e atributos de campanha para o Analytics.

O perímetro de ação de cada ferramenta é o seguinte:

* O **Adobe Analytics** marca as campanhas de email iniciadas com o Adobe Campaign

* O **Adobe Campaign** envia os indicadores e os atributos de campanha para o conector, que, por sua vez, os encaminha para a ferramenta Web Analytics


>[!CAUTION]
>
>O Adobe Analytics Connector não é compatível com as mensagens transacionais (Centro de mensagens).

Para configurar a conexão do Campaign com o Analytics, você deve executar as seguintes operações:

1. [Criar conjunto de relatórios no Adobe Analytics](#report-suite-analytics)
1. [Configurar as variáveis de conversão e os eventos bem-sucedidos](#configure-conversion-success)
1. [Criar um conjunto de classificações](#create-classification-set)
1. [Configurar a conta externa no Adobe Campaign](#external-account-ac)

## Criar conjunto de relatórios do Analytics {#report-suite-analytics}

Para criar seu **[!UICONTROL Report suite]** em [!DNL Adobe Analytics], siga as etapas abaixo:

1. No [!DNL Adobe Analytics], selecione a **[!UICONTROL Admin tab]** e clique em **[!UICONTROL All admin]**.

   ![Menu Administrador do Adobe Analytics com Todos os administradores destacados](assets/analytics_connnector_1.png)

1. Clique em **[!UICONTROL Report suites]**.

   ![Página de Administrador no Adobe Analytics com o link de Conjuntos de relatórios destacado](assets/analytics_connnector_2.png)

1. Na página **[!UICONTROL Report suite manager]**, clique em **[!UICONTROL Create new]** e depois em **[!UICONTROL Report suite]**.

   Para obter o procedimento detalhado sobre a criação de **[!UICONTROL Report suite]**, consulte a [Documentação do Adobe Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}.

   ![Gerenciador de Conjunto de Relatórios com a opção Criar novo menu abrir e Conjunto de Relatórios](assets/analytics_connnector_3.png)

1. Selecione um modelo.

1. Configure seu novo conjunto de relatórios com as seguintes informações:

   * **[!UICONTROL Report Suite ID]**
   * **[!UICONTROL Site Title]**
   * **[!UICONTROL Time Zone]**
   * **[!UICONTROL Go Live Date]**
   * **[!UICONTROL Estimated Page Views Per Day]**

   ![Configure seu novo formulário de conjunto de relatórios com ID, título do site, fuso horário, data de ativação e exibições de página](assets/analytics_connnector_4.png)

1. Quando configurado, clique em **[!UICONTROL Create report suite]**.

## Configurar as variáveis de conversão e os eventos bem-sucedidos {#configure-conversion-success}

Depois de criar o **[!UICONTROL Report suite]**, você precisa configurar as **[!UICONTROL Conversion variables]** e **[!UICONTROL Success events]** da seguinte maneira:

1. Selecione o **[!UICONTROL Report suite]** configurado anteriormente.

1. No botão **[!UICONTROL Edit settings]**, selecione **[!UICONTROL Conversion]** >  **[!UICONTROL Conversion variables]**.

   ![Menu Editar Configurações com Conversão > Variáveis de Conversão realçado](assets/analytics_connnector_5.png)

1. Clique em **[!UICONTROL Add new]** para criar os identificadores necessários para medir o impacto da campanha de email, ou seja, o nome da campanha interna (cid) e o ID da tabela iNmsBroadlog (lance).

   Para saber como editar **[!UICONTROL Conversion variables]**, consulte esta [Documentação do Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=pt-BR#admin-tools){target="_blank"}.

   ![Lista de variáveis de conversão com a ID de campanha nomeada do eVar 5 e a ID de broadlog nomeada do eVar 6](assets/analytics_connnector_6.png)

1. Clique em **[!UICONTROL Save]** ao concluir.

1. Em seguida, para criar **[!UICONTROL Success events]**, selecione **[!UICONTROL Conversion]** > **[!UICONTROL Success events]** no botão **[!UICONTROL Edit settings]**.

   ![Menu Editar Configurações com Conversão > Eventos Bem-sucedidos destacado](assets/analytics_connnector_7.png)

1. Clique em **[!UICONTROL Add new]** para configurar o seguinte **[!UICONTROL Success events]**:

   * **[!UICONTROL Clicked]**
   * **[!UICONTROL Opened]**
   * **[!UICONTROL Person clicks]**
   * **[!UICONTROL Processed]**
   * **[!UICONTROL Scheduled]**
   * **[!UICONTROL Sent]**
   * **[!UICONTROL Total bounces]**
   * **[!UICONTROL Unique Clicks]**
   * **[!UICONTROL Unique Opens]**
   * **[!UICONTROL Unsubscribed]**

   Para saber como configurar o **[!UICONTROL Success events]**, consulte esta [Documentação do Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=pt-BR)

   ![Lista de Eventos Bem-sucedidos Personalizados com eventos de 7 a 16 habilitados: Clicados, Abertos, Enviados, Cancelamentos de Inscrição](assets/analytics_connnector_8.png)

1. Clique em **[!UICONTROL Save]** ao concluir.

## Criar um conjunto de classificações {#create-classification-set}

Desde a migração para a API do Adobe Analytics 2.0, também é necessário criar um **[!UICONTROL Classification set]** no Adobe Analytics antes de configurar a conta externa no Campaign. Esse conjunto de classificações vincula a variável de conversão que você acabou de criar (o nome da campanha interna) ao conjunto de relatórios, de modo que o Campaign pode detectá-la e usá-la automaticamente ao configurar a conta externa na próxima etapa.

Para criar seu conjunto de classificações:

1. Na barra de menu superior do [!DNL Adobe Analytics], selecione **[!UICONTROL Components]** > **[!UICONTROL Classification sets]** e clique em **[!UICONTROL New]**.

   ![Menu Componentes do Adobe Analytics com conjuntos de Classificações destacados](assets/analytics_connnector_16.png)

1. No diálogo **[!UICONTROL Add New Classification Set]**:

   ![Adicionar nova caixa de diálogo do conjunto de classificações com nome, tipo primário, notificações e assinatura do conjunto de relatórios](assets/analytics_connnector_17.png)

   * Insira um **[!UICONTROL Name]** para o conjunto de classificações.
   * Defina o **[!UICONTROL Type]** como **[!UICONTROL Primary]**.
   * Em **[!UICONTROL Job notifications]**, escolha quem deve ser notificado sobre o sucesso ou falha dos trabalhos do conjunto de classificações e forneça os endereços de email correspondentes.
   * No **[!UICONTROL Subscriptions]**, selecione seu conjunto de relatórios e a variável de conversão criada para o nome da campanha interna na etapa anterior.

1. Clique em **[!UICONTROL Save]**.

Para obter mais informações sobre conjuntos de classificações, consulte a [documentação do Adobe Analytics](https://experienceleague.adobe.com/pt-br/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

Quando o conjunto de relatórios, as variáveis de conversão, os eventos bem-sucedidos e o conjunto de classificações estiverem configurados, será necessário configurar o **[!UICONTROL External accounts]** no Adobe Campaign.

## Configurar a conta externa do Campaign {#external-account-ac}

Agora é necessário configurar a conta externa do **[!UICONTROL Web Analytics]** no Adobe Campaign para habilitar a sincronização entre as duas soluções.

Observe que se um dos **[!UICONTROL Report suite]**, **[!UICONTROL Conversion variables]** ou **[!UICONTROL Success events]** não estiver visível ao configurar a conta externa, significa que você não tem uma permissão para esse componente recém-criado no **[!UICONTROL Product profile]** associado ao usuário.

Para obter mais informações, consulte a página [Perfis de produto do Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=pt-BR#product-profile-admins){target="_blank"}.

1. Navegue até a pasta **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL External accounts]** da árvore do gerenciador do Adobe Campaign e clique em **[!UICONTROL New]**.

   ![Lista de Contas Externas no Campaign Explorer com o botão Novo indicado](assets/analytics_connnector_9.png)

1. Use a lista suspensa para selecionar o tipo **[!UICONTROL Web Analytics]** e **[!UICONTROL Adobe Analytics]** no menu suspenso **[!UICONTROL Integration]**.

   ![Nova conta externa com o tipo Web Analytics e integração com o Adobe Analytics, Configurar link](assets/analytics_connnector_10.png)

1. Clique em **[!UICONTROL Configure]** próximo ao menu suspenso **[!UICONTROL Integration]**.

1. Na janela **[!UICONTROL Configure Analytics integration]**, mapeie a conta externa com seu conjunto de relatórios criado anteriormente fornecendo as seguintes informações:

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics Company]**
   * **[!UICONTROL Report Suite]**


1. Na categoria **[!UICONTROL eVars]**, mapeie os dois **[!UICONTROL Conversion variables]** configurados em [!DNL Adobe Analytics].

   >[!NOTE]
   >
   >Os campos ID da campanha e ID de transmissão são coletados por meio do JavaScript na página de aterrissagem ou por meio de regras de processamento. [Saiba mais sobre as regras de processamento](https://experienceleague.adobe.com/pt-br/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Configurar a integração com o conjunto de relatórios de mapeamento de guia do Adobe Analytics, eVars e eventos de sucesso](assets/analytics_connnector_11.png)

1. Na categoria **[!UICONTROL Events]** , mapeie os dez **[!UICONTROL Success events]** configurados no [!DNL Adobe Analytics].

1. Clique em **[!UICONTROL Submit]** ao concluir. O Adobe Campaign criará uma **[!UICONTROL Data source]**, **[!UICONTROL Calculated metrics]**, **[!UICONTROL Remarketing segments]** e **[!UICONTROL Classifications]** no **[!UICONTROL Report Suite]** do Analytics mapeado.

   Quando essa sincronização entre [!DNL Adobe Analytics] e o Adobe Campaign for concluída, você poderá fechar a janela.

1. As configurações podem ser exibidas na guia **[!UICONTROL Data Settings]** da janela **[!UICONTROL Configure Analytics integration]**.

   O botão **[!UICONTROL Sync]**, [!DNL Adobe Campaign] sincronizará as alterações de nome feitas no [!DNL Adobe Analytics]. Se o componente for excluído no [!DNL Adobe Analytics], o componente será tachado no [!DNL Adobe Campaign] ou exibido com uma mensagem **não encontrada**.

   ![Guia Configurações de Dados listando eVars de integração, eventos e classificações com o botão Sincronizar](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > Não é possível adicionar ou remover segmentos nesta versão do Campaign v8.

1. Na **[!UICONTROL External account]**, clique no link **[!UICONTROL Enrich the formula...]** para alterar a fórmula de cálculo de URL para especificar as informações de integração da ferramenta de análise da Web (IDs de campanha) e os domínios dos sites cuja atividade deve ser rastreada.

   ![Conta externa com o link Enriquecer a fórmula realçado](assets/analytics_connnector_13.png)

1. Especifique o(s) nome(s) de domínio dos sites.

   ![Enriquecimento da fórmula de cálculo da caixa de diálogo de URLs rastreadas com o campo Domínio(s)](assets/analytics_connnector_14.png)

1. Clique em **[!UICONTROL Next]** e verifique se os nomes de domínio foram salvos.

   ![Editor de fórmulas de cálculo com a opção Sobrecarregar a fórmula e o script de rastreamento](assets/analytics_connnector_15.png)

1. Se necessário, você deve sobrecarregar a fórmula de cálculo. Para fazer isso, marque a caixa e edite a fórmula diretamente na janela.

   >[!IMPORTANT]
   >
   >Esse modo de configuração está reservado para usuários especialistas: qualquer erro nessa fórmula pode resultar na interrupção das entregas de email.

1. A guia **[!UICONTROL Advanced]** permite configurar ou modificar mais configurações técnicas.

   * **[!UICONTROL Lifespan]**: permite especificar o atraso (em dias) após o qual os eventos da Web são recuperados no Adobe Campaign por workflows técnicos. Padrão: 180 dias.
   * **[!UICONTROL Persistence]**: permite especificar o período durante o qual todos os eventos da Web (uma compra, por exemplo) podem ser atribuídos a uma campanha de re-marketing. Padrão: 7 dias.

>[!NOTE]
>
>Se estiver usando várias ferramentas de medição de público-alvo, você pode selecionar **[!UICONTROL Other]** na lista suspensa **[!UICONTROL Partners]** ao criar a conta externa. Você só pode fazer referência a uma conta externa nas propriedades de entrega: será necessário adaptar a fórmula de URLs rastreadas adicionando os parâmetros esperados pela Adobe e todas as outras ferramentas de medição usadas.

## Fluxo de trabalho técnico de processos de análise da web {#technical-workflows-of-web-analytics-processes}

A troca de dados entre o Adobe Campaign e o Adobe Analytics é realizada por um workflow técnico que é executado como uma tarefa em segundo plano.

Este fluxo de trabalho está disponível na árvore do Campaign Explorer, na pasta **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]** > **[!UICONTROL Web analytics process]**.

![O Web Analytics processa o fluxo de trabalho técnico com etapas de envio de sinal, cálculo delta e indicador](assets/webanalytics_workflows.png)

O fluxo de trabalho **[!UICONTROL Sending of indicators and campaign attributes]** permite enviar indicadores de campanha de email via Adobe Campaign para o [!DNL CX Enterprise] usando o Adobe Analytics Connector. Esse fluxo de trabalho é acionado às 4:00 AM todos os dias e pode levar 24 horas para que os dados sejam enviados ao Analytics.

Observe que esse fluxo de trabalho não deve ser reiniciado ou todos os dados anteriores podem distorcer os resultados do Analytics.

Os indicadores envolvidos são:

* **[!UICONTROL Messages to deliver]** (@toDeliver)
* **[!UICONTROL Processed]** (@processed)
* **[!UICONTROL Success]** (@success)
* **[!UICONTROL Total count of opens]** (@totalRecipientOpen)
* **[!UICONTROL Recipients who have opened]** (@recipientOpen)
* **[!UICONTROL Total number of recipients who clicked]** (@totalRecipientClick)
* **[!UICONTROL People who clicked]** (@personClick)
* **[!UICONTROL Number of distinct clicks]** (@recipientClick)
* **[!UICONTROL Opt-Out]** (@optOut)
* **[!UICONTROL Errors]** (@error)

>[!NOTE]
>
>Os dados enviados são o delta baseado no último instantâneo que pode levar a valores negativos nos dados de métrica.

Os atributos enviados são os seguintes:

* **[!UICONTROL Internal name]** (@internalName)
* **[!UICONTROL Label]** (@label)
* **[!UICONTROL Label]**(operation/@label): somente se o pacote do **Campaign** estiver instalado
* **[!UICONTROL Nature]**(operation/@nature): somente se o pacote do **Campaign** estiver instalado
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Contact date]** (scheduling/@contactDate)

## Rastrear entregas {#tracking-deliveries-in-adobe-campaign}

Para que o [!DNL CX Enterprise] possa rastrear a atividade nos sites, depois que a entrega é enviada pelo Adobe Campaign, é necessário fazer referência ao conector correspondente nas propriedades de entrega. Para fazer isso, siga as etapas abaixo:

1. Abra a entrega da campanha a ser rastreada.

   ![Entrega de email em um fluxo de trabalho de campanha com uma seta para o botão Propriedades da entrega](assets/webanalytics_delivery_properties_003.png)

1. Abra as propriedades da entrega.
1. Acesse a guia **[!UICONTROL Web Analytics]** e selecione a conta externa criada anteriormente. Consulte [Configurar a conta externa no Adobe Campaign](#external-account-ac).

   ![Guia Web Analytics de propriedades de entrega com a lista de contas do Web Analytics mostrando a integração com o Adobe Analytics](assets/webanalytics_delivery_properties_002.png)

1. Agora você pode enviar a entrega e acessar o respectivo relatório no Adobe Analytics.


## Criar uma campanha de re-marketing {#create-a-re-marketing-campaign}

Para preparar sua campanha de re-marketing, basta criar modelos de entrega para campanhas do tipo re-marketing. Em seguida, configure sua campanha de re-marketing e a vincule a um segmento. Cada segmento deve ter uma campanha de re-marketing diferente.

As campanhas re-marketing são iniciadas automaticamente quando o Adobe Campaign conclui a recuperação dos segmentos que analisam o comportamento das pessoas direcionadas pela campanha inicial. No caso de abandono do carrinho ou visualização do produto sem uma compra, um delivery é enviado aos recipients relacionados para que o site navegue para finalizar a compra.

O Adobe Campaign fornece templates do delivery personalizados que você pode usar ou basear para preparar campanhas.

1. No **[!UICONTROL Explorer]**, acesse a pasta **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]** da árvore do Adobe Campaign.
1. Duplique o modelo **[!UICONTROL Email delivery (re-marketing)]** ou os exemplos de modelo de re-marketing oferecidos pelo Adobe Campaign.
1. Personalize o modelo para atender às suas necessidades e salve.
1. Crie uma nova campanha e selecione o modelo **[!UICONTROL Re-marketing campaign]** na lista suspensa.
1. Clique no link **[!UICONTROL Configure...]** para especificar o segmento e o modelo de entrega vinculados à campanha.
1. Select a [conta externa](#external-account-ac) do Analytics e o segmento relacionado.
1. Selecione o modelo de entrega a ser usado para essa campanha de re-marketing e clique em **[!UICONTROL Finish]** para fechar a janela.
1. Clique em **[!UICONTROL OK]** para fechar a janela do Campaign.

O relatório **[!UICONTROL Re-marketing efficiency]** é acessado por meio da página de relatórios globais. Ele permite que você visualize o número de contatos convertidos (isto é, quem comprou algo) em relação ao número de abandonos do carrinho após a campanha de re-marketing do Adobe Campaign. A taxa de conversão é calculada por semana, mês ou desde o início da sincronização entre o Adobe Campaign e o Adobe Analytics.

**Tópicos relacionados**

* [Integração Campaign — Experience Cloud Triggers](ac-triggers.md)
