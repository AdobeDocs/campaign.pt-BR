---
title: Novas APIs do Campaign v8
description: Novas APIs do Campaign v8
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 3%
---
# APIs específicas do Campaign FFDA{#gs-new-api}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como usar as APIs xtk.session.ingest e xtk.session.ingestExt em uma chamada de fluxo de trabalho ou SOAP para inserir, atualizar ou excluir dados para que você possa gerenciar dados entre o banco de dados local do Campaign e o banco de dados na nuvem em uma implantação corporativa (FFDA).

>[!ENDSHADEBOX]

No contexto de uma [implantação corporativa (FFDA)](enterprise-deployment.md), o Campaign v8 vem com duas APIs específicas para gerenciar dados entre o banco de dados local do Campaign e o banco de dados da nuvem. Os pré-requisitos para usá-los são ativar o mecanismo de preparo no esquema. [Saiba mais](staging.md)

* API de assimilação: **xtk.session.ingest**

  Essa API é dedicada somente à Inserção de dados. [Saiba mais](#data-insert-api)

* API de atualização/exclusão de dados: **xtk.session.ingestExt**

  Essa API é usada para atualizar ou excluir dados. [Saiba mais](#data-update-api)

Um fluxo de trabalho integrado dedicado sincronizará os dados no banco de dados da nuvem.

## Inserir dados{#data-insert-api}

A API **xtk.session.ingest** é dedicada somente à Inserção de Dados. Nenhuma atualização/exclusão.

### Inserir sem reconciliação{#insert-no-reconciliation}

**Em um fluxo de trabalho**

Use o seguinte código em uma atividade **Javascript code** para inserir dados no banco de dados na nuvem sem reconciliação:

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Depois que o fluxo de trabalho é executado, a tabela de preparo é alimentada conforme esperado.

**De uma chamada do SOAP**

1. Obtenha o token de autenticação.
1. Acione a API. A carga é:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. A UUID é enviada de volta na resposta do SOAP:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, a tabela de preparo é alimentada conforme esperado.

![Conteúdo da Tabela de Amostra de Esquema de Preparo (Preparo) listando quatro registros com valores de Col 1 de Teste e Col 2 de Teste](assets/no-reconciliation.png)

### Inserir com reconciliação

**Em um fluxo de trabalho**

Use o seguinte código em uma atividade **Javascript code** para inserir dados no banco de dados na nuvem com reconciliação:

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Depois que o fluxo de trabalho é executado, a tabela de preparo é alimentada conforme esperado.

![O conteúdo da Tabela de Exemplo de Esquema de Preparo (Preparo) agora lista seis registros, incluindo ABC12345 e ABDCD321](assets/with-reconciliation.png)


**De uma chamada do SOAP**

1. Obtenha o token de autenticação.
1. Acione a API. A carga é:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. Nesse caso, a UUID não é fornecida de volta para a resposta porque foi fornecida na carga. A resposta é:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, a tabela de preparo é alimentada conforme esperado.

## Atualizar ou excluir dados{#data-update-api}

A API **xtk.session.IngestExt** está otimizada para atualização/exclusão de dados. Para inserir somente, prefira **xtk.session.ingest**. A inserção funciona quando a chave do registro não está na tabela de preparo.

### Inserir/atualizar

**Em um fluxo de trabalho**

Use o seguinte código em uma atividade **Javascript code** para atualizar dados no banco de dados na nuvem:

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Depois que o fluxo de trabalho é executado, a tabela de preparo é atualizada conforme esperado.

![O conteúdo da tabela de preparo onde o registro ABC12345 agora mostra testValue A (atualizado) e testValue B (atualizado)](assets/updated-data.png)

**De uma chamada do SOAP**

1. Obtenha o token de autenticação.
1. Acione a API. A carga é:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. A resposta da SOAP é:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Como resultado, a tabela de preparo é atualizada conforme esperado.

## Gerenciamento de assinaturas {#sub-apis}

O gerenciamento de assinaturas do Campaign está descrito em [Gerenciar assinaturas e cancelamentos de assinaturas do Campaign](../start/subscriptions.md).

A inserção de dados de assinatura e cancelamento de assinatura depende do [Mecanismo de preparo](staging.md) no banco de dados local do Campaign. As informações do assinante são armazenadas temporariamente em tabelas intermediárias no banco de dados local, e o workflow de sincronização envia esses dados do banco de dados local para o banco de dados da nuvem. Como consequência, os processos de assinatura e cancelamento de assinatura são **assíncronos**. As solicitações de aceitação e recusa são processadas a cada hora por meio de um fluxo de trabalho técnico específico. [Saiba mais](replication.md#workflows)


**Tópicos relacionados**

* [JSAPI do Campaign](https://experienceleague.adobe.com/pt-br/tools/campaign-api){target="_blank"}
