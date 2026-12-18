---
title: Trabalhar com acionadores do Campaign e da Adobe Experience Cloud
description: Saiba como trabalhar com acionadores do Campaign e da Adobe Experience Cloud
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 34%
---
# Trabalhar com acionadores do Campaign e da Experience Cloud

>[!BEGINSHADEBOX]

**Nesta página:** saiba como revisar a arquitetura e os pré-requisitos dos acionadores, criar um projeto OAuth, adicionar suas credenciais no Adobe Campaign e configurar o pipeline para que você possa executar ações de marketing logo após uma ação do usuário.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Como usuário do Managed Cloud Services, [contate a Adobe](../start/campaign-faq-comprehensive.md#support) para implementar os acionadores da Experience Cloud com o Campaign. Esse recurso não está disponível para uso imediato como parte do produto.

Você pode usar os Acionadores da Experience Cloud para conectar dados entre a Adobe Campaign e a Adobe Analytics usando o pipeline. O pipeline recupera as ações ou acionadores dos usuários do seu site. O abandono do carrinho é um exemplo de acionador. Os acionadores são processados no Adobe Campaign para enviar emails em tempo quase real.

Os acionadores executam ações de marketing em um curto intervalo de tempo após a ação de um usuário. O tempo médio de resposta é de menos de uma hora. Os acionadores permitem integrações mais ágeis, pois a configuração é mínima e não há envolvimento de terceiros. Eles também são compatíveis com grandes volumes de tráfego sem afetar o desempenho das atividades de marketing: por exemplo, a integração pode processar um milhão de acionadores por hora.

Descubra como [criar um acionador da Experience Cloud](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=pt-BR){target="_blank"} e identificar, definir e monitorar comportamentos de consumidores críticos.

## Arquitetura de acionadores {#triggers-architecture}

O processo por pipeline está sempre em execução no servidor de marketing do Adobe Campaign. Ele se conecta ao pipeline, recupera os eventos e os processa imediatamente.

![](assets/triggers_2.png)

O processo por pipeline faz logon na Adobe CX Enterprise usando um serviço de autenticação e envia uma chave privada. O serviço de autenticação retorna um token. O token é usado para a autenticação ao recuperar os eventos.

## Pré-requisitos {#adobe-io-prerequisites}

Antes de iniciar esta implementação, verifique se você tem:

* Um **identificador de organização** válido: o ID da organização é o identificador exclusivo da Adobe CX Enterprise, usado por exemplo para o serviço de ID de visitante e para o Logon único (SSO) no IMS. [Saiba mais](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=pt-BR){target="_blank"}
* Um **Acesso de desenvolvedor** para sua organização. O administrador de sistema da organização precisa seguir o procedimento **Adicionar desenvolvedores a um único perfil de produto** detalhado [nesta página](https://helpx.adobe.com/br/enterprise/using/manage-developers.html){target="_blank"} para fornecer acesso de desenvolvedor ao `Analytics - {tenantID}` do Perfil do produto do Adobe Analytics que está associado ao Triggers.

## Etapas de implementação {#implement}

Para implementar os Acionadores do Campaign e da Experience Cloud, crie um projeto OAuth, adicione suas credenciais no Adobe Campaign e configure o pipeline. As etapas de configuração estão detalhadas em [Configurar pipeline](../integrations/configuring-pipeline.md).
