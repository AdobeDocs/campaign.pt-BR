---
product: campaign
title: Compactar e criptografar arquivos
description: Saiba como compactar e criptografar arquivos exportados e descompactar e descriptografar arquivos importados nos workflows do Campaign
feature: Data Management, Encryption
version: Campaign v8, Campaign Classic v7
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 4596638c-d75a-4e07-a2d8-5befcaad3430
TQID: 'https://experienceleague.adobe.com/mnkVYu3ibG6yFi1Zd5q1b1-CnzdheG8xvmM8q92-8vQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: d0dbac2b-cbd2-42b3-956e-60af02966728
    internal-label: Encryption
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1281'
ht-degree: 75%
---

# Compactar e criptografar arquivos {#compress-and-encrypt-files}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como compactar ou criptografar arquivos antes de exportar e descompactar ou descriptografar antes de importar, para poder exportar dados para um servidor SFTP em um arquivo criptografado e importar dados criptografados em um sistema externo.

>[!ENDSHADEBOX]

O Adobe Campaign permite exportar arquivos compactados ou criptografados e importar arquivos compactados ou criptografados. Você aplica um pós-processamento ao arquivo ao exportá-lo ou um pré-processamento antes de carregá-lo.

## Pré-requisitos {#prerequisites}

Para compactar, descompactar, criptografar ou descriptografar arquivos:

1. Use o [Painel de Controle](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=pt-BR){target="_blank"} para gerenciar suas chaves GPG:

   * Para **criptografar** dados exportados, instale um par de chaves GPG para sua instância. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/control-panel/using/instances-settings/gpg-keys-management#encrypting-data){target="_blank"}
   * Para **descriptografar** dados importados, gere um par de chaves públicas/privadas. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/control-panel/using/instances-settings/gpg-keys-management#decrypting-data){target="_blank"}

   >[!NOTE]
   >
   >O Painel de controle do Campaign é acessível somente a usuários administradores. As etapas para conceder acesso de Administrador a um usuário estão detalhadas [nesta página](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=pt-BR#discover-control-panel){target="_blank"}. [Saiba mais sobre o Painel de Controle](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=pt-BR){target="_blank"}.

1. Entre em contato com o [Atendimento ao cliente da Adobe](https://helpx.adobe.com/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html){target="_blank"} para ter os utilitários necessários (por exemplo, GPG ou GZIP) instalados no servidor.

## Compactar ou criptografar um arquivo antes da exportação {#zipping-or-encrypting-a-file}

O Adobe Campaign permite exportar arquivos compactados ou criptografados. Ao definir uma exportação por meio da atividade **[!UICONTROL Data extraction (file)]**, é possível definir um pós-processamento para compactar ou criptografar o arquivo.

Em seguida, você pode usar comandos ou códigos na guia **[!UICONTROL Script]** da atividade ou em uma atividade **[!UICONTROL JavaScript code]**. Um exemplo é apresentado no caso de uso abaixo.

**Tópicos relacionados:**

* [Descompactar ou descriptografar um arquivo antes da importação](#unzipping-or-decrypting-a-file-before-processing)
* [Atividade de extração de dados (arquivo)](https://experienceleague.adobe.com/pt-br/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file){target="_blank"}

### Caso de uso: criptografar e exportar dados usando uma chave instalada no Painel de controle {#use-case-gpg-encrypt}

Nesse caso de uso, criaremos um fluxo de trabalho para criptografar e exportar dados usando uma chave instalada no Painel de controle.

![](assets/how-to-video.png) [Conheça este recurso no vídeo](#video-encrypt)

As etapas para executar esse caso de uso são as seguintes:

1. Gere um par de chaves GPG (público/privado) usando um utilitário GPG e, em seguida, instale a chave pública no Painel de controle. As etapas detalhadas estão disponíveis na [documentação do Painel de controle](https://experienceleague.adobe.com/pt-br/docs/control-panel/using/instances-settings/gpg-keys-management#encrypting-data).

1. No Campaign, crie um workflow para exportar os dados e criptografá-los usando a chave privada que foi instalada por meio do Painel de controle do Campaign. Para fazer isso, criaremos um fluxo de trabalho da seguinte maneira:

   ![](assets/gpg-workflow-encrypt.png)

   * Atividade **[!UICONTROL Query]**: neste exemplo, queremos executar uma consulta para direcionar os dados do banco de dados que queremos exportar.
   * Atividade **[!UICONTROL Data extraction (file)]**: extrair os dados em um arquivo.
   * Atividade **[!UICONTROL JavaScript code]**: criptografar os dados que serão extraídos.
   * Atividade **[!UICONTROL File transfer]**: enviar os dados para uma fonte externa (neste exemplo, um servidor SFTP).

1. Configure a atividade **[!UICONTROL Query]** para direcionar os dados desejados a partir do banco de dados. Consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=pt-BR){target="_blank"}.

1. Abra a atividade **[!UICONTROL Data extraction (file)]** e configure-a de acordo com suas necessidades. Os conceitos globais sobre como configurar a atividade estão disponíveis na [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/automation/workflows/wf-activities/action-activities/extraction-file){target="_blank"}.

   ![](assets/gpg-data-extraction.png)

1. Abra a atividade **[!UICONTROL JavaScript code]** e copie e cole o comando abaixo para criptografar os dados que serão extraídos.

   >[!IMPORTANT]
   >
   >Substitua o valor **impressão digital** do comando pela impressão digital da chave pública instalada no Painel de controle.

   ```
   var cmd='gpg ';
   cmd += ' --trust-model always';
   cmd += ' --batch --yes';
   cmd += ' --recipient fingerprint';
   cmd += ' --encrypt --output ' + vars.filename + '.gpg ' + vars.filename;
   execCommand(cmd,true);
   vars.filename=vars.filename + '.gpg'
   ```

   ![](assets/gpg-script.png)

1. Abra a atividade **[!UICONTROL File transfer]** e especifique o servidor SFTP para o qual deseja enviar o arquivo. Os conceitos globais sobre como configurar a atividade estão disponíveis na [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=pt-BR){target="_blank"}.

   ![](assets/gpg-file-transfer.png)

1. Agora você pode executar o fluxo de trabalho. Após a execução, o direcionamento de dados pela consulta será exportado para o servidor SFTP em um arquivo .gpg criptografado.

### Tutorial em vídeo {#video-encrypt}

Este vídeo mostra como usar uma chave GPG para criptografar dados.

>[!VIDEO](https://video.tv.adobe.com/v/41332?captions=por_br&quality=12)

## Descompactar ou descriptografar um arquivo antes da importação {#unzipping-or-decrypting-a-file-before-processing}

O Adobe Campaign permite importar arquivos compactados ou criptografados. Antes de ser lido em uma atividade [Carregamento de dados (arquivo)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=pt-BR){target="_blank"}, é possível definir um pré-processamento para descompactar ou descriptografar o arquivo.

>[!IMPORTANT]
>
>Não é possível descompactar arquivos com mais de 4 GB.

Em seguida, você pode usar os comandos de pré-processamento desejados em seus workflows:

1. Adicione e configure uma atividade **[!UICONTROL File transfer]** no fluxo de trabalho.
1. Adicione uma atividade **[!UICONTROL Data loading (file)]** e defina o formato do arquivo.
1. Marque a opção **[!UICONTROL Pre-process the file]**.
1. Selecione o comando de pré-processamento que deseja aplicar.
1. Adicione outras atividades para gerenciar dados provenientes do arquivo.
1. Salve e execute seu fluxo de trabalho.

Um exemplo é apresentado no caso de uso abaixo.

**Tópicos relacionados:**

* [Atividade de carregamento de dados (arquivo)](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=pt-BR){target="_blank"}.
* [Compactar ou criptografar um arquivo antes da exportação](#zipping-or-encrypting-a-file)

### Caso de uso: importação de dados criptografados usando uma chave gerada pelo Painel de controle {#use-case-gpg-decrypt}

Nesse caso de uso, criaremos um fluxo de trabalho para importar dados que foram criptografados em um sistema externo usando uma chave gerada no Painel de controle.

![](assets/how-to-video.png) [Conheça este recurso no vídeo](#video-decrypt)

As etapas para executar esse caso de uso são as seguintes:

1. Use o Painel de controle para gerar um par de chaves (público/privado). As etapas detalhadas estão disponíveis na [documentação do Painel de controle](https://experienceleague.adobe.com/pt-br/docs/control-panel/using/instances-settings/gpg-keys-management#decrypting-data).

   * A chave pública será compartilhada com o sistema externo, que a usará para criptografar os dados que serão enviados para o Campaign.
   * A chave privada será usada pelo Campaign para descriptografar os dados criptografados recebidos.

   ![](assets/gpg_generate.png)

1. No sistema externo, use a chave pública baixada do Painel de controle do Campaign para criptografar os dados que serão importados para o Campaign.

1. No Campaign, crie um workflow para importar os dados criptografados e descriptografá-los usando a chave privada instalada por meio do Painel de controle do Campaign. Para fazer isso, criaremos um fluxo de trabalho da seguinte maneira:

   ![](assets/gpg_import_workflow.png)

   * Atividade **[!UICONTROL File transfer]**: transfere o arquivo de uma fonte externa para o Campaign. Neste exemplo, queremos transferir o arquivo de um servidor SFTP.
   * Atividade **[!UICONTROL Data loading (file)]**: carrega os dados do arquivo no banco de dados e os descriptografa usando a chave privada gerada no Painel de controle.

1. Abra a atividade **[!UICONTROL File transfer]** e especifique a conta externa da qual deseja importar o arquivo .gpg criptografado.

   ![](assets/gpg_key_transfer.png)

   Os conceitos globais sobre como configurar a atividade estão disponíveis na [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=pt-BR){target="_blank"}.


1. Abra a atividade **[!UICONTROL Data loading (file)]** e configure-a de acordo com suas necessidades. Os conceitos globais sobre como configurar a atividade estão disponíveis na [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/action-activities/data-loading-file.html?lang=pt-BR){target="_blank"}.

   Adicione um estágio de pré-processamento à atividade para descriptografar os dados recebidos. Para fazer isso, selecione a opção **[!UICONTROL Pre-process the file]** e **[!UICONTROL Decrypt]** na lista suspensa **[!UICONTROL Command]**:

   ![](assets/gpg_load.png)

   >[!NOTE]
   >
   >Se forem necessárias alterações nos comandos disponíveis, entre em contato com o [Atendimento ao cliente da Adobe](https://helpx.adobe.com/enterprise/admin-guide.html/enterprise/using/support-for-experience-cloud.ug.html) para ajustar as configurações de preProcessCommand.

1. Clique em **[!UICONTROL OK]** para confirmar a configuração da atividade.

1. Agora você pode executar o fluxo de trabalho. Depois de executado, você pode verificar nos logs do fluxo de trabalho se a descriptografia foi executada e se os dados do arquivo foram importados.

   ![](assets/gpg_run.png)

### Tutorial em vídeo {#video-decrypt}

Este vídeo mostra como usar uma chave GPG para descriptografar dados.

>[!VIDEO](https://video.tv.adobe.com/v/41363?captions=por_br&quality=12)
