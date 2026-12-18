---
product: campaign
title: Criar campanhas recorrentes e periódicas
description: Saiba como criar e executar campanhas recorrentes e periódicas
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 68c5b903-5043-4e74-b3f6-90a7f2fb3b9a
TQID: 'https://experienceleague.adobe.com/KvqJgnEmIVPmL4K5bSC2t02SQoZ1xskNzrgTTeESnVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 55%
---
# Campanhas recorrentes e periódicas {#recurring-and-periodic-campaigns}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um modelo para campanhas recorrentes, criar a campanha recorrente e criar uma campanha periódica para que os fluxos de trabalho e as instâncias de campanha sejam criados automaticamente com base em um agendamento.

>[!ENDSHADEBOX]

Uma **campanha recorrente** é uma campanha baseada em um modelo específico, cujos fluxos de trabalho são configurados para serem executados de acordo com um agendamento associado. O direcionamento é duplicado em cada execução e os vários processos e populações de destino são rastreados.  Depois de configuradas, as campanhas recorrentes criam automaticamente um novo fluxo de trabalho (duplicando o modelo de fluxo de trabalho) e o executam. Por exemplo, se você precisar enviar um lembrete mensal para um segmento de público-alvo, configure uma campanha recorrente para que, no início de cada ano, ela crie 12 fluxos de trabalho, um para cada mês. [Saiba mais](#create-a-recurring-campaign)

Uma **campanha periódica** é uma campanha baseada em um modelo específico que permite criar instâncias de campanha com base em um agendamento de execução. As instâncias de campanha são criadas automaticamente com base em um modelo de campanha periódico, dependendo da frequência definida no cronograma do modelo. [Saiba mais](#create-a-periodic-campaign)

## Criar uma campanha recorrente {#create-a-recurring-campaign}

As campanhas recorrentes são criadas com base em um modelo específico que define o modelo do fluxo de trabalho que será executado e o cronograma de execução.

### Criar um modelo para campanhas recorrentes {#create-the-campaign-template}

Para criar um template para campanhas recorrentes, siga as etapas abaixo:

1. Abra o explorador do Campaign e navegue até **[!UICONTROL Resources > Templates > Campaign templates]**.
1. Duplique o modelo **[!UICONTROL Recurring campaign]** interno.
   ![Lista de modelos de campanha com o comando Duplicar selecionado no menu de contexto do modelo de campanha Recorrente.](assets/recurring-campaign-duplicate.png)
1. Insira o nome do modelo e a duração da campanha.
1. Para esse tipo de campanha, uma guia **[!UICONTROL Schedule]** é adicionada para criar o agendamento de execução do modelo. Use essa guia para definir as datas de execução das campanhas com base nesse template.
   ![Guia Agendamento de um modelo de campanha com a lista Agendamento de execução e um seletor de calendário para definir uma data de início.](assets/recurring-campaign-schedule.png)

   O modo de configuração do agendamento de execução coincide com o objeto **[!UICONTROL Scheduler]** do fluxo de trabalho. [Saiba mais](../workflow/scheduler.md).

   >[!CAUTION]
   >
   >A configuração do cronograma de execução deve ser realizada com cuidado. As campanhas recorrentes duplicam o(s) fluxo(s) de trabalho de seu modelo dependendo do cronograma especificado. Esta operação pode sobrecarregar o banco de dados.

1. Especifique um valor no campo **[!UICONTROL Create in advance for]** para criar os fluxos de trabalho correspondentes ao período indicado.
1. Na guia **[!UICONTROL Targeting and workflows]**, crie o modelo de fluxo de trabalho que será usado em campanhas com base nesse modelo. Normalmente, esse fluxo de trabalho contém os parâmetros de direcionamento e uma ou mais entregas.

   >[!NOTE]
   >
   >Esse fluxo de trabalho deve ser salvo como um modelo de fluxo de trabalho recorrente. Para fazer isso, edite as propriedades do fluxo de trabalho e selecione na guia **[!UICONTROL Recurring workflow template]** a opção **[!UICONTROL Execution]**.

   ![Propriedades do fluxo de trabalho, guia Execução, com a opção Modelo de fluxo de trabalho Recorrente selecionada.](assets/recurring-campaign-wf-properties.png)

### Criar a campanha recorrente {#create-the-recurring-campaign}

Para criar a campanha recorrente e executar os workflows de acordo com o agendamento definido no template, você deve:

1. Crie uma nova campanha com base no seu template de campanha recorrente.
1. Preencha o agendamento de execução do fluxo de trabalho, na guia **[!UICONTROL Schedule]**. O agendamento da campanha permite que você insira uma data inicial ou execução automática de fluxo de trabalho para cada linha.

   Para cada linha, você pode adicionar as seguintes opções adicionais:

   * Habilite a opção **[!UICONTROL To be approved]** para forçar as solicitações de aprovação de entrega no fluxo de trabalho.
   * Habilite a opção **[!UICONTROL To be started]** para iniciar o fluxo de trabalho quando a data de início for atingida.

   O campo **[!UICONTROL Create in advance for]** permite criar todos os fluxos de trabalho que abrangem o período inserido.

   Após a execução do fluxos de trabalho **[!UICONTROL Jobs on campaigns]**, os fluxos de trabalho dedicados são criados com base nas ocorrências definidas no agendamento da campanha. Um fluxo de trabalho é criado para cada data de execução.

1. Os fluxos de trabalho recorrentes são criados automaticamente a partir do modelo de fluxo de trabalho presente na campanha. Eles ficam visíveis na guia **[!UICONTROL Targeting and workflows]** da campanha.

   ![Guia Direcionamento e fluxos de trabalho listando o fluxo de trabalho padrão e suas instâncias recorrentes numeradas #1 e #2.](assets/recurring-wf-created.png)

   O rótulo de uma instância de fluxo de trabalho recorrente consiste no rótulo do seu modelo e no número do fluxo de trabalho, sendo que entre eles há o caractere &quot;#&quot;.

   Os fluxos de trabalho criados a partir do agendamento são associados automaticamente a ele na coluna **[!UICONTROL Workflow]** da guia **[!UICONTROL Schedule]**.

   ![Guia Agendar com a coluna Fluxo de Trabalho vinculando fluxos de trabalho criados a linhas de agendamento; Criado antecipadamente para é 15d.](assets/recurring-wf-schedule-executed.png)

   Cada fluxo de trabalho pode ser editado desta guia.

   >[!NOTE]
   >
   >A data inicial da linha de agendamento associada ao fluxo de trabalho está disponível em uma variável do fluxo de trabalho com a seguinte sintaxe:\
   >`$date(instance/vars/@startPlanningDate)`

## Criar uma campanha periódica {#create-a-periodic-campaign}

Uma campanha periódica é uma campanha baseada em um modelo específico que permite criar instâncias de campanha com base em um agendamento de execução. As instâncias de campanha são criadas automaticamente com base em um modelo de campanha periódico, dependendo da frequência definida no cronograma do modelo.

### Criar o modelo da campanha {#create-the-campaign-template-1}

1. Abra o explorador do Campaign e navegue até **[!UICONTROL Resources > Templates > Campaign templates]**.
1. Duplique o modelo **[!UICONTROL Periodic campaign]** interno.
1. Digite as propriedades do modelo.

   >[!NOTE]
   >
   >O operador que o template é atribuído deve ter as permissões apropriadas para criar campanhas no programa selecionado.

1. Crie o fluxo de trabalho associado a este modelo. Esse fluxo de trabalho é duplicado em cada campanha periódica criada pelo template.

   >[!NOTE]
   >
   >Este fluxo de trabalho é um modelo de fluxo de trabalho. Ele não pode ser executado do modelo de campanha.

1. Conclua o agendamento de execução como para um modelo de campanha recorrente: clique no botão **[!UICONTROL Add]** e defina as datas inicial e final ou preencha o agendamento de execução por meio do link.

   >[!CAUTION]
   >
   >Os modelos de campanha periódicos criam novas campanhas de acordo com o agendamento definido acima. Portanto, deve ser concluída com cuidado, para evitar sobrecarga do banco de dados do Adobe Campaign.

1. Quando a data inicial da execução for atingida, a campanha correspondente será criada automaticamente. Leva em conta todas as características do modelo.

   Cada campanha pode ser editada por meio do agendamento do modelo.

   Cada campanha periódica contém os mesmos elementos. Uma vez criado, ele é gerenciado como uma campanha padrão.
