---
title: Análise de entrega
description: Saiba como preparar e verificar o delivery
feature: Personalization
role: User
level: Beginner
exl-id: 1526048d-9f02-4853-948f-8fb618670dbd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/A1EyDmVc2Y7okJFeFT7lsckZm8-IFDD-XFIqpb-Q7v8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 46%
---
# Análise de entrega {#analyze-delivery}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como iniciar a análise de entrega, ler seus resultados e definir as configurações de análise e os modos de aprovação para que você possa iniciar ou cancelar a análise sem riscos.

>[!ENDSHADEBOX]

A análise é a etapa de preparação do delivery. Ele pode ser iniciado assim que o público-alvo for definido e o conteúdo da mensagem estiver pronto e testado. Durante a análise de delivery, a população do target é calculada e o conteúdo do delivery é preparado. Uma vez concluído, a entrega estará pronta para ser enviada.

## Iniciar a análise {#start-the-analysis}

Para preparar o delivery, verifique se o conteúdo e o target do delivery foram definidos e siga as etapas abaixo:

1. Nas janelas de entrega, clique no botão **[!UICONTROL Send]**.
1. Select **[!UICONTROL Deliver as soon as possible]** para realizar o cálculo de público-alvo e a preparação de conteúdo para um envio imediato. Você também pode adiar o delivery para uma data posterior ou obter uma estimativa da população sem preparar o conteúdo.

   ![Enviar para a caixa de diálogo principal do destino de entrega com a opção Entregar assim que possível selecionada, além do botão Analisar](assets/delivery-analysis-start.png)

1. Clique em **[!UICONTROL Analyze]** para iniciar a análise manualmente. A barra de progresso mostra o progresso da análise.

   Um conjunto de regras de verificação é aplicado durante a análise de delivery. Essas regras são definidas em uma **tipologia**, que é selecionada na guia **[!UICONTROL Typology]** nas propriedades de entrega. Saiba mais sobre tipologias em [Introdução às tipologias de campanha](../../automation/campaign-opt/campaign-typologies.md).

   Por padrão, para emails, a análise cobre os seguintes pontos:

   * Aprovando o objeto
   * Aprovando as URLs e imagens
   * Aprovação dos rótulos do URL
   * Aprovando o link de cancelamento de subscrição
   * Verificando o tamanho das provas
   * Verificando o período de validade
   * Verificando a programação de ondas


1. Você pode interromper a análise a qualquer momento clicando no botão **[!UICONTROL Stop]**.

   Não será enviada nenhuma mensagem durante a fase de preparo. Portanto, é possível iniciar ou cancelar a análise sem riscos.

   >[!IMPORTANT]
   >
   >Durante a execução, a análise congela a entrega (ou a prova). Qualquer modificação na entrega (ou na prova) deve ser seguida de outra análise antes de se tornar aplicável.

   Ao concluir a análise, a seção superior da janela indica se o preparo da entrega está concluído ou se ocorreram erros. Todas as etapas de validação, avisos e erros são listados. Os ícones coloridos mostram o tipo de mensagem:

   * Um ícone azul indica uma mensagem informativa.
   * Um ícone amarelo indica um erro de processamento não crítico.
   * Um ícone vermelho indica um erro crítico que impede o envio do delivery.

   ![Resultados da análise: preparação concluída, 22 mensagens para enviar, log com aviso e botão Confirmar entrega](assets/delivery-analysis-results.png){width="800"}

1. Clique em **[!UICONTROL Close]** para corrigir os erros, se houver. Depois de fazer as alterações, reinicie a análise clicando em **[!UICONTROL Analyze]**.

   >[!NOTE]
   >
   >Clique no link **[!UICONTROL Change the main delivery target]** se o número de mensagens para enviar não corresponder às suas expectativas. Essa opção permite alterar a definição da população do target e reiniciar a análise.
   >

1. Após verificar o resultado da análise, clique em **[!UICONTROL Confirm delivery]** para enviar a mensagem para o público alvo principal.


## Configurações de análise {#analysis-settings}

Navegue até a guia **[!UICONTROL Analysis]** das propriedades de entrega para definir configurações para a preparação da mensagem durante a fase de análise.

![Guia Análise de propriedades de entrega com opções de rótulo e código, modo de Aprovação definido como Manual e configurações de FFDA](assets/delivery-properties-analysis-tab.png){width="800"}

Essa guia fornece acesso às seguintes opções:

* **[!UICONTROL Label and code of the delivery]**: as opções nesta seção são usadas para calcular os valores desses campos durante a fase de análise da entrega. O campo **[!UICONTROL Compute the execution folder during the delivery analysis]** calcula o nome da pasta que conterá essa ação de entrega durante a fase de análise.

* **[!UICONTROL Approval mode]**: este campo permite a definição da entrega manual ou automática quando a análise é concluída.

  Se os avisos forem gerados durante a análise (ex.: se certos caracteres estiverem acentuados no assunto da entrega etc.), você poderá configurar a entrega para definir se ela ainda deverá ou não ser executada. Por padrão, o usuário deverá confirmar o envio de mensagens no final da fase de análise: essa é a validação **manual**.

  Selecione outro modo de aprovação na lista suspensa no campo apropriado.

  Os seguintes modos de aprovação estão disponíveis:

  * **[!UICONTROL Manual]**: no final da fase de análise, o usuário deverá confirmar a entrega para começar a enviar. Para fazer isso, clique no botão **[!UICONTROL Start]** para iniciar a entrega.
  * **[!UICONTROL Semi-automatic]**: o envio começa automaticamente se a fase de análise não gerar mensagens de advertência.
  * **[!UICONTROL Automatic]**: o envio começa automaticamente no fim da fase de análise, independentemente do resultado.

* **[!UICONTROL Start job in a detached process]**: essa opção permite iniciar a análise de entrega em um processo separado. A função de análise usa o processo do servidor de aplicativos Adobe Campaign (Web nlserver) por padrão. Ao selecionar essa opção, você garante que a análise será concluída mesmo no caso de falha do servidor de aplicativos.
* **[!UICONTROL Log SQL queries generated during the analysis in the journal]**: essa opção adiciona os logs de consulta SQL ao diário de entrega durante a fase de análise.
* **[!UICONTROL Ignore personalization scripts during sending]**: essa opção permite ignorar a interpretação das diretivas JavaScript encontradas no conteúdo do HTML. Eles serão exibidos como nos conteúdos entregues. Essas diretivas são introduzidas com a tag `<%=`.
