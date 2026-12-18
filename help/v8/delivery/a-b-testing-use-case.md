---
product: campaign
title: Caso de uso de teste A/B
description: Saiba como executar testes A/B por meio de um caso de uso dedicado
feature: A/B Testing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4eb139a0-5342-4084-9f6d-d736e05bf1c6
TQID: 'https://experienceleague.adobe.com/rYG71DezWYLaFpxjPKrnCEQJgyDVjFfopNsr6aWtQ1w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '300'
ht-degree: 86%
---
# Teste A/B: teste deste caso de uso {#ab-testing-use-case}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como comparar dois conteúdos de delivery de email com um fluxo de trabalho de direcionamento e uma espera de 5 dias para que você possa enviar o conteúdo com a pontuação mais alta para a população que não foi usada como um grupo de teste.

>[!ENDSHADEBOX]

Nesse caso de uso, vamos comparar dois conteúdos de entrega de e-mail por meio de um fluxo de trabalho de segmentação de trabalho de segmentação. A mensagem e o texto são idênticos nas duas entregas: apenas o layout é alterado.

A população direcionada é dividida em três grupos: dois grupos de teste e a população restante. Uma versão diferente da entrega é enviada para cada grupo de teste.

Após a entrega, um período de espera de cinco dias é configurado antes de coletar os resultados das melhores taxas de abertura. O conteúdo da entrega com a pontuação mais alta é então recuperado por um script e enviado à população que não foi usada como um grupo de teste.

Observe que os critérios que decide qual entrega é o melhor pode ser alterado para atender às suas necessidades. Pode ser a taxa de abertura, a taxa de cliques, a taxa de subscrição, o reatividade, etc.

Além disso, o teste detalhado nesse caso de uso aborda apenas duas entregas, mas é possível testar quantas versões forem necessárias. Basta adicionar atividades ao fluxo de trabalho.

As principais etapas para executar esse caso de uso são:

* [Etapa 1: criar um fluxo de trabalho de direcionamento](a-b-testing-uc-targeting-workflow.md)
* [Etapa 2: configurar amostras de população](a-b-testing-uc-population-samples.md)
* [Etapa 3: criar dois modelos de entrega](a-b-testing-uc-delivery-templates.md)
* [Etapa 4: configurar as entregas no fluxo de trabalho](a-b-testing-uc-configuring-deliveries.md)
* [Etapa 5: criar o script](a-b-testing-uc-script.md)
* [Etapa 6: definir a entrega final](a-b-testing-uc-final-delivery.md)
* [Etapa 7: iniciar o fluxo de trabalho](a-b-testing-uc-start-workflow.md)
* [Etapa 8: analisar o resultado](a-b-testing-uc-analyzing.md)

**Tópicos relacionados:**

* [Introdução ao teste A/B](get-started-a-b-testing.md)
* [Configurar teste A/B](configuring-a-b-testing.md)
