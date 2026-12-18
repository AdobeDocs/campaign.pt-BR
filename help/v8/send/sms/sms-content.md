---
title: Definir e personalizar o conteúdo do SMS
description: Saiba como definir e personalizar o conteúdo de uma entrega de SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '362'
ht-degree: 22%
---
# Definir o conteúdo do SMS {#sms-content}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como inserir texto SMS, inserir campos de personalização e visualizar a mensagem selecionando um destinatário para verificar suas configurações de personalização.

>[!ENDSHADEBOX]

Para configurar o conteúdo do delivery de SMS:

1. Insira o conteúdo da mensagem na guia **[!UICONTROL Text content]**.

   ![Guia de conteúdo de texto da entrega de SMS com o texto da mensagem inserido](assets/sms_content.png){zoomable="yes"}

1. Você pode personalizar a mensagem inserindo campos de personalização (por exemplo, adicionando o nome) ou inserindo blocos de personalização predefinidos (por exemplo, adicionando saudações). Clique no botão de personalização para adicionar estes:

   ![Menu do Personalization aberto no conteúdo de texto do SMS com submenu Destinatário mostrando o Nome e outros campos](assets/sms_perso.png){zoomable="yes"}

   Por exemplo, depois de clicar em **[!UICONTROL Recipient]** > **[!UICONTROL First name]**, o conteúdo do SMS é atualizado com o campo de personalização, conforme abaixo:

   ![Conteúdo de texto SMS com o campo de personalização de nome inserido na mensagem](assets/sms_perso_recipient.png){zoomable="yes"}

   Saiba mais sobre a personalização no Adobe Campaign em [Introdução à personalização](../personalize.md).

1. Você pode visualizar o conteúdo da entrega na guia **[!UICONTROL Preview]**. Para verificar suas configurações de personalização, clique na lista suspensa **[!UICONTROL Test personalization]** e selecione um recipient.

   ![Guia Visualizar do SMS com o menu suspenso de Personalização de teste aberto para selecionar um destinatário](assets/sms_preview.png){zoomable="yes"}

   Você pode verificar a pré-visualização do SMS com a personalização:

   ![Visualização de SMS com o nome substituído pelo valor do destinatário, mostrado como texto e em um modelo de telefone](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* As mensagens SMS são limitadas a um comprimento de 160 caracteres, se a página de código Latin-1 (ISO-8859-1) for usada. Se a mensagem for gravada em Unicode, não deverá exceder 70 caracteres. Alguns caracteres especiais podem afetar o comprimento da mensagem. Para obter mais informações sobre comprimento de mensagem, consulte a seção [Transliteração de caracteres SMS](smpp-external-account.md#smpp-channel-settings).
>
>* Quando campos de personalização ou campos de conteúdo condicional estão presentes, o tamanho da mensagem varia de um destinatário para outro. O comprimento da mensagem deve ser avaliado quando a personalização for realizada.
>
>*Quando você inicia a análise, o comprimento das mensagens é verificado e um aviso é exibido no caso de excedente.

Depois de criar o conteúdo da sua entrega, você pode [selecionar seu público-alvo](sms-audience.md).
