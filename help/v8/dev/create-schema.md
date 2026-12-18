---
title: Criar um novo schema no Campaign
description: Saiba como criar um novo esquema no Campaign
feature: Schema Extension, Configuration
role: Developer
level: Intermediate, Experienced
exl-id: 796af848-b537-4b8d-a601-fe0628a1fc83
TQID: 'https://experienceleague.adobe.com/Dg-EjmzC6bY4nnsIWmEe-XE4xdWxukCbIfNBxXooGVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '557'
ht-degree: 0%
---
# Criar um novo esquema {#create-new-schema}

>[!BEGINSHADEBOX]

**Nesta página:** Saiba como abrir o nó de esquemas de dados, revisar um esquema nas guias Editar, Visualizar e Documentação e criar um esquema para uma nova tabela para poder gerar a tabela correspondente atualizando a estrutura do banco de dados.

>[!ENDSHADEBOX]

Para editar, criar e configurar os esquemas, clique no nó **[!UICONTROL Administration > Configuration > Data schemas]** do Console do Cliente do Adobe Campaign.

>[!NOTE]
>
>Os esquemas de dados incorporados só podem ser excluídos por um administrador do console do Adobe Campaign.

![Árvore do Explorer com o nó Administração, Configuração e Esquemas de dados realçado.](assets/schema_navtree.png)

A guia **[!UICONTROL Edit]** mostra o conteúdo XML de um esquema:

![Editor de esquema do Source, guia Editar, mostrando os campos Nome e Rótulo e o conteúdo XML do esquema.](assets/schema_edition.png)

>[!NOTE]
>
>O controle de edição &quot;Name&quot; permite a inserção da chave do schema formada pelo nome e pelo namespace. Os atributos &quot;name&quot; e &quot;namespace&quot; do elemento raiz do schema são atualizados automaticamente na zona de edição XML. Observe que alguns namespaces são somente internos. [Saiba mais](schemas.md#reserved-namespaces)

A guia **[!UICONTROL Preview]** gera automaticamente o esquema estendido:

![Editor de esquema do Source, guia Visualizar, mostrando o XML de esquema estendido gerado.](assets/schema_edition2.png)

>[!NOTE]
>
>Quando o schema de origem é salvo, a geração do schema estendido é iniciada automaticamente.

Se você precisar verificar a estrutura completa de um esquema, poderá usar a guia **[!UICONTROL Preview]**. Se o esquema tiver sido estendido, você poderá visualizar todas as suas extensões. Como complemento, a guia **[!UICONTROL Documentation]** exibe todos os atributos e elementos do esquema e suas propriedades (Campo SQL, tipo/comprimento, rótulo, descrição). A guia **[!UICONTROL Documentation]** se aplica somente a esquemas gerados.

## Caso de uso: criar uma tabela de contratos {#example--creating-a-contract-table}

No exemplo a seguir, você cria uma nova tabela para **contratos** no banco de dados. Essa tabela permite armazenar nomes e sobrenomes e endereços de email de titulares e cotitulares, para cada contrato.

Para fazer isso, é necessário criar o schema da tabela e atualizar a estrutura do banco de dados para gerar a tabela correspondente. As etapas detalhadas estão listadas abaixo.

1. Edite o nó **[!UICONTROL Administration > Configuration > Data schemas]** da árvore do Adobe Campaign e clique em **[!UICONTROL New]**.
1. Escolha a opção **[!UICONTROL Create a new table in the data template]** e clique em **[!UICONTROL Next]**.

   ![Página de tipo de esquema do assistente de esquema de dados com a opção Criar uma nova tabela no modelo de dados selecionado.](assets/create_new_schema.png)

1. Especifique um nome para a tabela e um namespace.

   ![Página de parâmetros de esquema com Namespace cus, Contratos de Nome, Rótulo, Rótulo (singular) e Descrição preenchida.](assets/create_new_param.png)

   >[!NOTE]
   >
   >Por padrão, os esquemas criados pelos usuários são armazenados no namespace &#39;cus&#39;. Para obter mais informações, consulte [Identificação de um esquema](extend-schema.md).

1. Crie o conteúdo da tabela. Recomendamos usar o assistente dedicado para garantir que nenhuma configuração esteja ausente. Para fazer isso, clique no botão **[!UICONTROL Insert]** e escolha o tipo de configuração a ser adicionada.

   ![Página Editar esquema com o menu Inserir aberto, mostrando os tipos de Atributo como Cadeia de Caracteres e Inteiro.](assets/create_new_content.png)

1. Defina as configurações da tabela de contratos.

   Como prática recomendada, crie a tabela no banco de dados em nuvem adicionando o atributo `dataSource="nms:extAccount:ffda"`. Esse atributo é adicionado por padrão ao criar uma nova tabela.

   ```xml
   <srcSchema created="YYYY-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" lastModified="YYYY-MM-DD HH:MM:SS.TZ"
           mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

   Adicione o tipo de enumeração de contrato.

   ```xml
   <srcSchema created="AA-MM-DD HH:MM:SS.TZ" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png" label="Contracts" labelSingular="Contract" AA-MM-DD HH:MM:SS.TZ"mappingType="sql" name="Contracts" namespace="cus" xtkschema="xtk:srcSchema">
      <enumeration basetype="byte" name="typeContract">
         <value label="Home" name="home" value="0"/>
         <value label="Car" name="car" value="1"/>
         <value label="Health" name="health" value="2"/>
         <value label="Pension fund" name="pension fund" value="2"/>
      </enumeration>
      <element dataSource="nms:extAccount:ffda" desc="Active contracts" img="crm:crm/mscrm/mscrm_account_16x16.png"
           label="Contracts" labelSingular="Contract" name="Contracts">
           <attribute name="holderName" label="Holder last name" type="string"/>
           <attribute name="holderFirstName" label="Holder first name" type="string"/>
           <attribute name="holderEmail" label="Holder email" type="string"/>
           <attribute name="co-holderName" label="Co-holder last name" type="string"/>           
           <attribute name="co-holderFirstName" label="Co-holder first name" type="string"/>           
           <attribute name="co-holderEmail" label="Co-holder email" type="string"/>    
           <attribute name="date" label="Subscription date" type="date"/>     
           <attribute name="noContract" label="Contract number" type="long"/> 
      </element>
   </srcSchema>
   ```

1. Salve o esquema e clique na guia **[!UICONTROL Structure]** para gerar a estrutura:

   ![Guia Estrutura do titular da lista de esquemas de Contratos, cotitular, número do contrato e atributos da data de assinatura.](assets/configuration_structure.png)

1. Atualize a estrutura do banco de dados para criar a tabela à qual o schema será vinculado. Para obter mais informações, consulte [Atualizar a estrutura do banco de dados](update-database-structure.md).
