---
title: Usar blocos de personalização
description: Saiba como usar blocos de personalização integrados no conteúdo da mensagem
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 214ad693-d456-47ec-a9c8-199ba23c3d9c
TQID: 'https://experienceleague.adobe.com/741rGWSBuFksbOfXbuszEXq56DOI-Pfg8tEiHQLhQf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '718'
ht-degree: 36%
---
# Usar blocos de personalização{#personalization-blocks}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como inserir blocos de personalização internos e criar blocos personalizados para poder adicionar conteúdo dinâmico com uma renderização específica às suas entregas.

>[!ENDSHADEBOX]

Os blocos de personalização são conteúdos dinâmicos que contêm uma renderização específica que pode ser inserida em seus deliveries. Por exemplo, você pode adicionar um logotipo, uma mensagem de saudação ou um link para uma mirror page.

Para acessar blocos de conteúdo personalizados, navegue até o nó **[!UICONTROL Resources > Campaign Management > Personalization blocks]** do explorador. Os blocos de personalização internos estão listados em [Blocos de personalização internos](#ootb-personalization-blocks).

Você também pode definir novos blocos para otimizar a personalização dos deliveries. [Saiba mais](#create-custom-personalization-blocks).

## Inserir blocos de personalização {#insert-personalization-blocks}

Para inserir um bloco de personalização em uma mensagem, siga as etapas abaixo:

1. No editor de conteúdo do assistente de entrega, clique no ícone de personalização e selecione o menu **[!UICONTROL Include]**.
1. Select um bloco de personalização da lista ou clique no menu **[!UICONTROL Other...]** para acessar a lista completa.

   ![Incluir submenu no menu de personalização listando blocos, como Link para mirror page, com Outros... no final](assets/perso-content-block.png)

1. O bloco de personalização é então inserido como um script. Ele é adaptado automaticamente ao perfil do destinatário quando a personalização é gerada.
1. Navegue até a guia **[!UICONTROL Preview]** e selecione um destinatário para exibir o conteúdo deste bloco para um destinatário específico.

Você pode incluir o código-fonte de um bloco de personalização no conteúdo da entrega. Para fazer isso, selecione **[!UICONTROL Include the HTML source code of the block]** ao selecioná-lo.

## Blocos de personalização incorporados {#ootb-personalization-blocks}

Os blocos de personalização incorporados são:

* **[!UICONTROL Enabled by Adobe Campaign]**: insere o logotipo &quot;Habilitado pela Adobe Campaign&quot;.
* **[!UICONTROL Formatting function for proper nouns]**: gera a função JavaScript **[!UICONTROL toSmartCase]**, que coloca a primeira letra de cada palavra em maiúscula.
* **[!UICONTROL Greetings]**: insere saudações com o nome completo do destinatário, seguido por vírgula. Exemplo: “Olá, fulano,”.
* **[!UICONTROL Insert logo]**: insere um logotipo definido nas configurações de instância.
* **[!UICONTROL Link to mirror page]**: insere um link para a [mirror page](mirror-page.md). O formato padrão é: &quot;Caso não consiga visualizar esta mensagem corretamente, clique aqui.&quot;
* **[!UICONTROL Mirror page URL]**: insere a URL da mirror page, permitindo que os designers de entrega verifiquem o link.
* **[!UICONTROL Offer acceptance URL in unitary mode]**: insere uma URL que permite definir uma oferta para **[!UICONTROL Accepted]**. (Este bloco estará disponível se o módulo Interação estiver habilitado)
* **[!UICONTROL Registration confirmation]**: insere um link que permite confirmar a assinatura.
* **[!UICONTROL Registration link]**: insere um link de assinatura. Esse link é definido nas configurações da instância. O conteúdo padrão é: &quot;Para se registrar, clique aqui&quot;.
* **[!UICONTROL Registration link (with referrer)]**: insere um link de assinatura, permitindo identificar o visitante e a entrega. Esse link é definido nas configurações da instância.
* **[!UICONTROL Registration page URL]**: insere uma URL de assinatura
* **[!UICONTROL Style of content emails]** e **[!UICONTROL Notification style]**: geram um código que formata um email com estilos predefinidos do HTML.
* **[!UICONTROL Unsubscription link]**: insere um link que permite cancelar a inscrição de todas as entregas (incluir na lista de bloqueios). O conteúdo padrão associado é: &quot;Você está recebendo esta mensagem porque esteve em contato com ***nome da organização*** ou um afiliado. Para não receber mais mensagens de ***nome da organização*** clique aqui.&quot;

## Criar blocos de personalização personalizados {#create-custom-personalization-blocks}

>[!IMPORTANT]
>
>A versão 8.9.3 inclui uma atualização da lista de permissões de URL externa. Se um bloco de personalização personalizado referenciar um URL externo (por exemplo, uma imagem hospedada externamente), verifique se o domínio foi adicionado à lista de permissões aprovada da instância para que o recurso continue sendo carregado sem interrupção. Como administrador do Campaign, use o Painel de controle para adicionar e gerenciar URLs incluídos na lista de permissões. Consulte [Adicionar permissões de URL](https://experienceleague.adobe.com/pt-br/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} para ver as etapas.

Você pode definir novos blocos de conteúdo personalizado a serem inseridos no ícone de personalização.

Para criar um bloco de personalização, siga as etapas abaixo:

1. Navegue até a pasta **[!UICONTROL Resources > Campaign Management > Personalization blocks]** do explorador do Campaign.
1. Acima da lista de blocos internos, clique em **[!UICONTROL New]**.

   ![Lista de blocos de personalização no explorador do Campaign com uma seta no botão Novo](assets/perso-new-block.png)

1. Preencha as configurações do bloco de personalização:

   ![Novo formulário de bloco de personalização com Rótulo, Nome interno, Tipo de conteúdo e conteúdo de script para um link para opção de não participação](assets/perso-custom-block.png)

   * Insira o rótulo do bloco. Esse rótulo é exibido na janela de inserção do campo de personalização.
   * Select um tipo de conteúdo de **Entrega**.
   * Habilite a opção **[!UICONTROL Visible in the customization menus]** para tornar esse bloco acessível a partir do ícone de inserção do campo de personalização.
   * Se necessário, habilite a opção **[!UICONTROL The content of the personalization block depends upon the format]** para definir dois blocos diferentes para emails de HTML e Texto.
   * Insira o conteúdo (em HTML, texto, JavaScript etc.) do bloco de personalização e clique em **[!UICONTROL Save]**.

Depois de salvo, o novo bloco de personalização fica disponível no editor de delivery.

## Tutorial em vídeo {#personalization-blocks-video}

Saiba como criar blocos de conteúdo dinâmico e como usá-los para personalizar o conteúdo de sua entrega de email no vídeo a seguir.

>[!VIDEO](https://video.tv.adobe.com/v/3449011?captions=por_br&quality=12)
