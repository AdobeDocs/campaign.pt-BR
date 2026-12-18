---
product: campaign
title: Código SQL e código JavaScript
description: Saiba mais sobre atividades de workflow de código SQL e JavaScript
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: 8c385847-a320-4cd9-9048-2bf9daf2ee07
TQID: 'https://experienceleague.adobe.com/J1oZUE7vCyJvodf0-09QoG24gWY9P9sSgqsH7rXibgk'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 55%
---
# Código SQL e código JavaScript{#sql-code-and-javascript-code}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como executar um script SQL, siga as práticas recomendadas em caso de erros para manter seus fluxos de trabalho em execução sem problemas quando o SQL personalizado for executado e execute o código JavaScript com um atraso de execução que você possa alterar.

>[!ENDSHADEBOX]

## Código SQL {#sql-code}

Uma atividade **[!UICONTROL SQL code]** executa um script SQL. O script é um modelo JST.

![Caixa de diálogo de atividade de código SQL com o campo Rótulo, o editor de script SQL e a opção Erros de processo](assets/sql_code.png)

* **[!UICONTROL Script]**

  A área central do editor contém o script a ser executado. Este script é um modelo JST e, portanto, pode ser configurado de acordo com o contexto do fluxo de trabalho.

* **[!UICONTROL Processing errors]**

  Consulte [Processamento de erros](monitor-workflow-execution.md#processing-errors).

### Observações importantes {#important-notes}

A partir da versão 8.9.1, as atividades de fluxo de trabalho do **[!UICONTROL SQL code]** e do **[!UICONTROL SQL Data Management]** foram aprimoradas para proteger melhor os bancos de dados PostgreSQL e manter seus fluxos de trabalho em execução sem problemas quando o SQL personalizado for executado do Campaign. Estas são algumas das práticas recomendadas a serem seguidas em caso de erros.

Opções disponíveis em **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**. Duas soluções estão disponíveis em caso de erros:

**Solução 1**

Defina `XtkSecurity_FeatureFlag_SqlSensitive` como `0`. O recurso está desativado.

**Solução 2**

Modificar `XtkSecurity_SqlSensitive_Methods`. Você pode alterar `<method name="TRUNCATE" action="block"/>` para `<method name="TRUNCATE" action="warn"/>`

Outros métodos, como VACUUM FULL, REINDEX, CREATE INDEX e DROP INDEX também são bloqueados por padrão para proteger a integridade do banco de dados. Tenha cuidado se quiser defini-los como avisar em vez de bloquear. Esses métodos podem ter um impacto grave no desempenho do banco de dados durante a execução.

## Código JavaScript e código JavaScript avançado {#javascript-code}

As atividades **[!UICONTROL JavaScript code]** e **[!UICONTROL Advanced JavaScript code]** executam um script JavaScript no contexto de um fluxo de trabalho. Para obter mais informações sobre scripts, consulte essas seções:

* [Modelos e scripts JavaScript](javascript-scripts-and-templates.md)
* [Exemplos de código JavaScript em fluxos de trabalho](javascript-in-workflows.md)

### Atraso de execução {#exec-delay}

A partir da versão 20.2, um atraso de execução foi adicionado às atividades **[!UICONTROL JavaScript code]** e **[!UICONTROL Advanced JavaScript code]**. Por padrão, a fase de execução não pode exceder 1 hora. Após esse atraso, o processo será interrompido com uma mensagem de erro e a execução da atividade falhará.

É possível alterar esse atraso no campo **[!UICONTROL Stop execution after]**, disponível nestas atividade.

Para ignorar esse limite, é necessário definir o valor como **0**.

### Código JavaScript {#js-code-desc}

![Caixa de diálogo de atividade do código JavaScript com os campos Rótulo, Parar execução após e Script e a opção Processar erros](assets/javascript_code.png)

* **[!UICONTROL Script]**: A área central do editor contém o script a ser executado.

* **[!UICONTROL Process errors]**: Consulte [Processamento de erros](monitor-workflow-execution.md#processing-errors).

### Código JavaScript avançado {#adv-js-code-desc}

![Atividade avançada de código do JavaScript com editores de script de chamadas First call e Next e a transição Ok](assets/advanced_javascript_code.png)

* **[!UICONTROL First call]**: A primeira zona do editor contém o script a ser executado durante a primeira chamada.
* **[!UICONTROL Next calls]**: A segunda zona do editor contém o script a ser executado durante as próximas chamadas.
* **[!UICONTROL Transitions]**: Você pode definir várias transições de atividade de output.
* **[!UICONTROL Schedule]**: A guia **[!UICONTROL Schedule]** permite agendar quando acionar a atividade.

O JavaScript avançado é uma tarefa persistente e será retomado periodicamente se não for marcado como concluído. Para encerrar a tarefa e evitar futuras recuperações, você deve usar o método **task.setCompleted()** na seção **[!UICONTROL Next calls]**:

```
task.postEvent(task.transitionByName("ok")); // to transition to Ok branch
task.setCompleted();

return 0;
```
