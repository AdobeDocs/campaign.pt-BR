---
product: campaign
title: Enviar alertas personalizados aos operadores
description: Saiba como enviar alertas personalizados aos operadores
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 41a009f6-d1e9-40c9-8494-3bbb4bd3d134
TQID: 'https://experienceleague.adobe.com/dNaZR5YIugp9CIju-jKPHqztQu75IurMvxJtbTILOTY'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '508'
ht-degree: 68%
---
# Enviar alertas personalizados aos operadores{#sending-personalized-alerts-to-operators}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como salvar a população da consulta em uma variável de instância, testar a contagem de população e configurar a atividade Alert para incluir campos da população direcionada em um alerta enviado a um operador.

>[!ENDSHADEBOX]

Neste exemplo, queremos enviar um alerta para um operador que conterá os nomes dos perfis que abriram um boletim informativo, mas não clicaram no link que ele continha.

Os campos de nome e sobrenome dos perfis são vinculados à dimensão de direcionamento **[!UICONTROL Recipients]**, enquanto a atividade **[!UICONTROL Alert]** é vinculada à dimensão de direcionamento **[!UICONTROL Operator]**. Como resultado, não há nenhum campo disponível entre as duas dimensões de direcionamento para executar uma reconciliação e recuperar os campos de nome e sobrenome e exibi-los na atividade Alert.

O processo é criar um fluxo de trabalho como abaixo:

1. Use uma atividade **[!UICONTROL Query]** para direcionar dados.
1. Adicione uma atividade **[!UICONTROL JavaScript code]** no fluxo de trabalho para salvar o formulário de preenchimento da consulta à variável de instância.
1. Utilize uma atividade **[!UICONTROL Test]** para verificar a contagem de população.
1. Use uma atividade **[!UICONTROL Alert]** para enviar um alerta para um operador, dependendo do resultado da atividade **[!UICONTROL Test]**.

![Fluxo de trabalho com uma consulta, código JavaScript e atividade Test; a ramificação True leva a uma atividade Alert, False to End 2.](assets/uc_operator_1.png)

## Salvar a população na variável de instância {#saving-the-population-to-the-instance-variable}

Adicione o código abaixo na atividade **[!UICONTROL JavaScript code]**.

```
var query = xtk.queryDef.create(  
    <queryDef schema="temp:query" operation="select">  
      <select>  
       <node expr="[target/recipient.@firstName]"/>  
       <node expr="[target/recipient.@lastName]"/>  
      </select>  
     </queryDef>  
  );  
  var items = query.ExecuteQuery();
```

Verifique se o código Javascript corresponde às suas informações de fluxo de trabalho:

* A tag **[!UICONTROL queryDef schema]** deve corresponder ao nome da dimensão de direcionamento usada na atividade de consulta.
* A tag **[!UICONTROL node expr]** deve corresponder ao nome dos campos que você deseja recuperar.

![Script de código JavaScript com o esquema queryDef temp:query e os nós firstName e lastName de destino realçados.](assets/uc_operator_3.png)

Para recuperar essas informações, siga as etapas abaixo:

1. Clique com o botão direito do mouse na transição de saída da atividade de **[!UICONTROL Query]** e selecione **[!UICONTROL Display the target]**.

   ![Clique com o botão direito do mouse no menu na transição de saída da atividade Query com Display the target selecionado.](assets/uc_operator_4.png)

1. Clique com o botão direito do mouse na lista e depois selecione **[!UICONTROL Configure list]**.

   ![Registros da lista de destino com o menu do botão direito do mouse aberto e a lista Configurar selecionada.](assets/uc_operator_5.png)

1. A dimensão de direcionamento e os nomes de campos da consulta são exibidos na lista.

   ![Configure a guia Colunas da lista mostrando o elemento raiz :query temporário da consulta realçado e seus campos de targeting dimension.](assets/uc_operator_6.png)

## Teste da contagem de população {#testing-the-population-count}

Adicione o código abaixo na atividade **[!UICONTROL Test]** para verificar se a população direcionada contém pelo menos 1 perfil.

```
var.recCount>0
```

![Teste a atividade com uma bifurcação condicional True usando a condição vars.recCount>0 e uma ramificação False padrão.](assets/uc_operator_7.png)

## Configuração de um alerta {#setting-up-the-alert}

Agora que a população foi adicionada na variável da instância com os campos desejados, é possível adicionar essas informações na atividade **[!UICONTROL Alert]**.

Para fazer isso, adicione o código abaixo na guia **[!UICONTROL Source]**:

```
<ul>
<%
var items = new XML(instance.vars.items)
for each (var item in items){
%>
<li><%= item.target.@firstName %> <%= item.target.@lastName %></li>
<%
} %></ul>
```

>[!NOTE]
>
>O comando **[!UICONTROL <%= item.target.recipient.@fieldName %>]** permite adicionar um dos campos que foram salvos na variável da instância por meio da atividade **[!UICONTROL JavaScript code]**.\
>É possível adicionar quantos campos desejar, desde que tenham sido inseridos no código JavaScript.

![Atividade de alerta atribuída a um operador, com uma mensagem que percorre os itens salvos para listar o nome e o sobrenome.](assets/uc_operator_8.png)
