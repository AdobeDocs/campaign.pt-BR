---
product: campaign
title: Rastrear uma campanha
description: Saiba como rastrear uma campanha com o Marketing distribuído do Campaign
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 9904c1c6-c233-4aa2-a237-338ebde15661
TQID: https://experienceleague.adobe.com/v-ZkfPAMBCbVOb0FheuwmYILdV4uFjbGu6cv2uoKccc
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '610'
ht-degree: 68%
---
# Rastrear uma campanha{#tracking-a-campaign}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como filtrar pacotes, editar pacotes, cancelar um pacote e reinicializar um pacote para poder acompanhar os pedidos de campanha por entidade e status locais.

>[!ENDSHADEBOX]

Os operadores de entidade central podem rastrear pedidos de campanha na lista de pacotes de campanha.

Isso permite:

* [Pacotes de filtro](#filter-packages),
* [Edição de pacotes](#edit-packages),
* [Cancelamento de um pacote](#cancel-a-package),
* [Reinicializar um pacote](#reinitializing-a-package).

## Pacotes de filtro {#filter-packages}

Na guia **[!UICONTROL Campaigns]**, é possível exibir a lista de **[!UICONTROL Campaign packages]** que reagrupa todas as campanhas de marketing distribuído existentes. Você pode filtrar esta lista para exibir apenas as campanhas publicadas, atrasadas, com aprovação pendente etc. Para isso, clique nos links na parte superior desta visualização ou use o link **[!UICONTROL Filter list]** e selecione o status do pacote da campanha que deseja exibir.

![Lista de pacotes de campanha com o filtro de status aberto: Em edição, Aprovação pendente, Aprovado, Rejeitado e muito mais.](assets/mkg_dist_catalog_filter.png)

## Edição de pacotes {#edit-packages}

A página **[!UICONTROL Campaign packages]** permite visualizar o resumo de cada pacote.

Este resumo mostra as seguintes informações: rótulo, tipo de campanha, bem como o nome da campanha da qual foi criada e a pasta.

Clique no nome do pacote para editá-lo. Você também pode visualizar pedidos por suas entidades locais e pelo seus status.

Essas informações também estão disponíveis na visualização **[!UICONTROL Campaign orders]**, que lista todas as ordens.

![Lista de pedidos de campanha mostrando cada pedido com sua entidade local, campanha e status (Disponível ou Cancelado).](assets/mkg_dist_catalog_op_command_details.png)

O operador central pode editar o pedido. Há duas maneiras de fazer isso:

1. O operador pode clicar no nome do pedido para editá-lo: isso exibe o detalhe do pedido.

   ![Clicar em um pedido na lista de pedidos do Campaign abre seu painel com status, pacote, entidade local e aprovações.](assets/mkg_dist_catalog_op_command_edit1.png)

   A guia **[!UICONTROL Edit > General]** permite visualizar informações inseridas pela entidade local quando solicita a campanha.

   ![Guia Edição de Pedido, Geral: rótulo, entidade organizacional, operador atribuído, status e comentário da entidade local.](assets/mkg_dist_catalog_op_command_edit1a.png)

1. O operador pode clicar no rótulo do pacote de campanha para editá-lo e alterar determinadas configurações.

   ![Abrindo um pacote da lista e, em seguida, um de seus pedidos de campanha, cada um mostrando seu painel.](assets/mkg_dist_catalog_op_command_edit2.png)

## Cancelamento de um pacote {#cancel-a-package}

A entidade central pode cancelar um pacote de campanha a qualquer momento.

Clique em **[!UICONTROL Cancel]** no **[!UICONTROL Dashboard]** do pacote de campanha.

![O botão Cancelar o pacote no Painel do pacote abre a caixa de diálogo Ação no pacote com um campo Comentário.](assets/mkg_dist_cancel_op_from_dashboard.png)

O campo **[!UICONTROL Comment]** permite justificar o cancelamento.

Para **campanhas locais**, cancelar um pacote o remove da lista de campanhas de marketing disponíveis.

Para **campanhas colaborativas**, cancelar um pacote aciona várias ações:

1. Quaisquer pedidos relacionados a este pacote serão cancelados,

   ![Painel do pacote cancelado listando seus pedidos de campanha, cada um com o status Cancelado.](assets/mkg_dist_mutual_op_cancelled.png)

1. A campanha de referência é cancelada e todos os processos ativos (fluxos de trabalho, entregas) são interrompidos,

   ![Painel de campanha de referência cancelado com seus deliveries de email e SMS exibidos como Parados.](assets/mkg_dist_mutual_op_cancelled1.png)

1. Uma notificação é enviada a todas as entidades locais relacionadas.

   ![Cancelamento de email de pacote notificando uma entidade local de que a campanha foi cancelada centralmente.](assets/mkg_dist_mutual_op_cancelled2.png)

Os pacotes cancelados ainda podem ser acessados e reiniciados pela entidade central (veja abaixo) se necessário. Eles só serão oferecidas às entidades locais quando forem aprovados e iniciados. O processo de reinicialização de pacote é mostrado abaixo.

## Reinicializar um pacote {#reinitializing-a-package}

Os pacotes de campanha que já foram publicados podem ser reiniciados, modificados e disponibilizados às entidades locais.

1. Selecione o pacote desejado.
1. Clique no link **[!UICONTROL Reinitialize the package to reuse it]** e clique em **[!UICONTROL OK]**.

   ![Reinicialize a caixa de diálogo de confirmação do pacote: o status torna-se Being edited, com o botão OK.](assets/mkg_dist_mutual_op_reinit.png)

1. Clique em **[!UICONTROL Save]** para aprovar o pacote reinicialização.

   ![Painel de pacote cancelado com o botão Salvar realçado para aprovar a reinicialização.](assets/mkg_dist_mutual_op_reinit2.png)

1. O status do pacote muda para **[!UICONTROL Being edited]**. Modifique, aprove e publique ele novamente para restaurá-lo na lista de pacotes de campanha.

>[!NOTE]
>
>Você também pode reinicializar pacotes de campanha cancelados.
