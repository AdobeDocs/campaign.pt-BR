---
title: Sincronização de dados dos Conectores CRM
description: Gerenciar dados entre o Campaign e o CRM
feature: Salesforce Integration, Microsoft CRM Integration
version: Campaign v8, Campaign Classic v7
role: Admin
level: Beginner
exl-id: 2a7ae88e-d47f-416b-84cd-986ab9be6aef
TQID: 'https://experienceleague.adobe.com/VhceB0hYF1J8cXouqmY3wgqYLkmVoBRFBVaIwa1VNr8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1576'
ht-degree: 49%
---
# Sincronizar dados entre o Campaign e o CRM {#data-synchronization}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como importar objetos do seu CRM com o Automatic index, exportar dados para o seu CRM em lotes e processar erros, para que você possa realizar exportações mais rápidas e iniciar o processo com segurança em caso de erros.

>[!ENDSHADEBOX]

A sincronização de dados entre o Adobe Campaign e o seu CRM é gerenciada pela atividade de fluxo de trabalho do **Conector de CRM**.

Por exemplo, para importar os dados do Microsoft Dynamics para o Adobe Campaign, crie o seguinte tipo de fluxo de trabalho:

![Importar fluxo de trabalho do MS Dynamics: atividades de Conector de CRM, Enriquecimento, Eliminação de Duplicação e Atualização de dados em sequência](assets/ms-dyn-wf.png)

Esse fluxo de trabalho importa contatos por meio do Microsoft Dynamics, sincroniza com os dados existentes do Adobe Campaign, exclui os contatos duplicados e atualiza o banco de dados do Adobe Campaign.

A atividade **[!UICONTROL CRM Connector]** precisa ser configurada para sincronizar dados.

![Atividade do Conector do CRM definida para Importar do CRM com o Microsoft Dynamics CRM, objeto de Contato e campos remotos](assets/crm-connector-ms-dyn.png)

Com essa atividade, você pode:

* Importar do CRM - [Saiba mais](#importing-from-the-crm)
* Exportar para o CRM - [Saiba mais](#exporting-to-the-crm)
* Importar objetos excluídos no CRM - [Saiba mais](#importing-objects-deleted-in-the-crm)
* Excluir objetos no CRM - [Saiba mais](#deleting-objects-in-the-crm)

![Lista de Tipos de Conector do CRM com Importar do CRM, Exportar para o CRM, Importar objetos excluídos no CRM e Excluir objetos](assets/crm-remote-op.png)

Select a conta externa que corresponde ao CRM que você deseja configurar a sincronização, e depois selecione o objeto a ser sincronizado: contas, oportunidades, clientes potencias, contatos, etc.

![Lista de objetos Remotos do Conector do CRM do Salesforce CRM com Contato selecionado](assets/crm-remote-obj.png)

A configuração dessa atividade depende do processo a ser executado. Várias configurações são detalhadas abaixo.

## Importar do CRM {#importing-from-the-crm}

Para importar dados por meio do CRM no Adobe Campaign, você precisa criar o seguinte tipo de fluxo de trabalho:

![Importar fluxo de trabalho com um Conector CRM de Usuários, uma pasta do Select, uma atualização de Usuário e Salvar as últimas atividades de atualização de Usuário](assets/crm-wf-import.png)

1. Selecione uma operação **[!UICONTROL Import from the CRM]**.
1. Na lista suspensa **[!UICONTROL Remote object]**, selecione o objeto a ser importado. Esse objeto corresponde a uma das tabelas criadas no Adobe Campaign durante a configuração do conector.
1. Na seção **[!UICONTROL Remote fields]**, insira os campos que serão importados.

   Para adicionar um campo, clique no botão **[!UICONTROL Add]** na barra de ferramentas e, em seguida, clique no ícone **[!UICONTROL Edit expression]**.

   Se necessário, altere o formato dos dados usando a lista suspensa das colunas **[!UICONTROL Conversion]**. Os possíveis tipos de conversão são detalhados em [Formato dos dados](#data-format).

   >[!CAUTION]
   >
   >O identificador do registro no CRM é obrigatório para vincular objetos no CRM e no Adobe Campaign. Ele é adicionado automaticamente quando a caixa é aprovada.
   >
   >A última data de modificação no lado do CRM também é obrigatória para importações de dados incrementais.

1. Você pode filtrar os dados a serem importados com base nas suas necessidades. Para fazer isso, clique em **[!UICONTROL Edit the filter...]**.

   No exemplo a seguir, o Adobe Campaign só importará contatos nos quais algumas atividades foram registradas desde 1º de novembro de 2021.

   ![Editar caixa de diálogo de filtro com a condição Última Atividade após 01/12/2021 para a importação do Conector CRM](assets/crm-task-import-filter.png)

   >[!CAUTION]
   >
   >As limitações relacionadas aos modos do filtro de dados são detalhadas em [Filtrar dados](#filtering-data).

1. O Select tem a opção **[!UICONTROL Use automatic index...]** para gerenciar automaticamente a sincronização de objetos incrementais entre seu CRM e o Adobe Campaign, dependendo da data e da última modificação.

   Para obter mais informações, consulte [Gerenciar variáveis](#variable-management).

### Gerenciar variáveis {#variable-management}

Ative a opção **[!UICONTROL Automatic index]** para coletar apenas objetos modificados desde a última importação.

![Usar caixa de diálogo de índice automático com a opção de índice Automático, o nome da opção e o campo de Índice LastReferencedDate](assets/use-auto-index.png)

A data da última sincronização é armazenada em uma opção especificada na janela de configuração, por padrão: **LASTIMPORT_&lt;%=instance.internalName%>_&lt;%=activityName%>**.

>[!NOTE]
>
>Essa nota se aplica somente à atividade genérica **[!UICONTROL CRM Connector]**. Para outras atividades do CRM, o processo é automático.
>
>Essa opção deve ser criada e preenchida manualmente em **[!UICONTROL Administration]** > **[!UICONTROL Platform]** > **[!UICONTROL Options]**. Deve ser uma opção de texto e seu valor precisa corresponder ao seguinte formato: **`yyyy/MM/dd hh:mm:ss`**.
> 
>Você precisa atualizar essa opção manualmente para qualquer outra importação.

É possível especificar o campo do CRM remoto que será levado em consideração para identificar as alterações mais recentes.

Por padrão, os seguintes campos são usados (na ordem especificada):

* Para o Microsoft Dynamics: **modifiedon**,
* Para o Salesforce.com: **LastModifiedDate**, **SystemModstamp**.

A ativação da opção **[!UICONTROL Automatic index]** gera três variáveis que podem ser usadas no fluxo de trabalho de sincronização por meio de uma atividade do tipo **[!UICONTROL JavaScript code]**. Essas atividades são:

* **vars.crmOptionName**: nome da opção que contém a data de última importação.
* **vars.crmStartImport**: data inicial (incluída) da última importação de dados.
* **vars.crmEndDate**: data final (excluída) da última importação de dados.

  >[!NOTE]
  >
  >Essas datas são exibidas no seguinte formato: **`yyyy/MM/dd hh:mm:ss`**.

### Filtrar dados {#filtering-data}

Para garantir uma operação eficiente com os vários CRMs, os filtros precisam ser criados com as seguintes regras:

* Cada nível de filtragem só pode usar um tipo de operador.
* O operador AND NOT não é suportado.
* Comparações podem dizer respeito somente a valores nulos (tipo &quot;está vazio&quot;/&quot;não está vazio&quot;) ou números. Isso significa que o valor (coluna à direita) é avaliado e o resultado dessa avaliação deve ser um número. Portanto, as comparações do tipo JOIN não são compatíveis.
* O valor contido na coluna à direita é avaliado em JavaScript.
* Não há suporte para comparações JOIN.
* A expressão na coluna à esquerda deve ser um campo. Ele não pode ser uma combinação de várias expressões, um número, etc.

### Ordenar por {#order-by}

No Microsoft Dynamics e no Salesforce.com, você pode classificar os campos remotos a serem importados em ordem crescente ou decrescente.

Para fazer isso, clique no link **[!UICONTROL Order by]** e adicione as colunas à lista.

A ordem das colunas na lista é a ordem de classificação:

![Ordenar por classificação de diálogo por Level_c em ordem decrescente e por MailingCity](assets/crm-import-order.png)

### Identificação de registro {#record-identification}

Em vez de importar elementos incluídos (e possivelmente filtrados) no CRM, você pode usar uma população calculada anteriormente no workflow.

Para fazer isso, selecione a opção **[!UICONTROL Use the population calculated upstream]** e especifique o campo que contém o identificador remoto.

Em seguida, selecione os campos da população de entrada que deseja importar, conforme mostrado abaixo:

![Conector do CRM com Uso da população calculada upstream selecionado e campos remotos AccountId e Id](assets/use-population-calc-upstream.png)

## Exportar para o CRM {#exporting-to-the-crm}

Exporte dados do Adobe Campaign para seu CRM para copiar todo o conteúdo para o banco de dados do CRM.

Para exportar dados para seu CRM, crie o seguinte tipo de fluxo de trabalho:

![Fluxo de trabalho de exportação do CRM: Agendador, consulta sobre clientes potenciais a serem exportados, Conector MsCrm de cliente potencial exportado e Atualizar clientes potenciais](assets/crm-export-diagram.png)

1. Selecione uma operação **[!UICONTROL Export to CRM]**.
1. Vá para a lista suspensa **[!UICONTROL Remote object]** e selecione o objeto a ser exportado. Esse objeto corresponde a uma das tabelas criadas no Adobe Campaign durante a configuração do conector.

   >[!CAUTION]
   >
   >A função de exportação da atividade **[!UICONTROL CRM Connector]** pode inserir ou atualizar campos no seu CRM. Para habilitar atualizações de campo no CRM, especifique a chave primária da tabela remota. Se a chave estiver ausente, os dados serão inseridos, em vez de serem atualizados.

1. Se precisar executar exportações mais rápidas, marque a opção **[!UICONTROL Export in Batches]**.

   ![Conector do CRM definido para Exportar para o CRM com a opção Exportar em Lotes selecionada](assets/crm-export-batch.png)

1. Na seção **[!UICONTROL Mapping]**, clique em **[!UICONTROL New]** para especificar os campos que serão exportados e o mapeamento deles no seu CRM.

   Para adicionar um campo, clique no botão **[!UICONTROL Add]** na barra de ferramentas e, em seguida, clique no ícone **[!UICONTROL Edit expression]**.

   >[!NOTE]
   >
   >Se nenhuma correspondência for definida para um campo, os valores não poderão ser atualizados: eles são inseridos diretamente no CRM.

   Se necessário, altere o formato dos dados usando a lista suspensa das colunas **[!UICONTROL Conversion]**. Os possíveis tipos de conversão são detalhados em [Formato dos dados](#data-format).

   >[!NOTE]
   >
   >A lista de registros a serem exportados e o resultado da exportação são salvas em um arquivo temporário que permanece acessível até que o fluxo de trabalho seja concluído ou reiniciado. Isso permite que você inicie o processo com segurança em caso de erros.

## Configurações adicionais {#additional-configurations}

### Formato dos dados {#data-format}

É possível converter o formato dos dados de forma instantânea ao importá-los para ou do seu CRM.

Para fazer isso, selecione a conversão a ser aplicada na coluna correspondente.

![CreatedDate de campo remoto com a lista de conversão: Padrão, Somente data, Sem deslocamento de tempo, Copiar/Colar](assets/crm-task-import.png)

O modo **[!UICONTROL Default]** aplica conversão automática de dados, que na maioria dos casos é igual a copiar/colar os dados. No entanto, o gerenciamento de fuso horário é aplicado.

Outras conversões possíveis são:

* **[!UICONTROL Date only]**: exclui os campos do tipo Data + Hora.
* **[!UICONTROL Without time offset]**: cancela o gerenciamento de fuso horário aplicado no modo padrão.
* **[!UICONTROL Copy/Paste]**: usa dados brutos como cadeias de caracteres (sem conversão).

### Processamento de erros {#error-processing}

Dentro da estrutura de importações ou exportações de dados, é possível aplicar um processo específico a erros e rejeições. Para fazer isso, selecione as opções **[!UICONTROL Keep the rejections in a file]** e **[!UICONTROL Process errors]** na guia **[!UICONTROL Behavior]**.

![Guia Comportamento do CRM Connector com Manter as rejeições em um arquivo e Processar erros selecionados](assets/crm-export-options.png)

Essas opções adicionam as transições de saída relacionadas.

![Atividade do Conector do CRM em um fluxo de trabalho com as transições de saída Erro, OK, Rejeitar e Continuar](assets/crm-export-transitions.png)

Em seguida, insira as atividades relevantes para processar dados. Por exemplo, adicione uma atividade **Wait** e agende novas tentativas para erros.

A transição **[!UICONTROL Reject]** de saída permite que você acesse o esquema de saída que contém as colunas específicas relevantes para mensagens e códigos de erro. Para o Salesforce.com, essa coluna é **errorSymbol** (símbolo de erro, diferente do código de erro), **errorMessage** (descrição do contexto de erro).

## Importar objetos excluídos no CRM {#importing-objects-deleted-in-the-crm}

Você pode importar objetos excluídos do seu CRM para o Adobe Campaign.

1. Selecione uma operação **[!UICONTROL Import objects deleted in the CRM]**.
1. Vá até a lista suspensa **[!UICONTROL Remote object]** e selecione o objeto relacionado ao processo. Esse objeto corresponde a uma das tabelas criadas no Adobe Campaign durante a configuração do conector.
1. Especifique o período de exclusão que será considerado nos campos **[!UICONTROL Start date]** e **[!UICONTROL End date]** (as datas estão incluídas).

   >[!CAUTION]
   >
   >O período de exclusão deve coincidir com as limitações específicas do CRM. Por exemplo, para Salesforce.com, elementos excluídos há mais de 30 dias não podem ser recuperados.

## Excluir objetos no CRM {#deleting-objects-in-the-crm}

Para excluir objetos no seu CRM, especifique a chave primária dos elementos remotos a serem excluídos.

A guia **[!UICONTROL Behavior]** permite habilitar o processamento de rejeições. Essa opção gera uma segunda transição de saída para a atividade **[!UICONTROL CRM connector]**. Para obter mais informações, consulte [Processamento de erros](#error-processing).
