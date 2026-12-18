---
title: Estender schemas do Campaign
description: Saiba como estender esquemas do Campaign
feature: Schema Extension, Data Model
role: Developer
level: Intermediate, Experienced
exl-id: e4dcb228-0683-437a-88cd-bd7ed33da921
TQID: 'https://experienceleague.adobe.com/KxMO1S6yuFZUJAUIeSaF-J-s-SBLoODGWcOxImPONg0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a1681cd8-6b2e-4955-9113-33b5f7a22b8c
    internal-label: Data model architecture
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---
# Estender um esquema{#extend-schemas}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um esquema de extensão, atualizar a estrutura do banco de dados e adaptar o formulário de entrada para poder personalizar o modelo de dados do Campaign de acordo com as necessidades da implementação.

>[!ENDSHADEBOX]

Como usuário técnico, você pode personalizar o modelo de dados do Campaign para atender às necessidades da sua implementação: adicionar elementos a um esquema existente, modificar um elemento em um esquema ou excluir elementos.

As principais etapas para personalizar o modelo de dados do Campaign são:

1. Criar um esquema de extensão
1. Atualizar banco de dados do Campaign
1. Adaptar o formulário de entrada

>[!CAUTION]
>O esquema incorporado não deve ser modificado diretamente. Se precisar adaptar um esquema incorporado, é necessário estendê-lo.

Para obter uma melhor compreensão das tabelas integradas do Campaign e sua interação, consulte [Introdução ao modelo de dados do Campaign](datamodel.md). Consulte também recomendações ao criar um novo esquema no [Criar um novo esquema no Campaign](create-schema.md).

Para estender um schema, siga as etapas abaixo:

1. Navegue até a pasta **[!UICONTROL Administration > Configuration > Data schemas]** no Explorer.
1. Clique no botão **Novo** e selecione **[!UICONTROL Extend the data in a table using an extension schema]**.

   ![Etapa de tipo de esquema com Estender os dados na tabela usando um esquema de extensão selecionado](assets/extend-schema-option.png)

1. Identifique o esquema incorporado que será estendido e selecione-o.

   ![Caixa de diálogo de seleção de esquema do Source filtrada no destinatário, com Destinatários (nms) selecionados](assets/extend-schema-select.png)

   Por convenção, nomeie o esquema de extensão como o esquema incorporado e use um namespace personalizado.  Observe que alguns namespaces são somente internos. [Saiba mais](schemas.md#reserved-namespaces)

   ![Etapa de parâmetros de esquema do esquema de extensão com nome cus, nome recipient e rótulo Recipients](assets/extend-schema-validate.png)

1. Uma vez no editor de esquema, adicione os elementos necessários usando o menu contextual e salve.

   ![Editor de esquemas com o menu Inserir aberto em Atributo, listando Cadeia de Caracteres, Booleano, Inteiro, Data e outros tipos](assets/extend-schema-edit.png)

   No exemplo abaixo, adicionamos o atributo **MembershipYear**, colocamos um limite de comprimento para o sobrenome (esse limite substituirá o padrão) e removemos a data de nascimento do esquema incorporado.

   ![XML de esquema de extensão adicionando MembershipYear, um lastName de 50 caracteres e excluindo birthDate](assets/extend-schema-sample.png)

   ```xml
   <srcSchema created="YYYY-MM-DD" desc="Recipient table" extendedSchema="nms:recipient"
           img="nms:recipient.png" label="Recipients" labelSingular="Recipient" lastModified="YYYY-MM-DD"
           mappingType="sql" name="recipient" namespace="cus" xtkschema="xtk:srcSchema">
    <element desc="Recipient table" img="nms:recipient.png" label="Recipients" labelSingular="Recipient" name="recipient">
       <attribute label="Member since" name="MembershipYear" type="long"/>
       <attribute length="50" name="lastName"/>
       <attribute _operation="delete" name="birthDate"/>
   </element>
   </srcSchema>
   ```

1. Desconecte e reconecte ao Campaign para verificar a atualização da estrutura de esquema na guia **[!UICONTROL Structure]**.

   ![Guia Estrutura dos campos de listagem do esquema cus:recipient, incluindo o novo Membro desde o campo](assets/extend-schema-structure.png)

1. Atualize a estrutura do banco de dados para aplicar as alterações. [Saiba mais](update-database-structure.md)

1. Depois que as alterações forem implementadas no banco de dados, você poderá adaptar o formulário de entrada do recipient para tornar suas alterações visíveis. [Saiba mais](forms.md)
