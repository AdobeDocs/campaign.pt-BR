---
title: Trabalhar com o Campaign e o SFDC
description: Saiba como trabalhar com o Campaign e o Salesforce.com
feature: Salesforce Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 1e20f3b9-d1fc-411c-810b-6271360286f9
TQID: 'https://experienceleague.adobe.com/N50ecfMFC641fveGfyxx4W9XvZgWPgddrdpj9KrCHBY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 24%
---
# Trabalhar com o Campaign e o SFDC{#crm-sfdc}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar a conta externa do Salesforce, selecionar tabelas para sincronizar e sincronizar enumerações para poder importar e exportar dados do Salesforce para o Adobe Campaign.

>[!ENDSHADEBOX]

Saiba como configurar o conector do Campaign CRM para conectar o Campaign v8 ao **Salesforce.com**.

Quando a configuração for concluída, a sincronização de dados entre sistemas será realizada por meio de uma atividade dedicada de fluxo de trabalho. [Saiba mais](crm-data-sync.md).

>[!NOTE]
>
>As versões do SFDC com suporte estão detalhadas na [Matriz de compatibilidade](../start/compatibility-matrix.md) do Campaign.

Siga as etapas abaixo para configurar uma conta externa dedicada para importar e exportar dados do Salesforce para o Adobe Campaign.

## Criar a conexão{#new-sfdc-external-account}

Primeiro, você deve criar a conta externa do Salesforce.

1. Navegue pelo nó **[!UICONTROL Administration > Platform > External accounts]** do explorador do Campaign e crie uma conta externa.
1. Conta externa do Select **[!UICONTROL Salesforce.com]** na seção **Type**.
1. Digite as configurações para habilitar a conexão.

   ![Conta externa do Salesforce CRM com campos de conta, senha, token de segurança e versão da API](assets/sfdc-external-account.png)

   Para configurar a conta externa do Salesforce CRM para funcionar com o Adobe Campaign, você precisa fornecer os seguintes detalhes:

   * Insira seu logon do Salesforce no campo **[!UICONTROL Account]**.
   * Digite sua senha do Salesforce.
   * Você pode ignorar o campo **[!UICONTROL Client identifier]**.
   * Copiar/colar seu Salesforce **[!UICONTROL Security token]**
   * Select seu **[!UICONTROL API version]**. As versões da API do SFDC com suporte estão listadas na [Matriz de compatibilidade](../start/compatibility-matrix.md) do Campaign.

1. Select a opção **Habilitar** para ativar a conta no Campaign.

>[!NOTE]
>
>Para aprovar a configuração, você precisa fazer logoff e voltar ao Console do cliente do Adobe Campaign.

## Tabelas do Select a serem sincronizadas{#sfdc-create-tables}

Agora você pode configurar tabelas para sincronizar.

1. Clique no **[!UICONTROL Salesforce CRM configuration wizard...]**.
1. Select as tabelas para sincronizar e iniciar o processo.
1. Verifique o esquema gerado no Adobe Campaign no nó **[!UICONTROL Administration > Configuration > Data schemas]**.

   Exemplo de um esquema **Salesforce** importado no Campaign:

   ![Lista de esquemas de dados filtrada no Salesforce mostrando o esquema de origem do Salesforce CRM importado](assets/sfdc-schemas.png)

## Sincronize as enumerações{#sfdc-enum-sync}

Após a criação do esquema, você pode sincronizar enumerações automaticamente do Salesforce para o Adobe Campaign.

1. Abra o assistente no link **[!UICONTROL Synchronizing enumerations...]**.
1. O Select inclui a lista discriminada do Adobe Campaign que corresponde à lista discriminada do Salesforce.
É possível substituir todos os valores de uma enumeração do Adobe Campaign pelos valores do CRM: para fazer isso, selecione **[!UICONTROL Yes]** na coluna **[!UICONTROL Replace]**.

   ![Caixa de diálogo de sincronização de enumerações mapeando enumerações do CRM para enumerações do Campaign com a coluna Replace](assets/sfdc-enum.png)

1. Clique em **[!UICONTROL Next]** e depois em **[!UICONTROL Start]** para começar a importar as listas discriminadas.

1. Navegue pelo nó **[!UICONTROL Administration > Platform > Enumerations]** para verificar os valores importados. Saiba mais sobre enumerações em [configurações da interface do Campaign](../config/ui-settings.md).

O Adobe Campaign e o Salesforce.com agora estão conectados. Você pode configurar a sincronização de dados entre os dois sistemas.

Para sincronizar dados entre dados do Adobe Campaign e do SFDC, crie um fluxo de trabalho e use a atividade **[!UICONTROL CRM connector]**.

Saiba mais sobre a sincronização de dados [nesta página](crm-data-sync.md).

Saiba mais sobre o gerenciamento de enumeração no Campaign [nesta página](../config/enumerations.md).
