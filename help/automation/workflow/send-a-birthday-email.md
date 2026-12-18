---
product: campaign
title: Enviar email de aniversário
description: Saiba como enviar um email de aniversário com um fluxo de trabalho
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: c3a80871-e045-454c-b1ca-8f484d2e14e1
TQID: 'https://experienceleague.adobe.com/K6fvJssifUJoE7PYvXlHwmGU6oNQztCvCqAKUYNdomE'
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
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1074'
ht-degree: 71%
---
# Enviar email de aniversário{#sending-a-birthday-email}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como identificar destinatários cujo aniversário é a data atual, incluir os que nasceram em 29 de fevereiro e criar uma entrega recorrente para poder enviar um email aos seus destinatários em seus aniversários.

>[!ENDSHADEBOX]

Este caso de uso apresenta como planejar o envio de um e-mail recorrente para uma lista de destinatários no dia de seus aniversários.

Para configurar esse caso de uso, criamos o seguinte fluxo de trabalho de segmentação:

![Fluxo de trabalho de aniversário: Agendador, consulta, teste de 1º de março, Bifurcação com consulta de ano bissexto, União e Entrega.](assets/birthday-workflow_usecase_1.png)

Esse fluxo de trabalho (execução diária) seleciona todos os destinatários que fazem aniversário na data atual.

Para fazer isso, crie uma campanha e adicione um [fluxo de trabalho de campanha](campaign-workflows.md).

Siga as etapas detalhadas abaixo.

## Identificar destinatários cujo aniversário é {#identifying-recipients-whose-birthday-it-is}

Após configurar a atividade **[!UICONTROL Scheduler]** para que o fluxo de trabalho inicie todos os dias, identifique todos os destinatários cuja data de nascimento for igual à data atual.

Para fazer isso, siga as etapas abaixo:

1. Arraste e solte uma atividade **[!UICONTROL Query]** no fluxo de trabalho e clique duas vezes nela.
1. Clique no link **Editar consulta** e selecione **[!UICONTROL Filtering conditions]**.

   ![Janela de dimensão de filtragem e direcionamento com Destinatários selecionados e Condições de filtragem realçadas.](assets/s_ncs_user_create_exp_exple00.png)

1. Clique na primeira célula da coluna **[!UICONTROL Expression]** e clique em **[!UICONTROL Edit expression]** para abrir o editor de expressão.

   ![O editor de condições de filtro com uma célula de Expressão vazia e o botão Editar expressão exibido.](assets/s_ncs_user_create_exp_exple.png)

1. Clique em **[!UICONTROL Advanced selection]** para selecionar o modo do filtro.

   ![Campo para selecionar a janela listando os campos de Destinatários, com o botão de seleção Avançado destacado.](assets/s_ncs_user_create_exp_exple_a.png)

1. Selecione **[!UICONTROL Edit the formula using an expression]** e clique em **[!UICONTROL Next]** para exibir o editor de expressão.
1. Na lista de funções, clique duas vezes em **[!UICONTROL Day]**, que é acessível no nó **[!UICONTROL Date]**. Essa função retorna o número que representa o dia correspondente à data passada como parâmetro.

   ![Edite a janela de expressão com Day() na zona de edição e a função Day selecionada na lista de funções.](assets/s_ncs_user_create_exp_exple01.png)

1. Na lista de campos disponíveis, clique duas vezes em **[!UICONTROL Birth date]**. A seção superior do editor exibe a seguinte fórmula:

   ```
   Day(@birthDate)
   ```

   Clique em **[!UICONTROL Finish]** para confirmar.

1. No editor de consultas, na primeira célula da coluna **[!UICONTROL Operator]**, selecione **[!UICONTROL equal to]**.

   ![Filtrar condições com dia de nascimento como expressão e o menu suspenso Operador aberto com igual a selecionado.](assets/s_ncs_user_create_exp_exple02.png)

1. Em seguida, clique na primeira célula da segunda coluna (**[!UICONTROL Value]**) e clique em **[!UICONTROL Edit expression]** para abrir o editor de expressão.
1. Na lista de funções, clique duas vezes em **[!UICONTROL Day]**, que é acessível no nó **[!UICONTROL Date]**.
1. Clique duas vezes na função **[!UICONTROL GetDate]** para recuperar a data atual.

   ![Edite a janela de expressão que mostra Day(GetDate()) com as funções Day e GetDate realçadas na lista de funções.](assets/s_ncs_user_create_exp_exple04.png)

   A seção superior do editor exibe a seguinte fórmula:

   ```
   Day(GetDate())
   ```

   Clique em **[!UICONTROL Finish]** para confirmar.

1. Repita este procedimento para recuperar o mês de nascimento correspondendo ao mês atual. Para fazer isso, clique no botão **[!UICONTROL Add]** e repita as etapas de 3 a 10, substituindo **[!UICONTROL Day]** por **[!UICONTROL Month]**.

   A consulta completa é a seguinte:

   ![Consulta completa: dia de nascimento igual ao dia da data atual e mês de nascimento igual ao mês da data atual.](assets/s_ncs_user_create_exp_exple03.png)

Vincule o resultado da atividade **[!UICONTROL Query]** a uma atividade **[!UICONTROL Email delivery]** para enviar um email para a lista de todos os destinatários aniversariantes.

## Incluir recipients nascidos em 29 de fevereiro (opcional) {#including-recipients-born-on-february-29th--optional-}

Se desejar incluir todos os destinatários que nasceram em 29 de fevereiro, este caso de uso apresentará como planejar o envio de um e-mail recorrente para uma lista de destinatários em seus aniversários, seja um ano bissexto ou não.

As principais etapas de implementação para este caso de uso são:

* Seleção de destinatários
* Seleção se é um ano bissexto ou não
* Seleção de todos os destinatários nascidos em 29 de fevereiro

Para configurar esse caso de uso, criamos o seguinte fluxo de trabalho de segmentação:



Se o ano atual **não for um ano bissexto** e o fluxo de trabalho for executado em 1º de março, precisamos selecionar todos os destinatários que teriam seu aniversário no dia anterior (29 de fevereiro) e adicioná-los à lista de destinatários. Em qualquer outro caso, nenhuma ação adicional é necessária.

### Etapa 1: Selecionar os recipients {#step-1--selecting-the-recipients}

Após configurar a atividade **[!UICONTROL Scheduler]** para que o fluxo de trabalho inicie todos os dias, identifique todos os destinatários cujos aniversários são no dia atual.

>[!NOTE]
>
>Se o ano atual for um ano bissexto, todos os destinatários nascidos no 29 de fevereiro serão incluídos automaticamente.

![O filtro de atividade de consulta chamado Mês+dia de nascimento é igual à data atual, correspondendo o mês e o dia da data de nascimento ao dia de hoje.](assets/birthday-workflow_usecase_2.png)

Selecionar destinatários cujo aniversário corresponde à data atual é apresentado na seção [Identifying recipients whose birthday it is](#identifying-recipients-whose-birthday-it-is).

### Etapa 2: Selecionar se é um ano bissexto ou não {#step-2--select-whether-or-not-it-is-a-leap-year}

A atividade **[!UICONTROL Test]** permite verificar se é um ano bissexto e se a data atual é 1º de março.

Se o teste for verificado (o ano não é um ano bissexto, não há 29 de fevereiro e a data atual é de fato 1º de março), a transição **[!UICONTROL True]** é habilitada e os destinatários nascidos em 29 de fevereiro serão adicionados à entrega de 1º de março. Caso contrário, a transição **[!UICONTROL False]** será habilitada e somente os destinatários nascidos na data atual receberão a entrega.

Copie e cole o código abaixo na seção **[!UICONTROL Initialization script]** da guia **[!UICONTROL Advanced]**.

```
function isLeapYear(iYear)
{
    if(iYear/4 == Math.floor(iYear/4))
    {
        if(iYear/100 != Math.floor(iYear/100))
        {
            // Divisible by 4 only -> Leap Year
            return 1;
        }
        else
        {
            if(iYear/400 == Math.floor(iYear/400))
            {
                // Divisible by 4, 100 and 400 -> Leap year
                return 1;
            }
        }
    }
    // all others: no leap year
    return 0;
}

// Return today's date and time
var currentTime = new Date()
// returns the month (from 0 to 11)
var month = currentTime.getMonth() + 1
// returns the day of the month (from 1 to 31)
var day = currentTime.getDate()
// returns the year (four digits)
var year = currentTime.getFullYear()

// is current year a leap year?
vars.currentIsALeapYear = isLeapYear(year);

// is current date the first of march?
if(month == 3 && day == 1) {
  // today is 1st of march
vars.firstOfMarch = 1;
}
```

![Guia Avançado da atividade de teste com um script de inicialização definindo a função isLeapYear.](assets/birthday-workflow_usecase_3.png)

Adicione a seguinte condição na seção **[!UICONTROL Conditional forks]**:

```
vars.currentIsALeapYear == 0 && vars.firstOfMarch == 1
```

![Guia de teste 1º de março e NÃO um ano bissexto, com condição Verdadeira vars.currentIsALeapYear == 0 &amp;&amp; vars.firstOfMarch == 1.](assets/birthday-workflow_usecase_4.png)

### Etapa 3: Selecionar todos os destinatários nascidos em 29 de fevereiro {#step-3--select-any-recipients-born-on-february-29th}

Crie uma atividade **[!UICONTROL Fork]** e vincule uma das transições de saída a uma atividade **[!UICONTROL Query]**.

Nesta consulta, selecione todos os destinatários cuja data de nascimento é 29 de fevereiro.

![Consulta selecionando destinatários nascidos em 29 de fevereiro: mês de data de nascimento igual a 2 e dia de data de nascimento igual a 29.](assets/birthday-workflow_usecase_5.png)

Combine os resultados com uma atividade **[!UICONTROL Union]**.

Vincule os resultados das duas ramificações de atividade **[!UICONTROL Test]** a uma atividade **[!UICONTROL Email delivery]** para enviar um email para a lista de todos os seus destinatários aniversariantes, até mesmo àqueles que nasceram em 29 de fevereiro durante um ano não bissexto.

## Criar uma entrega recorrente {#creating-a-recurring-delivery-in-a-targeting-workflow}

Adicione uma atividade de **Entrega recorrente** com base no modelo de email de aniversário que você deseja enviar.

>[!CAUTION]
>
>Para que os fluxos de trabalho sejam executados, os fluxos de trabalho técnicos relacionados ao pacote de campanha devem ser iniciados. Para obter mais informações, consulte a seção [Lista de fluxos de trabalho técnicos](technical-workflows.md).
>
>Se as etapas de aprovação estiverem habilitadas para a campanha, as remessas serão enviadas apenas quando essas etapas tiverem sido confirmadas. Para obter mais informações, consulte esta seção.

![Fluxo de trabalho de aniversário: Agendador, consulta, teste de 1º de março, Bifurcação com consulta de ano bissexto, União e Entrega.](assets/birthday-workflow_usecase_1.png)
