---
title: Painel de controle do Campaign
description: Introdução ao Painel de controle do Campaign
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Painel de controle do Campaign {#ac-control-panel}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como acessar o Painel de Controle do Campaign e usá-lo para gerenciar SFTP, monitorar subdomínios e certificados e gerenciar configurações de instância para que você possa alterar as configurações sem entrar em contato com a Adobe.

>[!ENDSHADEBOX]

O Painel de controle do Campaign ajuda a aumentar a eficiência do seu trabalho como administrador de produtos do Adobe Campaign, permitindo que você gerencie configurações e rastreie os usos de cada uma de suas instâncias. Sua interface intuitiva permite monitorar facilmente o uso dos principais ativos, além de realizar tarefas administrativas, como adicionar lista de permissão de endereços IP, monitoramento de armazenamentos SFTP, gerenciamento de chaves e muito mais.

Principais benefícios:

* Faça alterações rápidas nas configurações por conta própria sem precisar entrar em contato com a Adobe.
* Defina as configurações de acordo com as diferentes necessidades da sua empresa em momentos diferentes.
* Aumente a segurança controlando as configurações de acesso conforme a necessidade.

Você também pode usar o Painel de controle do Campaign para definir as configurações da instância, como a lista de permissões de IP, as permissões de URL e para recuperar informações sobre a instância.

Saiba mais em [documentação do Painel de controle do Campaign](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=pt-BR){target="_blank"}.

## Como acessar o Painel de controle? {#ac-control-panel-access}

O Painel de Controle está disponível diretamente em [!DNL Adobe CX Enterprise]. Ele pode ser acessado apenas por usuários administradores.

>[!IMPORTANT]
>
>Por padrão, o Painel de controle do Campaign é acessível aos usuários administradores que pertencem ao Perfil de produto “Administradores”. De acordo com a configuração da sua organização, o Perfil de produto pode ter um nome diferente (“admin”, “admins”, “administrador de aprovação” etc.). **Qualquer Perfil de produto que contenha a palavra “administrador” em seu nome concederá acesso automaticamente ao Painel de controle do Campaign.**
>
>Analise cuidadosamente o nome do seu Perfil de produto para garantir que somente usuários autorizados tenham acesso ao Painel de controle do Campaign.

[Clique aqui](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=pt-BR){target="_blank"} para obter mais informações.

## Perguntas frequentes do Painel de Controle do Campaign {#ac-control-faq}

[Clique aqui](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=pt-BR#control-panel){target="_blank"} para acessar as Perguntas frequentes sobre o Painel de controle do Campaign.

## Gerenciamento de SFTP {#ac-control-sftp}

No Painel de controle, é possível interagir com todos os servidores SFTP conectados às instâncias do Campaign às quais você tem acesso. Você pode monitorar a capacidade de armazenamento, gerenciar endereços IP na lista de permissões e chaves SSH públicas. [Clique aqui](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=pt-BR#sftp-management){target="_blank"} para obter mais informações.

## Subdomínios e certificados {#ac-control-subdomain}

Saiba como monitorar subdomínios e certificados.

* [Monitoramento de subdomínios](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=pt-BR){target="_blank"}
* [Configurar um novo subdomínio](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=pt-BR){target="_blank"}
* [Monitorar certificados SSL de subdomínios](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=pt-BR){target="_blank"}

## Monitoramento de desempenho

O Painel de controle oferece várias funcionalidades para ajudá-lo a monitorar suas instâncias e garantir um ótimo desempenho. [Clique aqui](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=pt-BR){target="_blank"}

Para o Campaign v8 Managed Cloud Services, a Adobe também monitora os processos de infraestrutura, plataforma e software em seu nome. Saiba mais sobre o [monitoramento gerenciado pela Adobe](../start/monitor.md#adobe-cloud-monitoring).


## Configurações de instância

Saiba como gerenciar as configurações de instância do Campaign no Painel de controle.
* [IP na lista de permissões](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=pt-BR){target="_blank"}
* [Permissões de URL](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=pt-BR){target="_blank"}
* [Detalhes da instância](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=pt-BR){target="_blank"}
* [Gerenciamento de chaves GPG](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=pt-BR){target="_blank"}
