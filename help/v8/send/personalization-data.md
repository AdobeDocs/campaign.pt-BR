---
title: Fontes de dados do Personalization
description: Saiba quais fontes podem ser usadas para personalização
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 711256e2-ab77-404a-b052-6793a85da193
TQID: 'https://experienceleague.adobe.com/r-UxRa9G2ekC1yUYJnJB9WBRJckcdqE4JfHaf5Ia9vE'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '664'
ht-degree: 42%
---
# Fontes de dados do Personalization{#personalization-data}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar dados de personalização do banco de dados do Campaign, um arquivo externo e uma fonte FDA, e otimize a personalização para poder melhorar o desempenho da análise de entrega ao processar grandes volumes de dados.

>[!ENDSHADEBOX]

Os dados do Personalization podem ser recuperados de vários tipos de fontes: fonte de dados do banco de dados do Campaign, fonte de dados do arquivo externo ou fonte de dados do banco de dados externo.

## Fonte de dados do banco de dados do Campaign

No caso mais comum, os dados de personalização são armazenados no banco de dados. Por exemplo, &quot;campos de personalização de recipient&quot; são todos os campos definidos na tabela de recipients, campos padrão (normalmente: sobrenome, nome, endereço, cidade, data de nascimento etc.) ou campos personalizados.

![Campos de personalização de campanha em um email](assets/perso-campaign-datasource.png)


## Fonte de dados de arquivo externo

Você pode usar um arquivo externo contendo todos os campos definidos em colunas. Esse arquivo é usado como entrada durante uma definição de delivery de mensagem. Você pode optar por inserir esses perfis no banco de dados ou não.

Para selecionar o arquivo a ser usado como fonte de dados, navegue até o link Para na janela de criação da mensagem e selecione a opção **Definido em um arquivo externo**. Depois que o arquivo for carregado, acesse os dados do recipient nas opções de personalização, a partir da entrada **Fields do arquivo**.

![Dados do Personalization de um arquivo](assets/perso-from-file.png)


## Fonte de dados FDA

Os dados do Personalization podem ser extraídos de uma tabela externa por meio do [Federated Data Access](../connect/fda.md).  Se você quiser realizar a personalização de deliveries usando dados do banco de dados externo, colete os dados para usar em um workflow para torná-lo disponível em uma tabela temporária.

Para fazer isso, adicione uma atividade **Query** no fluxo de trabalho de direcionamento e use o link **Add data...** para selecionar o banco de dados externo. Processo detalhado disponível em [Adicionar dados](../../automation/workflow/query.md#adding-data).

Em seguida, use os dados da tabela temporária para personalizar sua entrega. Após configurar a atividade de consulta, acesse os dados externos nas opções de personalização, a partir da entrada **Target extension**.

![Dados do Personalization de um banco de dados externo](assets/perso-external-db.png)

Ao usar dados externos acessados na FDA, é recomendável pré-processar a personalização da mensagem em um fluxo de trabalho dedicado usando a opção **Prepare the personalization data with a workflow**, conforme detalhado abaixo.

### Otimizar personalização {#optimize-personalization}

Você pode otimizar a personalização usando uma opção dedicada: **[!UICONTROL Prepare the personalization data with a workflow]**, disponível na guia **[!UICONTROL Analysis]** das propriedades de entrega.

Durante a análise de entrega, essa opção cria e executa automaticamente um fluxo de trabalho que armazena todos os dados vinculados ao Target em uma tabela temporária, incluindo dados de tabelas vinculadas na FDA.

Marcar essa opção pode melhorar muito o desempenho da análise de entrega quando muitos dados estão sendo processados, especialmente se os dados de personalização vêm de uma tabela externa por meio do FDA. [Saiba mais](../connect/fda.md).

Para usar essa opção, siga as etapas abaixo:

1. Crie uma campanha.
1. Na guia **[!UICONTROL Targeting and workflows]** da campanha, adicione uma atividade de **Query** ao fluxo de trabalho.
1. Adicione uma atividade **[!UICONTROL Email delivery]** ao fluxo de trabalho e depois a abra.
1. Vá até a guia **[!UICONTROL Analysis]** do **[!UICONTROL Delivery properties]** e selecione a opção **[!UICONTROL Prepare the personalization data with a workflow]**.
1. Configure a entrega e comece o fluxo de trabalho para iniciar a análise.

Depois que a análise é feita, os dados da personalização são armazenados em uma tabela temporária por meio de um fluxo de trabalho temporário criado em tempo real durante a análise.

Este fluxo de trabalho não está visível na interface do Adobe Campaign. É para ser apenas um meio técnico para armazenar e manipular rapidamente os dados de personalização.

Após a conclusão da análise, vá para as **[!UICONTROL Properties]** do fluxo de trabalho e selecione a guia **[!UICONTROL Variables]**. Você pode ver o nome da tabela temporária que pode ser usada para fazer uma chamada SQL para exibir as IDs que ela contém.

## Dados do Personalization em um workflow

Quando um delivery é criado no contexto de um workflow, você pode usar os dados da tabela de workflow temporário. Os dados armazenados na tabela de trabalho temporária do workflow estão disponíveis para tarefas de personalização. Os dados podem ser usados nos campos de personalização.

Esses dados são agrupados no menu **[!UICONTROL Target extension]**. Para obter mais informações, consulte [Aproveitar dados de destino](../../automation/workflow/use-workflow-data.md#target-data).
