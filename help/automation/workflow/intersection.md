---
product: campaign
title: Interseção
description: Interseção
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 12777107-5ccc-4f19-9dcd-8f6cade3ee98
TQID: 'https://experienceleague.adobe.com/YZ8ONYG9SwzsTKbVi7RwDkv2BIBq45DfMchcFAVr3Gw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 82%
---
# Interseção{#intersection}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como configurar a atividade de interseção, gerar um complemento para a população restante e criar uma lista com base nos resultados de várias consultas para poder extrair a população que é comum a todos os resultados da atividade de entrada.

>[!ENDSHADEBOX]

Uma atividade do tipo **intersecção** cria um público alvo a partir da intersecção dos targets recebidos.

Uma intersecção permite extrair somente a população que é comum a todos os resultados da atividade de entrada. O target é criado com todos os resultados recebidos: todas as atividades anteriores devem então ser concluídas antes que a intersecção possa ser executada. Para configurar essa atividade, você precisa inserir um rótulo para ela, bem como as opções referentes ao resultado.

![Atividade de interseção com reconciliação definida como Keys only, um rótulo Result e a opção Generate complement](assets/s_user_segmentation_inter.png)

Para obter mais informações sobre como configurar e usar a atividade de intersecção, consulte [Extraindo dados conjuntos (Intersecção)](targeting-workflows.md#extract-joint-data--intersection-).

Marque a opção **[!UICONTROL Generate complement]** se desejar processar a população restante. O complemento conterá a união dos resultados de todas as atividades de entrada menos a intersecção. Uma transição de saída adicional será adicionada à atividade, da seguinte maneira:

![Atividade de interseção com duas transições de saída: Resultado e Complemento](assets/s_user_segmentation_inter_compl.png)

## Exemplo de intersecção {#intersection-example}

No exemplo a seguir, o objetivo da intersecção é calcular os destinatários comuns em três consultas simples para criar uma lista.

1. Após três queries simples, insira uma atividade do tipo **[!UICONTROL Intersection]**.

   Neste exemplo, os queries direcionam os destinatários homens, que moram em Paris e com idade entre 18 e 30 anos, respectivamente.

1. Configure a intersecção. Para fazer isso, selecione o método de reconciliação **[!UICONTROL Keys only]** desde que as populações resultantes dos queries contenham dados consistentes.
1. Se você tiver fornecido dados adicionais para os queries, poderá optar por manter apenas aqueles compartilhados por destinatários marcando a caixa relevante.
1. Se quiser usar o restante dos dados (em relação aos queries, mas não sua intersecção), marque a caixa **[!UICONTROL Generate complement]**.
1. Adicione uma atividade de atualização da lista após o resultado da intersecção. Você também pode adicionar uma atualização da lista ao complemento que deseja usar.
1. Execute o fluxo de trabalho Aqui, dois destinatários se aplicam a todos os três queries fornecidos ao mesmo tempo. O complemento é composto de cinco destinatários que se aplicam apenas a um ou dois queries.

   O resultado da intersecção é enviado para a atualização da primeira lista. Se você optou usar o complemento, ele também será enviado para a segunda atualização da lista.

   ![Três consultas alimentando uma Interseção cujo Resultado e Complemento vão para duas atividades List update](assets/intersection_example.png)

## Parâmetros de entrada {#input-parameters}

* tableName
* esquema

Cada evento de entrada deve especificar um target definido por esses parâmetros.

## Parâmetros de saída {#output-parameters}

* tableName
* esquema
* recCount

Esse conjunto de três valores identifica o target resultante da intersecção. **[!UICONTROL tableName]** é o nome da tabela que registra os identificadores de target, **[!UICONTROL schema]** é o esquema da população (normalmente **[!UICONTROL nms:recipient]**) e **[!UICONTROL recCount]** é o número de elementos na tabela.
