---
product: campaign
title: Fóruns de discussão
description: Saiba como usar os fóruns de discussão do Campaign
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: c2336507-beea-4ddb-aa8c-1ec591eb5683
TQID: 'https://experienceleague.adobe.com/I855vY4L1Lz8qBtecg-bvTf-Rh2ci6Wd8MCsKJ7UqVo'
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
subfeature_v2:
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 39%
---
# Fóruns de discussão{#discussion-forums}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como acessar e publicar em um fórum, inscreva-se nele para receber um email de notificação sempre que uma mensagem for postada e solucione problemas de entrega de notificação.

>[!ENDSHADEBOX]

Os operadores do Adobe Campaign podem usar fóruns de discussão para compartilhar informações. Os seguintes elementos têm seu próprio fórum: planos, programas, campanhas, recursos de marketing, simulações, estoques. Cada operador também tem um fórum pessoal. Todas as discussões são públicas, mesmo em fóruns pessoais.

Os operadores podem se inscrever em um fórum para receber um email de notificação sempre que uma mensagem for postada.

## Acessar um fórum {#accessing-a-forum}

Para acessar um fórum, navegue até um painel e clique no link **[!UICONTROL Forum]** no canto superior direito.

![Painel de campanha com uma seta apontando para o link do Fórum e a lista de discussões.](assets/mrm-forum-icon.png)

As mensagens e suas respostas são mostradas da mais nova para a mais antiga.

Para iniciar um novo thread, clique no botão **[!UICONTROL Add a discussion]** no canto superior direito. A caixa **[!UICONTROL Discussion forum]** aparecerá (veja abaixo).

![Caixa de diálogo do fórum de discussão com Assunto, Mensagem, Operador para notificar, Anexar um documento e Criar a mensagem.](assets/mrm-forum-new-thread.png)


Insira o texto no campo **[!UICONTROL Message]** e um título de discussão no campo **[!UICONTROL Subject]**.

Os operadores que já postaram uma mensagem neste fórum são notificados por padrão. Você pode selecionar um operador adicional para notificar. Para notificar vários operadores, selecione um grupo de operadores.

Você pode adicionar um anexo à mensagem, usando o botão **[!UICONTROL Browse...]**. O anexo também será incluído no e-mail de notificação. Os anexos só podem ser enviados individualmente: para enviar vários arquivos, é necessário compactá-los em um arquivo .zip.

>[!CAUTION]
>
>Assim que a mensagem for postada no fórum, ela não poderá mais ser alterada ou excluída.

## Postar no fórum pessoal de um operador {#posting-to-the-personal-forum-of-an-operator}

Você pode postar uma mensagem no fórum de um operador. Os fóruns pessoais são públicos e todos os operadores podem ver sua mensagem. O operador recebe uma notificação por e-mail sempre que alguém postar em seu fórum pessoal.

Para acessar o fórum de um operador, você pode:

* Navegue até a pasta **[!UICONTROL Administration > Access management > Operators]** do explorador do Campaign, selecione o operador para abrir seu painel e clique no link **[!UICONTROL Forum]** no canto superior direito.
* Encontre o nome do operador na interface do usuário do Adobe Campaign (por meio de uma mensagem publicada no fórum por este operador, uma tarefa atribuída a ele) e clique nela para acessar o painel do operador.

## Assinar um fórum {#subscribing-to-a-forum}

A inscrição em um fórum permite seguir todas as discussões. Depois de se inscrever, você receberá uma notificação por e-mail sempre que uma mensagem for postada no fórum.

Para responder a uma mensagem, clique no corpo do e-mail e, em seguida, faça login na interface da Web do Adobe Campaign.

* Para se inscrever em um fórum, clique no botão **[!UICONTROL Follow discussions]** na seção superior direita acima da lista de mensagens.

  A seção fica azul e mostra que está inscrito no fórum.

* Para cancelar a inscrição de um fórum, clique no botão **[!UICONTROL Unsubscribe]**.

* O painel pessoal lista os fóruns inscritos. Clique no link **[!UICONTROL Subscription to discussion forums]** para exibir a lista e, em seguida, clique no item que lhe interessa para acessar seu fórum.

  ![Painel de operador com a lista de fóruns de Assinaturas para discussão destacada.](assets/forum-subscribed.png)


## Solução de problemas de entrega de notificação {#checking-notification-delivery}

Se os operadores inscritos em um fórum não receberem notificações conforme esperado:

* Verifique se os endereços de email estão inseridos nos perfis de operador.
* Navegue até a pasta **[!UICONTROL Administration > Production > Technical workflows > Campaign processes]** do explorador do Campaign e verifique se o fluxo de trabalho **[!UICONTROL Jobs in discussion forums]** foi iniciado sem erros.
* Verifique os logs do delivery:

  * Na página inicial do Adobe Campaign, navegue até **[!UICONTROL Campaigns > Navigation > Deliveries]** e abra a entrega de **[!UICONTROL Discussion forum notification]**.
  * No explorador do Campaign, navegue até **[!UICONTROL Administration > Production > Objects created automatically > Technical deliveries > Workflow notifications]** e clique em **[!UICONTROL Discussion forum notifications]**.

  Na caixa **[!UICONTROL Discussion forum notifications]**, os logs da entrega são encontrados na guia **[!UICONTROL Edit > Delivery]**. Também é possível visualizá-los nas guias **[!UICONTROL Tracking > Log]** e **[!UICONTROL Exclusion causes]**.
