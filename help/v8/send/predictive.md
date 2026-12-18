---
title: Recursos preditivos de engajamento do usuário
description: Saiba como usar tempo de envio preditivo e pontuação de engajamento
feature: Send Time Optimization
role: User
level: Beginner
exl-id: 648fefcc-6476-4af8-9f0d-c9a87a7a3019
TQID: 'https://experienceleague.adobe.com/2mpd0w6VV-5VzV42SXgZl2zQuo-xQ2T4-63rwMfsHh8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 0d3d7867-163e-5570-9cfc-7132e55fb049
    internal-label: Send Time Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '858'
ht-degree: 52%
---
# Otimização de tempo de envio e pontuação preditiva de engajamento{#optimize-message-delivery}

>[!BEGINSHADEBOX]

**Nesta página:** saiba o que os modelos de Otimização Preditiva do Tempo de Envio e de Pontuação Preditiva de Engajamento oferecem aos clientes da Managed Cloud Services para que você possa prever os tempos de envio ideais e a probabilidade de um destinatário se envolver com uma mensagem ou recusar.

>[!ENDSHADEBOX]

Alimentada por IA e aprendizado de máquina, a Otimização de tempo de envio e a Pontuação preditiva de engajamento da Adobe Campaign podem analisar e prever taxas abertas, tempos de envio ideais e churn provável de acordo com métricas de engajamento histórico.

A Adobe Campaign oferece dois novos modelos de aprendizado de máquina: [Otimização preditiva do tempo de envio](#predictive-send) e [Pontuação preditiva do engajamento](#predictive-scoring). Esses dois modelos são modelos de aprendizado de máquina específicos para projetar e fornecer melhores jornadas ao cliente.

>[!CAUTION]
>
>Esse recurso não está disponível para uso imediato como parte do produto. Ele só está disponível para clientes do Adobe Campaign Managed Cloud Services que executam o Adobe Campaign Classic v7 ou o Adobe Campaign v8.
>
>A implementação exige o engajamento da Adobe Consulting. Para saber mais, entre em contato com o representante da Adobe.
>


## Otimização preditiva do tempo de envio{#predictive-send}

A Otimização preditiva de tempo de envio prevê qual é o melhor momento de envio para cada perfil de recipient para aberturas ou cliques de email e aberturas de mensagem por push. As pontuações indicam o melhor horário de envio para cada dia da semana e qual o melhor dia para enviar a fim de obter melhores resultados para cada perfil de destinatário.

No modelo de Otimização preditiva de tempo de envio, há dois submodelos:

* O tempo preditivo de envio para abrir é o melhor horário para o envio da comunicação ao cliente para maximizar as aberturas

* O tempo preditivo de envio para cliques é o melhor horário para o envio de uma comunicação ao cliente para maximizar os cliques


**Entrada do modelo**: logs de entrega, logs de rastreamento e atributos de perfil (não PII)

**Saída do Modelo**: Melhor horário para o envio de uma mensagem (para aberturas e cliques)

Detalhes da saída:

* Calcule o melhor horário do dia para enviar um email para os 7 dias da semana com intervalos de 1 hora (por exemplo: 9h, 10h, 11h)
* O modelo indicará o melhor dia da semana e o melhor horário do dia
* Cada horário ideal é calculado duas vezes: uma vez para maximizar a taxa de abertura e outra para maximizar a taxa de cliques
* São administrados 16 campos (14 para os dias da semana e 2 para a semana inteira):
  * melhor horário para enviar um email para otimizar cliques na segunda-feira – valores entre 0 e 23
  * melhor horário para enviar um email para otimizar as aberturas na segunda-feira – valores entre 0 e 23
  * ...
  * melhor horário para enviar um email para otimizar cliques no domingo – valores entre 0 e 23
  * melhor horário para enviar um email para otimizar as aberturas no domingo – valores entre 0 e 23
  * ...
  * melhor dia para enviar um email para otimizar as aberturas da semana inteira – de segunda a domingo
  * o melhor horário para enviar um email para otimizar as aberturas da semana inteira – valores entre 0 e 23


A Otimização preditiva do tempo de envio é armazenada no nível do perfil:

![Estrutura do esquema de destinatários com os campos de Otimização Preditiva do Tempo de Envio para melhor horário para clicar e abrir](assets/sto-schema.png)


>[!NOTE]
>
>O modelo precisa de pelo menos um mês de dados para produzir resultados significativos. Esses recursos preditivos se aplicam somente aos canais de email e push.
>


## Pontuação preditiva de engajamento {#predictive-scoring}

A Pontuação preditiva de engajamento prevê a probabilidade de engajamento de um recipient em uma mensagem, bem como a probabilidade de opt out (cancelamento de inscrição) nos próximos 7 dias após o próximo envio de email. As probabilidades são divididas em grupos de acordo com o nível previsto de engajamento com seu conteúdo: alto, médio ou baixo. Esses modelos também fornecem a classificação do percentil de risco de cancelamento de subscrição para que os clientes entendam onde está a classificação de um determinado cliente em relação a outros.

A pontuação preditiva de engajamento permite:

* **Selecionar um público-alvo**: ao usar a atividade de consulta, você pode selecionar o público-alvo que vai se engajar com uma mensagem específica
* **Excluir um público-alvo**: usando a atividade de consulta, você pode remover o público-alvo para cancelar a inscrição
* **Personalizar**: personalizar mensagem de acordo com o nível de engajamento (usuários altamente engajados receberão uma mensagem diferente daqueles não engajados)

Este modelo usa várias pontuações para indicar:

* **Pontuação de engajamento ao abrir/Pontuação de engajamento ao clicar**: esse valor corresponde à probabilidade de um assinante se engajar com uma mensagem específica (abrir ou clicar). Os valores variam de 0,0 a 1,0.
* **Probabilidade de cancelamento de inscrição**: esse valor corresponde à probabilidade de um destinatário cancelar a inscrição do canal de email considerando um email aberto. Os valores variam de 0,0 a 1,0.
* **Nível de retenção**: esse valor classifica os usuários em três níveis: baixo, médio e alto. O alto tem mais probabilidade de adesão à marca, enquanto o baixo provavelmente cancelará a assinatura.
* **Classificação de percentil de retenção**: Classificação do perfil em termos de probabilidade de cancelamento de assinatura. Os valores variam de 0,0 a 1,0. Por exemplo, se a classificação de porcentagem de retenção for de 0,953, esse recipient terá mais probabilidade de permanecer com a marca e menos probabilidade de cancelar a inscrição do que 95,3% de todos os recipients.

>[!NOTE]
>
>Esses recursos preditivos se aplicam apenas para entregas de email.
>
>O modelo precisa de pelo menos um mês de dados para produzir resultados significativos.

**Entrada do modelo**: Logs da entrega, logs de rastreamento e atributos específicos do perfil

**Saída do modelo**: Um atributo de perfil que descreve a pontuação e a categoria do perfil
