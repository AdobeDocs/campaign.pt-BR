---
title: Parâmetros de email no Adobe Campaign
description: Saiba mais sobre as opções e configurações específicas do delivery de email no Adobe Campaign.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: ad75f01e-2c6c-4607-b15a-8870d399002a
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1084'
ht-degree: 34%
---
# Parâmetros de email {#email-parameters}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como selecionar formatos de mensagem, definir codificação de caracteres e habilitar o cancelamento de inscrição em lista com um clique, para que você possa exibir caracteres especiais corretamente e diminuir as taxas de reclamação, ajudando a proteger sua reputação.

>[!ENDSHADEBOX]

Esta seção apresenta as opções e os parâmetros disponíveis nas propriedades de delivery específicas para delivery de email.

## Usar Email Cco {#email-bcc}

Você pode configurar o Adobe Campaign para manter uma cópia dos emails enviados da sua plataforma. Esta opção está detalhada em [Enviar uma cópia de suas mensagens para um endereço CCO](email-bcc.md).

## Formatos de mensagem do Select {#selecting-message-formats}

Você pode alterar o formato das mensagens de email enviadas. Para fazer isso, edite as propriedades da entrega e clique na guia **[!UICONTROL Delivery]**.

![Guia Delivery das propriedades de entrega com a seção Formatos de email realçada e três opções de formato](assets/email-message-format.png)

Selecione o formato do email na seção inferior da janela:

* **[!UICONTROL Use recipient preferences]** (modo padrão)

  O formato da mensagem é definido de acordo com os dados armazenados no perfil do destinatário e armazenado por padrão no campo **[!UICONTROL email format]** (@emailFormat). Se um destinatário deseja receber mensagens em determinado formato, esse será o formato enviado. Se o campo não estiver preenchido, uma mensagem multipart-alternative será enviada (veja abaixo).

* **[!UICONTROL Let recipient mail client choose the most appropriate format]**

  A mensagem contém os dois formatos: texto e HTML. O formato exibido no recebimento depende da configuração do software de email do destinatário (multipart-alternative).

  >[!IMPORTANT]
  >
  >Essa opção inclui ambas as versões do documento. Portanto, reduz a taxa de transferência do delivery, pois o tamanho da mensagem é maior.

* **[!UICONTROL Send all messages in text format]**

  A mensagem é enviada em formato de texto. O formato HTML não será enviado, mas usado somente para a mirror page quando o destinatário clicar na mensagem.

<!--
>[!NOTE]
>
>For more on defining the email content, see [this section]().
-->

## Definir codificação de caracteres {#character-encoding}

Na guia **[!UICONTROL SMTP]** dos parâmetros da entrega, a seção **[!UICONTROL Character encoding]** permite definir uma codificação específica.

A codificação padrão é UTF-8. Se alguns dos provedores de email de seus destinatários não oferecerem suporte à codificação padrão UTF-8, você pode definir uma codificação específica para exibir corretamente os caracteres especiais aos destinatários dos seus emails.

Por exemplo, você deseja enviar um email contendo caracteres japoneses. Para garantir que todos os caracteres sejam exibidos corretamente para seus destinatários no Japão, é possível usar uma codificação que ofereça suporte aos caracteres japoneses em vez do padrão UTF-8.

Para fazer isso, selecione a opção **[!UICONTROL Force the encoding used for messages]** na seção **[!UICONTROL Character encoding]** e escolha uma codificação na lista suspensa que é exibida.

![Guia SMTP com Forçar a codificação usada para mensagens selecionadas e a lista suspensa Codificação aberta](assets/email-smtp-encoding.png)

## Gerenciar emails rejeitados {#managing-bounce-emails}

A guia **[!UICONTROL SMTP]** das propriedades de entrega também permite configurar a gestão de emails devolvidos.

* **[!UICONTROL Errors-to-address]**: por padrão, os emails devolvidos são recebidos na caixa de erro padrão da plataforma, mas você pode definir um endereço de erro específico para uma entrega.

* **[!UICONTROL Bounce address]**: você também pode definir outro endereço para o qual os emails devolvidos não processados são encaminhados. Esse endereço permite investigar os motivos para a rejeição quando os emails não puderam ser qualificados automaticamente pelo aplicativo.

Cada um desses campos pode ser personalizado usando o ícone dedicado. Saiba mais sobre campos de personalização em [Adicionar campos de personalização](personalization-fields.md).

![Guia SMTP com a seção Emails de rejeição realçada: Campos de endereço de erro e endereço de rejeição](assets/email-smtp-bounce.png)

Para obter mais informações sobre o gerenciamento de emails rejeitados, consulte [Qualificação de emails rejeitados](delivery-failures.md#bounce-mail-qualification).

## Ativar lista de um clique - cancelar inscrição {#one-click-list-unsubscribe}

O URL de um clique para cancelar a inscrição na lista é um link ou botão exibido ao lado das informações do remetente do email, que permite que os destinatários recusem instantaneamente suas listas de endereçamento com um único clique. <!--[Learn more](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html?lang=pt-BR#list-unsubscribe){target="_blank"}-->

Ele é exibido como um link **Cancelar inscrição** nas interfaces de email dos ISPs. Por exemplo:

![Linha de remetente do cliente de email com o link Cancelar inscrição exibido ao lado do endereço do remetente](assets/email-list-unsubscribe-example.png)

Adicionar um cabeçalho SMTP chamado List-Unsubscribe é obrigatório para garantir o gerenciamento ideal de deliverability e pode ser usado como uma alternativa ao ícone &quot;Relatar como SPAM&quot;. Na verdade, o uso dessa funcionalidade diminui as taxas de reclamação e ajuda a proteger sua reputação.

>[!IMPORTANT]
>
>Para exibir o URL de cancelamento de inscrição com um clique no cabeçalho do email, o cliente de email dos destinatários deve ser compatível com esse recurso.

Para habilitar esta funcionalidade, selecione a opção **[!UICONTROL Addition of One-click List-Unsubscription Header]** na guia **[!UICONTROL SMTP]** das propriedades de entrega.

>[!NOTE]
>
>Essa opção está habilitada por padrão.

A guia ![SMTP com a seção Lista de Cancelamento de Inscrição com Um Clique e a opção de cabeçalho selecionada por padrão](assets/email-smtp-list-unsubscribe.png)

<!--
>[!WARNING]
>
>If you uncheck this option in the delivery template, it will still be enabled by default in the deliveries created from this template. You need to enable the option again at the delivery level.
-->

Dependendo do cliente de email e do método que estão usando para executar a recusa, clicar no link **Cancelar inscrição** no cabeçalho do email poderá ter o seguinte impacto:

* Se o cliente de email estiver usando o método List-Unsubscribe **de um clique**, o destinatário será recusado diretamente.

  >[!NOTE]
  >
  >Principais ISPs, como Google e Yahoo! estão exigindo que os remetentes cumpram o **One-Click List-Unsubscribe**.

* Se o cliente de email não oferecer suporte ao One-Click List-Unsubscribe, ainda será possível usar o método **&quot;mailto&quot;** List-Unsubscribe, que envia um email preenchido previamente para o endereço de cancelamento de inscrição especificado no cabeçalho do email.

  Você pode definir o endereço explicitamente no cabeçalho ou usar um endereço dinâmico (por exemplo, usando &lt;%=errorAddress%> ou a opção &#39;NmsEmail_DefaultErrorAddr&#39;) que pode ser definido por meio do assistente de implantação.

>[!NOTE]
>
>Você também pode definir manualmente os métodos [List-Unsubscribe](https://experienceleague.adobe.com/pt-br/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#one-click-list-unsubscribe){target="_blank"} e [&quot;mailto&quot; List-Unsubscribe](https://experienceleague.adobe.com/pt-br/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#mailto-list-unsubscribe){target="_blank"} com um clique. As etapas detalhadas estão descritas no [Guia de práticas recomendadas de capacidade de entrega](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html?lang=pt-BR#list-unsubscribe){target="_blank"} da Experience Cloud.


## Adicionar cabeçalhos SMTP {#adding-smtp-headers}

É possível adicionar cabeçalhos SMTP às entregas Para fazer isso, use a seção relevante da guia **[!UICONTROL SMTP]** na entrega.

O script inserido nessa janela deve referenciar um cabeçalho por linha no seguinte formulário: **nome:value**.

Os valores são codificados automaticamente se necessário.

>[!IMPORTANT]
>
>Adicionar um script para inserir cabeçalhos SMTP adicionais é apenas para usuários avançados.
>
>A sintaxe desse script deve estar em conformidade com os requisitos desse tipo de conteúdo: não há espaço não utilizado, nenhuma linha vazia, etc.

![Guia SMTP com a área de script de cabeçalhos SMTP adicionais realçada, usando o formato de nome:value](assets/email-smtp-headers.png)


## Gerar mirror page {#generating-mirror-page}

A mirror page é uma página HTML acessível online através de um navegador da Web. Seu conteúdo é idêntico ao email. Pode ser útil se seus recipients estiverem enfrentando problemas de renderização ou imagens com falha ao tentar exibir seu email na caixa de entrada.

Saiba como inserir um link para a mirror page em [Adicionar um link para a mirror page](mirror-page.md)
