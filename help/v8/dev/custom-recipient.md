---
title: Alterar a tabela de destinatários padrão
description: Saiba como usar uma tabela de recipient personalizada
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '686'
ht-degree: 2%
---
# Usar tabela de destinatário personalizada{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**Nesta página:** saiba quando usar uma tabela de destinatários personalizada para evitar qualquer fluxo de atualização de e para o banco de dados do Campaign, como configurar sua instância e quais recomendações e limitações se aplicam.

>[!ENDSHADEBOX]

O Adobe Campaign vem com uma tabela de perfil interna: **nmsRecipient**. Essa tabela tem vários campos e tabelas predefinidos que podem ser facilmente estendidos. Saiba mais sobre esta tabela em [Tabela de perfil interna](datamodel.md#ootb-profiles).

A extensão de tabela integrada oferece flexibilidade, mas não permite remover alguns campos ou links não usados. Como consequência, o uso de uma tabela de recipients personalizada pode ser uma boa opção quando o modelo de dados difere drasticamente da estrutura integrada da tabela de recipients do Campaign ou se você tiver um grande número de perfis.  No entanto, esse método requer determinadas precauções ao implementá-lo.

Usar uma tabela de recipient personalizada (ou externa) permite que o Campaign processe dados de um banco de dados externo como um conjunto de perfis para deliveries. Ele permite:

* Evite qualquer fluxo de atualização de e para o banco de dados do Campaign: os dados dessa tabela podem ser atualizados diretamente pelo mecanismo de banco de dados que os hospeda.
* Deixe os processos que operam no banco de dados existente inalterados.
* Use um banco de dados de perfis com uma estrutura não padrão e entregue a perfis salvos em várias tabelas com várias estruturas, usando uma única instância.
* Evite qualquer alteração ou manutenção quando o banco de dados do Campaign for atualizado.
* Evite a tabela de recipients integrada quando não precisar da maioria dos campos ou quando o modelo do banco de dados não estiver centralizado nos recipients. Com um grande número de perfis, uma tabela com poucos campos também é mais eficiente.

Para entender o material apresentado nesta seção, é necessário um bom conhecimento dos princípios de design de tela e esquema.

## Configurar sua instância {#configure-custom-recipient}

As páginas a seguir descrevem os principais pontos para mapear suas tabelas no Campaign, a configuração a ser aplicada para executar deliveries com base em qualquer tabela e como fornecer aos usuários interfaces de consulta tão práticas quanto as disponíveis com a tabela de recipients integrada:

* [Características do esquema](../configuration/schema-characteristics.md)
* [Target mapping](../configuration/target-mapping.md)
* [Configuração da interface](../configuration/configuring-the-interface.md)
* [Seed addresses](../configuration/seed-addresses.md)
* [Criar filtros](../configuration/creating-filters.md)
* [Criar uma lista de perfis com base em um fluxo de trabalho](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Gerenciar workflows](../configuration/managing-workflows.md)
* [Gerenciar relatórios](../configuration/managing-reports.md)

## Recomendações e limitações {#recommendations-and-limitations}

O uso de uma tabela de recipient personalizada tem as seguintes limitações:

* O Campaign não oferece suporte a vários esquemas de recipients, conhecidos como schemas de direcionamento, vinculados aos mesmos esquemas broadlog e/ou trackinglog. Caso contrário, isso pode levar a anomalias na reconciliação de dados posteriormente.

  O gráfico abaixo detalha a estrutura relacional necessária para cada esquema de recipient personalizado:

  ![](assets/custom_recipient_limitation.png)

  Recomendamos:

  * Dedicando os esquemas **[!UICONTROL nms:BroadLogRcp]** e **[!UICONTROL nms:TrackingLogRcp]** ao **[!UICONTROL nms:Recipientschema]** pronto para uso. Essas duas tabelas de log não devem estar vinculadas a nenhuma tabela de recipient personalizada adicional.
  * Definição de esquemas broadlog e trackinglog personalizados dedicados para cada novo esquema de recipient personalizado. Isso pode ser feito automaticamente ao configurar o target mapping. Consulte [Target mapping](../configuration/target-mapping.md).

* Você não pode usar o **[!UICONTROL Services and Subscriptions]** padrão oferecido no produto. Portanto, a operação geral detalhada em [esta seção](../start/subscriptions.md) não é aplicável.

* O link com a tabela **[!UICONTROL visitor]** não funciona. Para usar o módulo **[!UICONTROL Social Marketing]**, você deve configurar a etapa de armazenamento para fazer referência à tabela correta. Da mesma forma, ao usar funções de referência, você deve adaptar o template de transferência de mensagem inicial padrão.

* Não é possível adicionar perfis manualmente em uma lista. Portanto, o procedimento detalhado em [esta seção](../audiences/create-audiences.md) não é aplicável sem uma configuração adicional.

  >[!NOTE]
  >
  >Você ainda pode criar listas de recipients usando workflows. Consulte [Criar uma lista de perfis com um fluxo de trabalho](../configuration/creating-a-profile-list-with-a-workflow.md).

Verifique também os valores padrão usados nas diferentes configurações prontas para uso: dependendo das funcionalidades usadas, várias adaptações devem ser realizadas. Por exemplo:

* Alguns relatórios padrão, especialmente os oferecidos por **Interação** e pelos **Aplicativos móveis**, devem ser recriados. Consulte [Gerenciar relatórios](../configuration/managing-reports.md).
* As configurações padrão de determinadas atividades de fluxo de trabalho fazem referência à tabela de recipients padrão (**[!UICONTROL nms:recipient]**). Altere essas configurações ao usar uma tabela externa de recipients. Consulte [Gerenciar fluxos de trabalho](../configuration/managing-workflows.md).
* O bloco de personalização padrão **[!UICONTROL Unsubscription link]** deve ser adaptado.
* O target mapping dos templates do delivery padrão deve ser modificado.
* Os formulários V4 não são compatíveis com uma tabela externa de recipients: você deve usar aplicações web.