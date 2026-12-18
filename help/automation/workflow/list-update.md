---
product: campaign
title: Atualizar lista
description: Atualizar lista
feature: Workflows, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: abb7f777-0b4a-4bf2-bcb6-32264f340a58
TQID: 'https://experienceleague.adobe.com/jUe51eJ7c3SJn-Lggdn4mmMzpdzsfckpY1FwpbswcxI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-wordcount: '573'
ht-degree: 78%
---
# Atualizar lista{#list-update}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como armazenar uma população em uma lista de destinatários, criar a lista com um nome calculado e removê-la ou adicioná-la para poder controlar o conteúdo da lista em cada atualização.

>[!ENDSHADEBOX]

Uma atividade **List update** armazena a população especificada na transição em uma lista de destinatários.

![Editor de atividade de atualização de lista com Especificado explicitamente selecionado, a pasta Listas e as opções de tipo de salvamento.](assets/s_user_segmentation_update_group.png)

A lista pode ser selecionada na lista de grupos existentes.

Ele também pode ser criado por meio das opções **[!UICONTROL Create the list if necessary (Computed name)]** e **[!UICONTROL Create the list if necessary (Computed Folder and Name)]**. Essas opções permitem selecionar o rótulo de sua escolha para criar uma lista e, posteriormente, a pasta na qual ela será salva. O rótulo também pode ser gerado automaticamente inserindo campos dinâmicos ou um script. Os diferentes campos dinâmicos estão disponíveis no menu pop-up à direita do rótulo.

![Listar atividade de atualização com Criar a lista se necessário (Nome computado) selecionada e um script de rótulo computado.](assets/s_user_segmentation_update_list_calc.png)

Se a lista já existe, os destinatários são adicionados ao conteúdo existente, a menos que a opção **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** esteja habilitada. Nesse caso, o conteúdo da lista é excluído antes da atualização.

Se desejar que a lista criada ou atualizada use uma tabela diferente da tabela destinatário, marque a opção **[!UICONTROL Create or use a list with its own table]**.

Para usar a opção, as tabelas específicas devem ter sido configuradas em sua instância do Adobe Campaign.

Geralmente, salvar um target em uma lista marca o final de um fluxo de trabalho. Por padrão, a atividade **[!UICONTROL List update]** não tem uma transição de saída. Marque a opção **[!UICONTROL Generate an outbound transition]** para adicionar uma.

![Ícone do botão Reproduzir para o link do vídeo.](assets/do-not-localize/how-to-video.png) [Descubra como criar uma lista de destinatários pelo Explorer em vídeo](#video)

## Exemplo: atualização de lista {#example--list-update}

No exemplo a seguir, a atividade de atualização da lista segue uma consulta direcionada a homens com mais de 30 anos vivendo na França. A lista será inicialmente criada a partir dos resultados da consulta. Ela será atualizada sempre que for iniciada a partir do fluxo de trabalho. Ela pode, por exemplo, ser usada regularmente para ofertas promocionais direcionadas em campanhas.

1. Adicione um **[!UICONTROL list update activity]** diretamente após uma consulta, depois abra-a para editá-la.

   Para obter mais informações sobre como criar uma consulta em um fluxo de trabalho, consulte [Query](query.md).

1. É possível selecionar um rótulo para a atividade.
1. Selecione a opção **[!UICONTROL Create the list if necessary (Calculated name)]** para mostrar que a lista é criada quando o primeiro fluxo de trabalho é executado e, em seguida, atualizada com as execuções seguintes.
1. Selecione a pasta na qual deseja salvar a lista.
1. Insira um rótulo para a lista. É possível inserir campos dinâmicos para gerar automaticamente o nome a partir da lista. Neste exemplo, a lista tem o mesmo nome que a consulta para identificar facilmente seu conteúdo.
1. Deixe a opção **[!UICONTROL Purge the list if it exists (otherwise add to the list)]** marcada para excluir os destinatários que não correspondem aos critérios de direcionamento e para inserir os novos na lista.
1. Deixe a opção **[!UICONTROL Create or use a list with its own table]** também marcada.
1. Deixe a opção **[!UICONTROL Generate an outbound transition]** desmarcada.
1. Clique em **[!UICONTROL Ok]** e inicie o fluxo de trabalho.

   ![Atividade de atualização de lista definida para criar a lista M_WestUS_18-30 na pasta Listas, com a opção de limpeza e reutilização marcada.](assets/s_user_segmentation_update_list_calc_example.png)

   A lista de destinatários correspondentes é então criada ou atualizada.

## Parâmetros de entrada {#input-parameters}

* tableName
* esquema

Identifica a população a ser salva no grupo.

## Parâmetros de saída {#output-parameters}

* groupId: Identificador de grupo.

## Tutorial em vídeo {#video}

Este vídeo mostra como criar uma lista de destinatários pelo Explorer.

>[!VIDEO](https://video.tv.adobe.com/v/31866?captions=por_br)

Vídeos explicativos extras sobre o Campaign estão disponíveis [aqui](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=pt-BR){target="_blank"}.