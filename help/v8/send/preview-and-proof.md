---
title: Pré-visualizar e testar o email
description: Saiba como validar seu delivery antes de enviar
feature: Personalization
role: User
level: Beginner
exl-id: 5b9fa90c-c23e-47a7-b2ca-de75da4da2ab
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uVVmB-6U7nTrC0ypEHAINNtp5tcE0gr8ambKwDK56ls'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 17%
---
# Pré-visualizar e testar o email {#preview-test}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como pré-visualizar conteúdo de email, definir recipients de prova, enviar provas e definir propriedades de prova para poder detectar possíveis erros no conteúdo da mensagem ou nas configurações de personalização.

>[!ENDSHADEBOX]

Depois que o conteúdo da mensagem for definido, você poderá usar perfis de teste para pré-visualizá-la e testá-la. Se você inseriu [conteúdo personalizado](personalize.md), é possível verificar como esse conteúdo é exibido na mensagem, usando os dados do perfil de teste. Além disso, para detectar possíveis erros no conteúdo da mensagem ou nas configurações de personalização, envie provas para perfis de teste. Uma prova deve ser enviada sempre que uma alteração for feita, para validar o conteúdo mais recente.

## Visualização do conteúdo {#preview-content}

Antes de enviar provas, uma prática recomendada é verificar o conteúdo da mensagem na seção de pré-visualização da janela de delivery.

Para visualizar o conteúdo da mensagem, siga as etapas abaixo:

1. Navegue até a guia **Visualização** da entrega.
1. Clique no botão **[!UICONTROL Test personalization]** para selecionar um perfil para preencher os dados de personalização. Você pode escolher um recipient específico no banco de dados, um seed address ou selecionar um perfil do público-alvo, caso ele já tenha sido definido. Você também pode verificar o conteúdo sem personalização.

   ![Testar menu de personalização na guia de Visualização: Recipient, A seed address, População do público-alvo de entrega, Sem personalização](assets/test-personalization.png)

1. A pré-visualização é gerada para que você possa verificar a renderização da mensagem. Na pré-visualização da mensagem, os elementos personalizados são substituídos pelos dados do perfil de teste selecionado.

   ![Visualização de email com o assunto e cabeçalho personalizados com o nome do perfil de teste selecionado](assets/test-personalization-with-a-recipient.png)

1. Select outros perfis de teste para pré-visualizar a renderização de email para cada variante da mensagem.

## Enviar provas {#send-proofs}

Para entregas de email, é possível enviar provas para validar o conteúdo da mensagem. O envio de provas permite verificar o link de opção de não participação, a mirror page e quaisquer outros links, validar a mensagem, verificar a exibição das imagens, detectar possíveis erros etc. Você também pode verificar o seu design e a renderização em diferentes dispositivos.

Uma prova é uma mensagem específica que permite testar uma mensagem antes de enviá-la ao público-alvo principal. Os destinatários da prova são responsáveis pela aprovação da mensagem: renderização, conteúdo, configurações de personalização, configuração.

### Destinatários de prova {#proofs-recipients}

O target de prova pode ser definido no template de delivery ou específico para um delivery. Em ambos os casos, navegue até a tela de definição de destino no link **[!UICONTROL To]** e selecione a guia **[!UICONTROL Target of the proofs]**.

![Caixa de diálogo de destino do Select, Guia Target da prova, com o menu suspenso Modo de direcionamento e o botão Adicionar](assets/target-of-proofs.png)

O tipo de destino de prova está selecionado na lista suspensa **[!UICONTROL Targeting mode]**.

* Use a opção **[!UICONTROL Definition of a specific proof target]** para selecionar recipients no banco de dados como o target da prova.
* Use a opção **[!UICONTROL Substitution of the address]** para inserir endereços de email e usar os dados do recipient de destino para validar o conteúdo. Os endereços de substituição podem ser inseridos manualmente ou selecionados na lista suspensa. A [enumeração](../config/enumerations.md) associada é **Endereço de substituição (rcpAddress)**.

  Por padrão, a substituição é executada aleatoriamente, mas você pode selecionar um recipient específico do público-alvo principal, por meio do ícone **[!UICONTROL Detail]**.

  ![Substituição do modo de endereço listando endereços de prova, com o ícone Detalhe usado para selecionar um perfil específico](assets/target-of-proofs-substitution-details.png){width="800"}

  Escolha a opção **[!UICONTROL Select a profile (must be included in the target)]** e selecione um recipient.

  ![Caixa de diálogo de destinatário de prova stand-in com a Select: uma opção de perfil e um destinatário escolhido da lista](assets/target-of-proofs-substitution.png){width="800"}


* Use a opção **[!UICONTROL Seed addresses]** para usar seed addresses como target de prova. Esses endereços podem ser importados de um arquivo ou inseridos manualmente.

  >[!NOTE]
  >
  >Os seed addresses não pertencem à tabela de recipient padrão (nms:recipient), pois são criados em uma tabela separada. Se a tabela de recipients é estendida com novos dados, a tabela de seed addresses também deverá ser ampliada, assim como os mesmos dados.

  Saiba mais sobre seed addresses em [Criar perfis de teste no Campaign](../audiences/test-profiles.md).

* Use a opção **[!UICONTROL Specific target and Seed addresses]** para combinar seed addresses e endereços de email específicos. As configurações relacionadas serão então definidas em duas sub-guias separadas.

### Enviar uma prova {#proofs-send}

Para enviar provas de mensagem, siga as etapas abaixo:

1. Na tela de definição da mensagem, clique no botão **[!UICONTROL Send a proof]**.
1. Na janela **[!UICONTROL Send a proof]**, verifique os recipients da prova.
1. Clique em **[!UICONTROL Analyze]** para iniciar a preparação da mensagem de prova.

   ![Enviar uma janela de prova com endereços de substituição e o log de análise de entrega em execução após clicar em Analisar](assets/send-proof-analyze.png){width="800"}

1. Quando a preparação da entrega for concluída, use o **[!UICONTROL Confirm delivery]** para começar a enviar mensagens de prova.

Navegue até a guia **[!UICONTROL Audit]** da entrega para verificar a entrega de cópias de prova.

É recomendável enviar provas após cada modificação no conteúdo da mensagem.

>[!NOTE]
>
>Na prova enviada, o link para a mirror page não está ativo. Ele só é ativado nas mensagens finais.

### Propriedades da prova {#proofs-properties}

As propriedades de prova são definidas na guia **[!UICONTROL Advanced]** da janela de propriedades de entrega. Navegue até o link **[!UICONTROL Proof properties...]** para definir os parâmetros e o rótulo das provas. Você pode optar por manter:

* Endereços duplicados na prova
* endereços ➡ Incluídos na lista de bloqueios na prova
* Endereços em quarentena na prova

Por padrão, as mensagens de prova são identificadas pela menção `Proof #N` no assunto, onde `N` é o número de prova. Esse número é incrementado a cada análise de delivery de prova. Você pode alterar o prefixo `proof`, conforme necessário.

![Caixa de diálogo Propriedades de prova da guia Avançado com opções de prova e o campo Prefixo do rótulo definido como Prova](assets/proof-parameters.png){width="800"}


## Vídeo tutorial {#video-proof}

Saiba como enviar e validar uma prova para uma entrega de email.

>[!VIDEO](https://video.tv.adobe.com/v/3447004?captions=por_br)
