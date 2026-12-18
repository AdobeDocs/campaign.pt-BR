---
title: Enviar uma cópia de suas mensagens para um endereço CCo
description: Saiba como ativar o email Cco no Adobe Campaign
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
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
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 1%
---
# Enviar uma cópia de suas mensagens para um endereço CCo {#bcc}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como habilitar o email Cco em um modelo de entrega e siga as medidas de proteção para que você possa manter uma cópia dos emails enviados em um endereço CCO, onde um sistema externo possa processá-los e arquivá-los.

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## Sobre email Cco {#gs-bcc}

Você pode configurar o Adobe Campaign para manter uma cópia dos emails enviados da sua plataforma. Essa opção permite enviar mensagens para um endereço de email Cco dedicado (Cópia oculta), de onde elas podem ser processadas e arquivadas usando um sistema externo.

>[!CAUTION]
>
>Por motivos de privacidade, os emails com CCO devem ser processados por um sistema de arquivamento capaz de armazenar informações de identificação pessoal (PII) seguras.

O próprio Adobe Campaign não gerencia arquivos arquivados. Os arquivos .eml correspondentes aos emails enviados podem ser transferidos para um servidor remoto, como um servidor de email SMTP.

O destino do arquivamento é o endereço de email CCO de sua escolha, que permanecerá invisível para os recipients do delivery. Depois que o endereço de email de CCO for definido, você deverá habilitar a opção dedicada no nível do [modelo de entrega](create-templates.md).

>[!NOTE]
>
>Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"} para comunicar o endereço de email CCO a ser usado para arquivamento.

## Habilitar email Cco {#enable-bcc}

Para habilitar o CCO para um [modelo de entrega](create-templates.md) específico, siga as etapas abaixo:

1. No explorador do Campaign, navegue até a pasta de templates do delivery. Por padrão, os modelos de entrega são armazenados na pasta **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Delivery templates]**.
1. Edite o template do delivery a ser atualizado com Cco.
1. Clique no botão **[!UICONTROL Properties]**.
1. Na guia **[!UICONTROL Delivery]**, marque a opção **[!UICONTROL Email BCC with Enhanced MTA]**.

   ![Guia Entrega de propriedades de entrega com a opção Email Cco com Momentum aprimorada realçada](assets/email-bcc.png)

1. Clique em **[!UICONTROL Ok]** para confirmar.

Uma cópia de todas as mensagens enviadas para cada delivery com base nesse modelo será enviada para o endereço Cco de email que foi configurado para sua plataforma.

## Medidas de proteção e recomendações {#recommendations-bcc}

Ao usar o Cco de email com o Adobe Campaign, as seguintes medidas de proteção e recomendações se aplicam:

* Você só pode usar um endereço de email CCO.

* Verifique se o endereço CCo tem capacidade de recepção suficiente para arquivar todos os emails enviados.

* A Cco de email <!--with Enhanced MTA--> é entregue ao endereço de email de CCO antes de ser entregue aos destinatários, o que pode resultar no envio de mensagens de CCO, mesmo que as entregas originais possam ter sido rejeitadas. Para obter mais informações sobre rejeições, consulte [Entender as falhas de entrega](delivery-failures.md).

* Emails enviados para o endereço CCo não devem ser abertos nem clicados, pois essas atividades são consideradas no **[!UICONTROL Total opens]** e **[!UICONTROL Clicks]** da análise de envio, o que pode causar erros de cálculo.

<!--Only successfully sent emails are taken in account, bounces are not.-->
