---
title: Trabalhar com o Campaign e o Adobe Target
description: Saiba como trabalhar com o Campaign e o Adobe Target
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1285'
ht-degree: 42%
---
# Trabalhar com o Campaign e o Adobe Target

>[!BEGINSHADEBOX]

**Nesta página:** saiba como inserir uma imagem dinâmica do Adobe Target, criar ofertas e públicos de redirecionamento e criar uma Atividade de Direcionamento de Experiência para exibir uma versão dinâmica do conteúdo quando um destinatário abrir um email.

>[!ENDSHADEBOX]

Conecte o Campaign e o Target para incluir uma oferta do Adobe Target em uma entrega de email do Adobe Campaign.

Essa integração ajuda a implementar os casos de uso da seguinte maneira: quando um recipient abre um email enviado pelo Adobe Campaign, uma chamada para o Adobe Target permite exibir uma versão dinâmica do conteúdo. Essa versão dinâmica é calculada, dependendo das regras especificadas anteriormente ao criar o email.

>[!NOTE]
>* A integração só oferece suporte a imagens estáticas. Os outros tipos de conteúdo não podem ser personalizados.
>
>* Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support) para implementar os acionadores da Experience Cloud com o Campaign.

Os seguintes tipos de dados podem ser usados pelo Adobe Target:

* Dados do banco de dados do Adobe Campaign
* Segmentos vinculados à ID de visitante no Adobe Target, somente se os dados usados não estiverem sujeitos a limitações legais
* Dados do Adobe Target: agente do usuário, endereço IP, dados de geolocalização

## Inserir conteúdo dinâmico

No exemplo abaixo, você aprenderá a integrar **uma oferta dinâmica** do Adobe Target a um email do Adobe Campaign.

Queremos criar uma mensagem com uma imagem que será alterada dinamicamente de acordo com o país do recipient. Os dados são enviados com cada solicitação mbox e dependem do endereço IP do visitante.

Neste e-mail, queremos que uma das imagens varie dinamicamente de acordo com as seguintes experiências do usuário:

* O e-mail é aberto na França.
* O e-mail é aberto nos Estados Unidos.
* Se nenhuma dessas condições se aplicar, uma imagem padrão será exibida.

![Variantes de email por público-alvo: o padrão mostra um avião, o francês Torre Eiffel, o americano Estátua da Liberdade](assets/target_4.png)

As seguintes etapas precisam ser realizadas no Adobe Campaign e no Adobe Target:

1. [Inserir a oferta dinâmica em um email](#inserting-dynamic-offer)
1. [Criar ofertas de redirecionamento](#create-redirect-offers)
1. [Criar públicos-alvo](#audiences-target)
1. [Criar uma atividade de direcionamento de experiência](#creating-targeting-activity)
1. [Pré-visualizar e enviar a mensagem](#preview-send-email)

### Inserir a oferta dinâmica em um email {#inserting-dynamic-offer}

No Adobe Campaign, defina o público-alvo e o conteúdo do seu email. É possível inserir uma imagem dinâmica do Adobe Target.

Para fazer isso, especifique o URL da imagem padrão, o nome do local e os campos que deseja transferir para o Adobe Target.

No Adobe Campaign, há duas maneiras de inserir uma imagem dinâmica do Target em um email:

* Se o editor de conteúdo digital estiver em uso, escolha uma imagem existente e selecione **[!UICONTROL Insert]** > **[!UICONTROL Dynamic image served by Adobe Target]** na barra de ferramentas.

  ![Editor de conteúdo digital com imagem dinâmica veiculada pelo Adobe Target selecionada no menu da barra de ferramentas Imagem](assets/target_5.png)

* Se o editor padrão estiver em uso, coloque o cursor onde deseja inserir a imagem e selecione **[!UICONTROL Include]** > **[!UICONTROL Dynamic image served by Adobe Target...]** no menu suspenso de personalização.

  ![Editor padrão com Incluir e Imagem dinâmica veiculada pelo Adobe Target selecionado no menu de personalização](assets/target_12.png)

Em seguida, você pode definir os parâmetros de imagem:

* A URL de **[!UICONTROL Default image]** é a imagem que será exibida quando nenhuma das condições for satisfeita. Você também pode selecionar uma imagem da biblioteca de recursos.
* O **[!UICONTROL Target location]** é o nome da localização da sua oferta dinâmica. Você terá que selecionar esse local na atividade do Adobe Target.
* O **[!UICONTROL Landing Page]** permite redirecionar a imagem padrão para uma landing page padrão. Esse URL se aplica somente quando a imagem padrão é exibida no email final. É opcional.
* O **[!UICONTROL Additional decision parameters]** define o mapeamento entre os campos definidos nos segmentos do Adobe Target e os campos do Adobe Campaign. Os campos do Adobe Campaign usados devem ter sido especificados no rawbox. No nosso exemplo, adicionamos o campo País.

Se você usar permissões do Enterprise em suas configurações no Adobe Target, adicione a propriedade correspondente nesse campo. Saiba mais sobre as permissões do Target Enterprise em [documentação do Adobe Target](https://experienceleague.adobe.com/en/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}.

![Insira uma imagem servida pela caixa de diálogo do Adobe Target com imagem padrão, local de destino, página de aterrissagem e parâmetros de decisão](assets/target_13.png)

### Criar ofertas de redirecionamento {#create-redirect-offers}

No Adobe Target, você pode criar diferentes versões de sua oferta. Dependendo da experiência de cada usuário, uma oferta de redirecionamento pode ser criada e você pode especificar a imagem que será exibida.

Em nosso caso, precisamos de duas ofertas de redirecionamento, a terceira (a padrão) deve ser definida no Adobe Campaign.

1. Para criar uma nova oferta de redirecionamento no Target Standard, na guia **[!UICONTROL Content]**, clique em **[!UICONTROL Code offers]**.

1. Clique em **[!UICONTROL Create]** e em **[!UICONTROL Redirect Offer]**.

   ![Guia Ofertas do Adobe Target, Ofertas de código, com o menu Criar aberto e Oferta de redirecionamento realçado](assets/target_9.png)

1. Insira um nome para a oferta e o URL da imagem.

   ![Formulário Criar oferta de redirecionamento do Adobe Target com o campo Nome definido para público-alvo francês e o campo URL de redirecionamento](assets/target_6.png)

1. Siga o mesmo procedimento para a oferta de redirecionamento restante. Para obter mais informações, consulte esta [documentação do Adobe Target](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=pt-BR#experiences){target="_blank"}.

### Criar públicos-alvo {#audiences-target}

No Adobe Target, é necessário criar os dois públicos nos quais as pessoas que visitam sua oferta serão categorizadas para os diferentes conteúdos a serem entregues. Para cada público-alvo, adicione uma regra para definir quem poderá ver a oferta.

1. Para criar um novo público-alvo no Target, na guia **[!UICONTROL Audiences]**, clique em **[!UICONTROL Create Audience]**.

   ![Guia Públicos-alvo da Adobe Target com o botão Criar público-alvo realçado](assets/audiences_1.png)

1. Adicione um nome ao público-alvo.

   ![Caixa de diálogo Novo Público-Alvo do Adobe Target com o campo Nome do Público-Alvo e o botão Adicionar Regra](assets/audiences_2.png)

1. Clique **[!UICONTROL Add a rule]** e selecione uma categoria. A regra usa critérios específicos para direcionar os visitantes. É possível refinar as regras adicionando condições ou criando novas regras em outras categorias.

1. Siga o mesmo procedimento para os públicos-alvos restantes.

### Criar uma atividade de direcionamento de experiência {#creating-targeting-activity}

No Adobe Target, precisamos criar uma atividade de Direcionamento de experiência, definir as diferentes experiências e associá-las às ofertas correspondentes.

Primeiro, é necessário definir o público-alvo:

1. Para criar uma atividade de Direcionamento de Experiência, na guia **[!UICONTROL Activities]**, clique em **[!UICONTROL Create Activity]** e em **[!UICONTROL Experience Targeting]**

   ![Guia Atividades do Adobe Target com o menu Criar atividade aberto e Direcionamento de experiência destacado](assets/target_10.png)

1. Selecione **[!UICONTROL Form]** como **[!UICONTROL Experience Composer]**.

1. Escolha um público-alvo ao clicar no botão **[!UICONTROL Change audience]**.

   ![Etapa de novas experiências de atividade com a opção Alterar público-alvo selecionada no menu Público-alvo de Todos os visitantes](assets/target_10_2.png)

1. Selecione o público-alvo criado nas etapas anteriores.

   ![Caixa de diálogo Escolher Público-alvo listando a Biblioteca de Público-Alvo com Todos os Visitantes e outros públicos](assets/target_10_3.png)

1. Crie outra experiência ao clicar em **[!UICONTROL Add Experience Targeting]**.

Em seguida, adicione o conteúdo para cada público:

1. Selecione o nome do local escolhido ao inserir a oferta dinâmica no Adobe Campaign.

   ![Atividade de Direcionamento de experiência com o local do v_rawbox selecionado na lista Local do Select](assets/target_15.png)

1. Clique no botão suspenso e selecione **[!UICONTROL Change Redirect Offer]**.

   ![Menu de conteúdo da atividade com a Oferta de Redirecionamento de Alteração realçada](assets/target_content.png)

1. Selecione a oferta de redirecionamento que você criou anteriormente.

   ![Caixa de diálogo de oferta de redirecionamento do Select com a oferta de público-alvo francês selecionada e o botão Salvar](assets/target_content_2.png)

1. Siga o mesmo procedimento para a segunda experiência.

A janela **[!UICONTROL Target]** resume a atividade. Se necessário, você pode adicionar outras experiências.

![Etapa do Target listando o público-alvo francês como a Experiência A e o público-alvo americano como a Experiência B com a opção Adicionar Experiência](assets/target_experience.png)

A janela **[!UICONTROL Goal & Settings]** permite a personalização da atividade ao definir uma prioridade, um objetivo ou uma duração.

A seção **[!UICONTROL Reporting Settings]** permite selecionar uma ação e editar os parâmetros que devem determinar quando sua meta será atingida.

![Etapa de metas e configurações com Métrica de meta definida como Conversão e mbox visualizada para v6_rawbox](assets/target_experience_2.png)

## Pré-visualizar e enviar a mensagem {#preview-send-email}

No Adobe Campaign, agora você pode visualizar seu e-mail e testar sua renderização em diferentes recipients.

Você notará que a imagem muda de acordo com as diferentes experiências criadas.

Agora você está pronto para enviar seu email, incluindo uma oferta dinâmica do Target.

![Visualização de email de Marie Dupont mostrando a imagem da Torre Eiffel fornecida pelo Adobe Target para o público francês](assets/target_20.png)
