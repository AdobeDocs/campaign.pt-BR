---
product: campaign
title: Rastrear visitas em um aplicativo Web
description: Rastrear visitas em um aplicativo Web
feature: Web Apps, Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: 07bd36ce-c701-4998-974f-81fd4fac22a0
TQID: 'https://experienceleague.adobe.com/TtUrQKKVdMc4ZttsgFG9ly8hTCdqCnb3bMm2Tn3E6ww'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 70%
---
# Rastrear visitas em um aplicativo Web{#tracking-a-web-application}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como rastrear visitas com marcas de rastreamento, identificar a fonte de tráfego e inserir marcas em páginas criadas com o Editor de Conteúdo Digital para que você possa definir vários caminhos de navegação e avaliar seu sucesso.

>[!ENDSHADEBOX]

O Adobe Campaign permite rastrear e medir visitas em páginas de aplicativos Web inserindo tags de rastreamento. Essa funcionalidade pode ser usada para todos os tipos de aplicativos Web (formulários, páginas da Web etc.).

Assim, você pode definir vários caminhos de navegação e avaliar seu sucesso. Os dados recuperados estão disponíveis nos relatórios de cada aplicativo.

As principais melhorias apresentadas nessa versão são as seguintes:

* Possibilidade de inserir várias tags de controle na mesma página para facilitar a definição dos caminhos de navegação (por exemplo, compra, subscrição, retorno, etc.).
* Visualizar caminhos de navegação e tags de rastreamento das diferentes páginas no painel de aplicações web.

  ![Painel de aplicativo web com a seção Tags de rastreamento listando os caminhos de conversão e o estágio da tag de rastreamento em cada página](assets/trackers_1.png)

* Gerar um relatório de rastreamento completo.

  ![Relatório de análise de marcas de rastreamento com gráfico de total de visitas, visitantes únicos, taxa de conversão, taxa de rejeição e visitas](assets/trackers_5.png)

  Os principais indicadores são os seguintes:

  * **Taxa de conversão**: número de pessoas que exibiram todas as etapas de um caminho de navegação.
  * **Bounce rate**: número de pessoas que exibiram apenas a primeira etapa
  * **Funil de conversão**: taxa de perda entre cada etapa.

  Além disso, um gráfico de tipo **Setor** mostra a população de acordo com sua origem.

## Identificação da fonte de tráfego {#identifying-the-traffic-source}

Dois modos diferentes podem ser usados para identificar de onde o visitante veio ao acessar um aplicativo web:

1. Enviar uma entrega específica para conceder acesso às páginas do aplicativo web: nesse caso, a fonte de tráfego é essa entrega,
1. Associar a aplicação web a uma fonte de tráfego dedicada: nesse caso, ela deve ser uma entrega de tipo &quot;fonte de tráfego&quot; externo. Ela pode ser selecionada nas propriedades da aplicação web ou no target mapping.

   ![Caixa de diálogo de parâmetros avançados das propriedades do aplicativo Web, com o campo Fonte de tráfego definido como uma entrega Web](assets/trackers_6.png)

Para identificar a fonte de tráfego em uma aplicação web, o Adobe Campaign procura as seguintes informações sucessivamente:

1. o identificador de entrega de origem, se existir (cookie nlId),
1. o identificador da entrega externa definido nas propriedades da aplicação web, se existir,
1. o identificador da entrega externa definido no target mapping, se existir.

>[!NOTE]
>
>O rastreamento anônimo só estará disponível se a opção tiver sido ativada no assistente de implantação ao instalar o Campaign.

## Aplicativos Web criados com o Editor de conteúdo digital (DCE) {#web-applications-designed-with-digital-content-editor--dce-}

Quando um aplicativo web é criado usando o editor de conteúdo HTML, o **Digital Content Editor (DCE)**, tags de rastreamento são inseridas a partir da guia **[!UICONTROL Properties]** do editor. Para obter mais informações sobre o Editor de conteúdo digital (DCE), consulte [Introdução ao editor do Campaign HTML](about-campaign-html-editor.md).

![Guia Propriedades da página de DCE, na qual uma marca de rastreamento recebe uma Meta, como Assinatura, Conversão ou Atualização](assets/trackers_2.png)

Ao usar a interface da Web, as tags de rastreamento devem ser inseridas nas propriedades da página.

![Propriedades da caixa de diálogo da página, guia Marcas de rastreamento, listando cada marca com seu estágio e ação de destino](assets/trackers_3.png)

O ícone **[!UICONTROL Display blocks]** permite exibir o número de tags de rastreamento definidas para a página.

![Exibir ícone de blocos no editor da Web, com uma dica de ferramenta indicando duas marcas de rastreamento na página](assets/trackers_4.png)
