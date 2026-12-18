---
product: campaign
title: Apresentar ofertas a perfis anônimos (interação de entrada)
description: Saiba como apresentar ofertas a perfis anônimos
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: b7a04360-f8c6-4c69-9594-2b44d3f819b7
TQID: 'https://experienceleague.adobe.com/rl7SIcS-OkMmLnxvPiEfjs51xouGSSyLJV4in-vsoCE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 57%
---
# Interações anônimas {#anonymous-interactions}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um ambiente anônimo, identificar visitantes de seu histórico de navegador e armazenar dados de visitantes não identificados para que você possa sugerir ofertas especificamente destinadas a esse tipo de visitante.

>[!ENDSHADEBOX]

## Ambiente para interações anônimas {#environment-for-anonymous-interactions}

Por padrão, o módulo **Interaction** do Campaign vem com um ambiente pré-configurado para direcionar a tabela de recipients integrada (ofertas identificadas). Se precisar direcionar outra tabela, uma tabela de visitantes para ofertas anônimas ou uma tabela de recipients personalizada, por exemplo, você deve usar o assistente de target mapping para criar o ambiente. [Saiba mais sobre ambientes](interaction-env.md).

Ao criar um ambiente anônimo através do assistente de criação de mapeamento, a caixa **[!UICONTROL Environment dedicated to incoming anonymous interactions]** é automaticamente marcada na guia **[!UICONTROL General]** do ambiente.

O **[!UICONTROL Targeting dimension]** é automaticamente concluído. Por padrão, ele vincula à tabela do visitante.

O campo **[!UICONTROL Visitor folder]** é exibido. Ele é automaticamente preenchido para vincular à pasta **[!UICONTROL Visitors]**. Este campo permite escolher onde armazenar os perfis de visitantes.

![Ambiente de oferta com Ambiente dedicado a interações anônimas recebidas selecionado e campos de pasta do Visitante](assets/anonymous_environment_option.png)

>[!NOTE]
>
>Para filtrar vários tipos de visitantes, por exemplo, no caso de ofertas anônimas apresentadas para uma ou mais marcas, é necessário criar um ambiente para cada marca e uma pasta do tipo **[!UICONTROL Visitors]** para cada ambiente.

## Catálogo de ofertas para interações anônimas {#offer-catalog-for-anonymous-interactions}

Assim como as interações de saída, as interações de entrada são organizadas em um catálogo de ofertas que é composto por categorias e ofertas.

Para criar categorias e espaços, aplique o mesmo processo que os visitantes identificados. Consulte [Criar uma categoria de oferta](interaction-offer-catalog.md#creating-offer-categories) e [Criar um ambiente de oferta](interaction-env.md#create-an-offer-environment).

## Visitantes anônimos {#anonymous-visitors}

Os visitantes anônimos podem ser submetidos a um processo de identificação por cookies quando se conectam. Esse reconhecimento implícito baseia-se no histórico do navegador do visitante.

Durante essa etapa, uma comparação é feita entre os dados recuperados pelos cookies e aqueles no banco de dados. Em alguns casos, os visitantes são reconhecidos (são então identificados implicitamente), em outros casos, não são reconhecidos (e, portanto, permanecem anônimos).

Para executar essa análise, para o espaço de ofertas, marque a opção **[!UICONTROL Implicitly identify the individual based on their browser history]**.

![Espaço de ofertas com a opção Identificar implicitamente o indivíduo com base no histórico do navegador selecionada](assets/identification_anonymous_visitors.png)

## Processamento de visitantes anônimos não identificados {#processing-unidentified-anonymous-visitors}

Após a análise, se um visitante anônimo não for identificado, é possível armazenar seus dados em um determinado espaço. Isso permitirá sugerir ofertas especificamente destinadas a este tipo de visitante, correspondendo às regras específicas da tipologia.

Se não houver elemento que permitam identificar um contato ou se não quiser sugerir uma oferta identificada para um contato que possa ser identificado implicitamente, é possível optar por realizar um fallback em um ambiente anônimo.

Para fazer isso, marque a opção **[!UICONTROL Fall back on an anonymous environment if no individuals were identified]** e, em seguida, especifique o ambiente dedicado para esses visitantes não identificados em **[!UICONTROL Linked anonymous space]** quando especificar um espaço de oferta.

![Espaço de oferta com a opção Fall back on an anonymous environment selecionada e um campo Espaço anônimo vinculado](assets/anonymous_to_anonymous_environment.png)
