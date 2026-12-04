---
title: Notas de versão do Campaign v8
description: Versão mais recente do Campaign v8
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 756c44a41a1e0020f33ea6690189d5b91140e861
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# Versões mais recentes {#latest-release}

Esta página lista novos recursos, melhorias e correções das **últimas versões** do Campaign v8 (console). Saiba mais sobre lançamentos, versões e atualizações do Campaign [nesta página](upgrades.md). Outras versões estão listadas na seção Versões anteriores desta documentação.

## Versão 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>A versão 8.10.1 é uma versão de Disponibilidade Limitada (DL).

_26 de novembro de 2026_

### Recursos {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Filtragem de leitura de esquema vinculado**: as restrições de leitura no nível do esquema agora também se aplicam aos dados acessados por meio de esquemas vinculados, incluindo consultas e enriquecimentos de fluxo de trabalho. Anteriormente, esses filtros eram aplicados somente quando o esquema protegido era a dimensão de consulta principal. Esse recurso está desativado por padrão. Para habilitá-lo em uma instância, crie a opção **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** com o valor 1. (NEO-86385)

### Aprimoramentos {#improvements-8-10-1}

* O uso de memória para uploads do Amazon S3 foi reduzido. Os dados de upload de várias partes agora são transmitidos diretamente do disco, em vez de serem armazenados em buffer na memória, impedindo que o uso da memória cresça com o tamanho do arquivo exportado. (NEO-96666)
* A execução da campanha foi aprimorada. Os deliveries contínuos que já foram iniciados, estão sendo repetidos, pausados ou cancelados não são mais contados como trabalhos em execução, evitando atrasos desnecessários na execução da campanha. (NEO-98699)

### Correções {#fixes-8-10-1}

* Correção de um problema em que as sobreposições estavam ausentes no relatório Hot Clicks para links que continham referências decimais de caracteres do HTML. O rastreamento e a contagem de cliques reais não foram afetados. (NEO-95898)
