---
title: Arquitetura geral
description: Saiba mais sobre a arquitetura e os componentes do Adobe Campaign. Saiba como personalizar o console do cliente e o ambiente.
feature: Architecture, Deployment
role: Admin, Developer
level: Beginner
exl-id: 1d9ff6c5-974d-4a8a-a0d7-641685bbe26e
TQID: 'https://experienceleague.adobe.com/j8EwT2TAYvpavC-CrlayZpNsgBhMc-bUrr1OR1s5bzw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 5b4bbd22-07a0-59e8-ada0-54a763ae2394
    internal-label: Deployment
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1220'
ht-degree: 7%
---
# Arquitetura geral{#general-architecture}

>[!BEGINSHADEBOX]

**Nesta página:** saiba o que o Ambiente de cliente personalizado, o Ambiente de desenvolvimento e os Contêineres de banco de dados fazem e quais processos de servidor executam o Campaign para que você possa ver como a arquitetura distribuída fornece escalabilidade linear do sistema de milhares de mensagens para milhões.

>[!ENDSHADEBOX]

A implantação típica da solução Adobe Campaign consiste nos seguintes componentes:

* **Ambiente de Cliente Personalizado**

  Interface gráfica intuitiva na qual os usuários podem se comunicar e rastrear ofertas de marketing, criar campanhas, revisar e gerenciar todas as atividades de marketing, programas e planos, incluindo emails, fluxos de trabalho e páginas de aterrissagem, criar e gerenciar perfis de clientes e criar públicos.

* **Ambiente de desenvolvimento**

  Software do lado do servidor que executa as campanhas de marketing por meio de canais de comunicação escolhidos, incluindo emails, SMS, notificações por push, correspondência direta, Web ou redes sociais, com base nas regras e fluxos de trabalho definidos na interface do usuário.

* **Contêineres do Banco de Dados**

  Com base na tecnologia de banco de dados relacional, o banco de dados do Adobe Campaign Cloud armazena todas as informações, componentes de campanha, ofertas, fluxos de trabalho e resultados de campanha em containers de banco de dados.

## Ambiente personalizado do cliente {#client-env}

O aplicativo pode ser acessado de diferentes maneiras: interface de usuário da Web, console do cliente (cliente avançado), acesso à Web (cliente thin) ou integração de API.

[Saiba mais sobre a interface do usuário do Campaign](../start/campaign-ui.md).

## Ambiente de desenvolvimento {#dev-env}

O Adobe Campaign é uma plataforma única com diferentes aplicativos para criar uma arquitetura aberta e escalável. A plataforma Adobe Campaign foi criada em uma camada de aplicativo flexível e pode ser facilmente configurada para atender às suas necessidades comerciais. A arquitetura distribuída garante escalabilidade linear do sistema, de milhares a milhões de mensagens.

Alguns módulos do Campaign operam continuamente, enquanto outros são iniciados ocasionalmente para executar tarefas administrativas (por exemplo, configurar a conexão de banco de dados) ou para executar uma tarefa recorrente (por exemplo, consolidar informações de rastreamento).

Há três tipos de módulos do Adobe Campaign:

* **Módulos de várias instâncias**: um único processo é executado para todas as instâncias. Isso se aplica aos seguintes módulos: web, syslogd, trackinglogd e watchdog.
* **Módulos de instância mono**: um processo é executado por instância. Isso se aplica aos seguintes módulos: mta, wfserver, inMail, sms e stat.
* **Módulos de utilitário**: são módulos executados ocasionalmente para executar operações ocasionais ou recorrentes (limpeza, configuração, download de logs de rastreamento etc.).

Os principais processos são:

* **Servidor de aplicativos** (nlserver web) - Esse processo expõe o intervalo completo da funcionalidade do Adobe Campaign por meio de APIs de Serviços Web (SOAP / HTTP + XML). Além disso, ele pode gerar dinamicamente as páginas da Web usadas para o acesso baseado em HTML (relatórios, formulários Web etc.). Para fazer isso, esse processo inclui um servidor JSP Apache Tomcat. Esse é o processo ao qual o Console se conecta.

* **Mecanismo de fluxo de trabalho** (nlserver wfserver) - Esse processo executa os processos de fluxo de trabalho definidos no aplicativo. Também lida com workflows técnicos executados periodicamente, incluindo:

  * **Rastreamento**: recupera e consolida logs de rastreamento, para que você possa recuperar os logs do servidor de redirecionamento e criar os indicadores agregados usados pelo módulo de relatórios.
  * **Limpeza**: limpa o banco de dados, limpa registros antigos e evita o crescimento exponencial do banco de dados.
  * **Faturamento**: envia um relatório de atividades para a plataforma (tamanho do banco de dados, número de ações de marketing etc.).

* **Servidor de entrega** (nlserver mta) - o Adobe Campaign tem funcionalidade nativa de difusão de email. Esse processo funciona como um agente de transferência de email SMTP (MTA). Ele executa a personalização &quot;um para um&quot; das mensagens e lida com a entrega física. Ele é executado usando processos de entrega e trata de tentativas automáticas. Além disso, quando o rastreamento é ativado, ele substitui automaticamente os URLs para que eles apontem para o servidor de redirecionamento. Esse processo pode lidar com a personalização e o envio automático para um roteador de terceiros para SMS, fax e correspondência direta.

* **Servidor de redirecionamento** (nlserver webmdl) - Para email, o Adobe Campaign manipula automaticamente o rastreamento de aberturas e cliques (o rastreamento transacional no nível do site é uma outra possibilidade). Para isso, os URLs incorporados nas mensagens de email são reescritos para apontar para esse módulo, que registra a passagem do usuário da Internet antes de redirecioná-lo para o URL necessário.

  Para garantir a maior disponibilidade, esse processo é totalmente independente do banco de dados: os outros processos do servidor se comunicam com ele usando chamadas do SOAP (HTTP, HTTP(S) e XML) apenas. Tecnicamente, essa funcionalidade é implementada em um módulo de extensão de um servidor HTTP (extensão ISAPI no IIS, ou um módulo DSO Apache etc.) e está disponível somente no Windows.

Outros processos mais técnicos também estão disponíveis:

* **Gerenciamento de emails rejeitados** (nlserver inMail) - Esse processo permite que você selecione automaticamente emails de caixas de correio configuradas para receber mensagens rejeitadas que são retornadas em caso de falha na entrega. Essas mensagens são submetidas a processamento com base em regras para determinar os motivos para a não entrega (recipient desconhecido, cota excedida etc.) e para atualizar o status do delivery no banco de dados. Todas essas operações são totalmente automáticas e pré-configuradas.

* **Status de entrega do SMS** (nlserver sms) - Esse processo pesquisa o roteador SMS para coletar o status de progresso e atualizar o banco de dados.

* **Gravando mensagens de log** (nlserver syslogd) - Esse processo técnico captura mensagens e rastreamentos de log gerados por outros processos e os grava no disco rígido. Isso disponibiliza amplas informações para o diagnóstico em caso de problemas.

* **Gravando logs de rastreamento** (nlserver trackinglogd) - Esse processo salva em disco os logs de rastreamento gerados pelo processo de redirecionamento.

* **Gravando eventos de entrada** (nlserver interaction) - Esse processo garante a gravação no disco de eventos de entrada, dentro da estrutura de Interação.

* **Supervisão de módulos** (nlserver watchdog) - Esse processo técnico atua como um processo primário que gera os outros. Ele também os monitora e reinicia automaticamente em caso de incidentes, mantendo o máximo de tempo de atividade do sistema.

* **Servidor de estatísticas** (nlserver stat) - Esse processo mantém estatísticas sobre o número de conexões, as mensagens enviadas para cada servidor de email para o qual as mensagens são enviadas, bem como suas limitações (maior número de conexões simultâneas, mensagens por hora e/ou por conexão). Ela também permite federar várias instâncias ou máquinas se compartilharem os mesmos endereços IP públicos.


## Contêineres de banco de dados {#db-containers}

Em sua [implantação corporativa (FFDA)](enterprise-deployment.md), o banco de dados da Adobe Campaign Cloud depende de [!DNL Snowflake], que contém os dados funcionais (perfis, assinaturas, conteúdo, etc.), os dados técnicos (trabalhos e logs de entrega, logs de rastreamento etc.) e os dados de trabalho (compras, clientes potenciais) da solução, e todos os componentes do Adobe Campaign se comunicam com o banco de dados para executar suas tarefas específicas.

Você pode implantar o Adobe Campaign usando o banco de dados e os esquemas predefinidos e, se necessário, esse ambiente predefinido pode ser estendido. Todos os dados no data mart são acessados pela Adobe Campaign por meio de chamadas SQL. O Adobe Campaign também fornece um complemento completo de ferramentas de ETL (Extract Transform and Load, Transformação e Carregamento de Extração) para executar a importação e exportação de dados para dentro e para fora do sistema.

![Tráfego entre computadores cliente, servidores frontais com rastreamento e MTA, servidor de aplicativos, banco de dados, caixa de correio de devolução](assets/data-flow-diagram.png)


>[!CAUTION]
>
>Com o **Campaign Managed Cloud Services**, o ambiente e a configuração inicial foram definidos pela Adobe, de acordo com os termos do contrato de licença. Você não tem permissão para modificar pacotes integrados instalados, esquemas ou relatórios integrados.
>
>Se precisar usar um complemento do Campaign ou um recurso específico que não foi fornecido para você, entre em contato com o **Atendimento ao cliente da Adobe**.

## Armazenamento de banco de dados {#db-storage}

A permissão de armazenamento total é dividida entre o banco de dados principal e o banco de dados secundário (opcional) do Snowflake. O local onde os dados são armazenados deve ser determinado na implementação ou no momento da atualização, dependendo dos casos de uso específicos do cliente.

Saiba como monitorar o uso do banco de dados na [documentação do Painel de Controle do Campaign](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/database-monitoring/database-monitoring.html?lang=pt-BR){target="_blank"}.