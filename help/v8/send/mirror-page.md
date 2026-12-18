---
title: Adicionar um link para a mirror page
description: Saiba como adicionar e gerenciar o link para a mirror page
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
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
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '525'
ht-degree: 46%
---
# Link para a mirror page {#mirror-page}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como adicionar um link à mirror page, gerenciar sua geração e verificá-la para um destinatário, para que você possa permitir que os usuários vejam seu email online se tiverem problemas de renderização ou imagens corrompidas em sua caixa de entrada.

>[!ENDSHADEBOX]

## Sobre a mirror page {#about-mirror-page}

A mirror page é uma versão online do seu email.

Embora a maioria dos clientes de email renderize imagens sem problemas, algumas predefinições podem evitar a exibição de imagens por motivos de segurança. Os usuários podem navegar até a mirror page de um email. Por exemplo, se estiverem enfrentando problemas de renderização ou imagens quebradas ao tentar exibi-la em sua caixa de entrada. Também é recomendável fornecer uma versão online por motivos de acessibilidade ou incentivar o compartilhamento em redes sociais.

A mirror page gerada pelo Adobe Campaign contém todos os dados de personalização.

![amostra de mirror link](assets/mirror-page-link.png){width="600"}

## Adicionar um link para a mirror page {#link-to-mirror-page}

Inserir um link para a mirror page é uma boa prática. Esse link pode ser, por exemplo, &quot;Exibir este email em seu navegador&quot; ou &quot;Leia online&quot;. Geralmente, ele está localizado no cabeçalho ou no rodapé do email.

No Adobe Campaign, você pode inserir um link para a mirror page no conteúdo do email usando o **bloco de personalização** dedicado. O bloco de personalização do **Link integrado para a mirror page** insere o seguinte código no conteúdo do email: `<%@ include view='MirrorPage' %>`.

![Menu de personalização do editor de email com Incluir e Vincular à mirror page selecionado](assets/mirror-page-insert.png){width="800"}


Para obter mais informações sobre como inserir blocos de conteúdo de personalização, consulte [Blocos de personalização](personalization-blocks.md).

## Gerenciar a geração da mirror page {#mirror-page-generation}

Por padrão, a mirror page é gerada automaticamente pelo Adobe Campaign se o conteúdo do email não estiver vazio e se contiver um link para a mirror page (também conhecida como Mirror link).

Você pode controlar o modo de geração da mirror page de email. As opções estão disponíveis nas propriedades de entrega. Para acessar essas opções:

1. Navegue até a guia **[!UICONTROL Validity]** das propriedades de email.
1. Na seção **Gerenciamento da mirror page**, verifique a lista suspensa **[!UICONTROL Mode]**.

![Guia Validade com a lista suspensa Modo de gerenciamento de página espelhada listando quatro opções de geração](assets/mirror-page-generation.png){width="800"}

Além do modo padrão, as seguintes opções estão disponíveis:

* **[!UICONTROL Force the generation of the mirror page]**: use esse modo para gerar a mirror page mesmo se nenhum link para a mirror page for inserido na entrega.
* **[!UICONTROL Do not generate the mirror page]**: use esse modo para evitar a geração de uma mirror page, mesmo se o link estiver presente na entrega.
* **[!UICONTROL Generates a mirror page accessible using only the message identifier]**: quando o link da mirror page não estiver presente no conteúdo do email, use essa opção para habilitar o acesso ao conteúdo da mirror page, na janela de log da entrega, conforme detalhado abaixo.

## Verificar se há um destinatário na mirror page {#mirror-page-access}

É possível acessar o conteúdo da mirror page para um recipient específico de um delivery, com dados de personalização.

Para acessar essa mirror page:

1. Depois que a entrega for enviada, abra-a e navegue até a guia **[!UICONTROL Delivery]**.

1. Select um recipient e clique no link **[!UICONTROL Display the mirror page for this message...]**.

   ![Logs de entrega com um log selecionado e a opção Exibir a mirror page deste link de mensagem na parte inferior esquerda](assets/mirror-page-display.png){width="800"}

   A mirror page é exibida em uma tela dedicada, com dados de personalização para o recipient selecionado.
