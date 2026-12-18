---
title: Estrutura do esquema de campanha
description: Estrutura de esquema da campanha
feature: Schema Extension, Configuration, Data Model
version: Campaign v8, Campaign Classic v7
role: Developer
level: Intermediate, Experienced
exl-id: 9c4a9e71-3fc8-4b4e-8782-0742bbeaf426
TQID: 'https://experienceleague.adobe.com/RFayUnFrNC-V7ZsbldmoRTFt-hfNN5oPTvcxhXKt7e0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: a72a22e0-8c8d-4019-ba42-3f2644aa91a3
    internal-label: Schema extension
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1558'
ht-degree: 10%
---
# Estrutura de esquema{#schema-structure}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como descrever elementos e atributos, definir tipos de dados, rótulos e valores padrão, e usar enumerações para fornecer listas suspensas para dados consistentes e de entrada mais fáceis.

>[!ENDSHADEBOX]

A estrutura básica de um `<srcschema>` é a seguinte:

```xml
<srcSchema>
    <enumeration>
        ...          //definition of enumerations
    </enumeration>
   
    <element>         //definition of the root <element>    (mandatory)

        <compute-string/>  //definition of a compute-string
        <key>
            ...        //definition of keys
        </key>
        <sysFilter>
            ...           //definition of filters
        </sysFilter>
        <attribute>
            ...             //definition of fields
        </attribute>
    
            <element>           //definition of sub-<element> 
                  <attribute>           //(collection, links or XML)
                  ...                         //and additional fields
                  </attribute>
                ...
            </element>
      
    </element> 

        <methods>                 //definition of SOAP methods
            <method>
                ...
            </method>
            ...
    </methods>  
          
</srcSchema>
```

O documento XML de um esquema de dados deve conter o **`<srcschema>`** elemento raiz com os atributos **name** e **namespace** para preencher o nome e o namespace do esquema.

```xml
<srcSchema name="schema_name" namespace="namespace">
...
</srcSchema>
```

Vamos usar o seguinte conteúdo XML para ilustrar a estrutura de um schema de dados:

```xml
<recipient email="John.doe@aol.com" created="AAAA/DD/MM" gender="1"> 
  <location city="London"/>
</recipient>
```

Com seu schema de dados correspondente:

```xml
<srcSchema name="recipient" namespace="cus">
  <element name="recipient">
    <attribute name="email"/>
    <attribute name="created"/>
    <attribute name="gender"/>
    <element name="location">
      <attribute name="city"/>
   </element>
  </element>
</srcSchema>
```

## Descrição {#description}

O ponto de entrada do esquema é seu elemento principal. É fácil identificar porque ele tem o mesmo nome do esquema e deve ser filho do elemento raiz. A descrição do conteúdo começa com esse elemento.

No nosso exemplo, o elemento principal é representado pela seguinte linha:

```xml
<element name="recipient">
```

Os elementos **`<attribute>`** e **`<element>`** que seguem o elemento principal permitem definir os locais e nomes dos itens de dados na estrutura XML.

No nosso esquema de amostra, são eles:

```xml
<attribute name="email"/>
<attribute name="created"/>
<attribute name="gender"/>
<element name="location">
  <attribute name="city"/>
</element>
```

As seguintes regras devem ser seguidas:

* Cada **`<element>`** e **`<attribute>`** devem ser identificados por nome através do atributo **name**.

  >[!CAUTION]
  >
  >O nome do elemento deve ser conciso, de preferência em inglês e incluir apenas caracteres autorizados de acordo com as regras de nomenclatura XML.

* Somente elementos **`<element>`** podem conter elementos **`<attribute>`** e elementos **`<element>`** na estrutura XML.
* Um elemento **`<attribute>`** deve ter um nome exclusivo dentro de um **`<element>`**.
* É recomendado o uso de **`<elements>`** em cadeias de caracteres de dados de várias linhas.

## Tipos de dados {#data-types}

O tipo de dados é inserido pelo atributo **type** nos elementos **`<attribute>`** e **`<element>`**.

Uma lista detalhada está disponível na [documentação do Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/configuring-campaign-classic/schema-reference/elements-attributes/schema-introduction.html?lang=pt-BR#configuring-campaign-classic){target="_blank"}.

Quando este atributo não é populado, **string** é o tipo de dados padrão, a menos que o elemento contenha elementos filhos. Em caso afirmativo, ele é usado apenas para estruturar os elementos hierarquicamente (**`<location>`** elemento em nosso exemplo).

Os seguintes tipos de dados são aceitos em esquemas:

* **cadeia de caracteres**: cadeia de caracteres. Exemplos: um nome, uma cidade etc.

  O tamanho pode ser especificado por meio do atributo **length** (opcional, valor padrão &quot;255&quot;).

* **booleano**: campo booleano. Exemplo de valores possíveis: true/false, 0/1, yes/no, etc.
* **byte**, **short**, **long**: números inteiros (1 byte, 2 bytes, 4 bytes). Exemplos: uma idade, um número de conta, um número de pontos, etc.
* **double**: número de ponto flutuante de precisão dupla. Exemplos: um preço, uma taxa etc.
* **data**, **datetime**: datas e datas + horas. Exemplos: uma data de nascimento, uma data de compra etc.
* **datetimenotz**: data + hora sem dados de fuso horário.
* **período**: durações. Exemplo: prioridade.
* **memorando**: campos de texto longo (várias linhas). Exemplos: uma descrição, um comentário etc.
* **uuid**: campos &quot;uniqueidentifier&quot;

  >[!NOTE]
  >
  >Para conter um campo **uuid**, a função &quot;newuuid()&quot; deve ser adicionada e concluída com seu valor padrão.

Aqui está nosso schema de exemplo com os tipos inseridos:

```xml
<srcSchema name="recipient" namespace="cus">
  <element name="recipient">
    <attribute name="email" type="string" length="80"/>
    <attribute name="created" type="datetime"/>
    <attribute name="gender" type="byte"/>
    <element name="location">
      <attribute name="city" type="string" length="50"/>
   </element>
  </element>
</srcSchema>
```

## Propriedades {#properties}

Os elementos **`<elements>`** e **`<attributes>`** do esquema de dados podem ser enriquecidos com várias propriedades. É possível preencher um rótulo para descrever o elemento atual.

### Rótulos e descrições {#labels-and-descriptions}

* A propriedade **label** permite inserir uma breve descrição.

  >[!NOTE]
  >
  >O rótulo é associado ao idioma atual da instância.

  **Exemplo**:

  ```xml
  <attribute name="email" type="string" length="80" label="Email"/>
  ```

  O rótulo pode ser visto no formulário de entrada do Console do cliente do Adobe Campaign:

  ![Campo de entrada de email no console, rotulado Email com um endereço de email inserido.](assets/schema_label.png)

* A propriedade **desc** permite inserir uma descrição longa.

  A descrição pode ser vista do formulário de entrada na barra de status da janela principal do Console do cliente do Adobe Campaign.

  >[!NOTE]
  >
  >A descrição está associada ao idioma atual da instância.

  **Exemplo**:

  ```xml
  <attribute name="email" type="string" length="80" label="Email" desc="Email of recipient"/>
  ```

### Valores padrão {#default-values}

A propriedade **default** permite definir uma expressão que retorna um valor padrão na criação de conteúdo.

O valor deve ser uma expressão compatível com a linguagem XPath. Para obter mais informações, consulte [Referência com XPath](#reference-with-xpath).

**Exemplo**:

* Data atual: **default=&quot;GetDate()&quot;**
* Contador: **default=&quot;&#39;FRM&#39;+CounterValue(&#39;myCounter&#39;)&quot;**

  Neste exemplo, o valor padrão é construído usando a concatenação de uma cadeia de caracteres e chamando a função **CounterValue** com um nome de contador livre. O número retornado é incrementado em um em cada inserção.

  >[!NOTE]
  >
  >No Console do Cliente do Adobe Campaign, o nó **[!UICONTROL Administration>Counters]** é usado para gerenciar contadores.

Para vincular um valor padrão a um campo, é possível usar o `<default>  or  <sqldefault>   field.  </sqldefault> </default>`

`<default>`: permite preencher previamente o campo com um valor padrão ao criar entidades. O valor não será um valor SQL padrão.

`<sqldefault>`: permite que você tenha um valor adicionado ao criar um campo. Esse valor aparece como um resultado SQL. Durante uma atualização de schema, somente os novos registros serão afetados por esse valor.

### Enumerações {#enumerations}

Use [enumerações](../config/enumerations.md) livres, fixas ou baseadas em banco de dados para controlar valores de campo. Eles fornecem listas suspensas para entrada mais fácil, dados consistentes e design de esquema flexível.

#### Lista discriminada livre {#free-enumeration}

A propriedade **userEnum** permite definir uma enumeração livre para memorizar e exibir os valores inseridos por meio desse campo. A sintaxe é a seguinte:

**userEnum=&quot;nome da enumeração&quot;**

O nome dado à enumeração pode ser escolhido livremente e compartilhado com outros campos.

Esses valores são mostrados em uma lista suspensa no formulário de entrada:

![O campo Cidade no formulário de entrada mostra uma lista suspensa de valores de uma enumeração de usuários.](assets/schema_user_enum.png)

>[!NOTE]
>
>No Console do Cliente do Adobe Campaign, o nó **[!UICONTROL Administration > Enumerations]** é usado para gerenciar enumerações.

#### Definir enumeração {#set-enumeration}

A propriedade **enum** permite definir uma enumeração fixa usada quando a lista de valores possíveis é conhecida antecipadamente.

O atributo **enum** refere-se à definição de uma classe de enumeração preenchida no esquema fora do elemento principal.

As enumerações permitem que o usuário selecione um valor em uma lista suspensa em vez de inserir o valor em um campo de entrada regular:

![Lista suspensa de gênero mostrando os valores Nenhum especificado, Masculino e Feminino.](assets/schema_enum.png)

Exemplo de uma declaração de enumeração no schema de dados:

```xml
<enumeration name="gender" basetype="byte" default="0">    
  <value name="unknown" label="Not specified" value="0"/>    
  <value name="male" label="male" value="1"/>   
  <value name="female" label="female" value="2"/>   
</enumeration>
```

Uma enumeração é declarada fora do elemento principal por meio do elemento **`<enumeration>`**.

As propriedades de enumeração são as seguintes:

* **baseType**: tipo de dados associado aos valores,
* **rótulo**: descrição da enumeração,
* **nome**: nome da enumeração,
* **padrão**: valor padrão da enumeração.

Os valores de enumeração são declarados no elemento **`<value>`** com os seguintes atributos:

* **nome**: nome do valor armazenado internamente,
* **rótulo**: rótulo exibido por meio da interface gráfica.

#### enumeração dbenum {#dbenum-enumeration}

* A propriedade **dbenum** permite definir uma enumeração cujas propriedades são semelhantes às da propriedade **enum**.

  No entanto, o atributo **name** não armazena o valor internamente, ele armazena um código que permite estender as tabelas relacionadas sem modificar o esquema.

  Os valores são definidos pelo nó **[!UICONTROL Administration>Enumerations]**.

  Essa lista discriminada é usada para especificar a natureza das campanhas, por exemplo.

  ![Nova caixa de diálogo de campanha de marketing com o menu suspenso Natureza aberto, mostrando Nenhum especificado e Remarketing.](assets/schema_dbenum.png)

### Exemplo {#example}

Este é o nosso exemplo de esquema com as propriedades preenchidas:

```xml
<srcSchema name="recipient" namespace="cus">
  <enumeration name="gender" basetype="byte">    
    <value name="unknown" label="Not specified" value="0"/>    
    <value name="male" label="male" value="1"/>   
    <value name="female" label="female" value="2"/>   
  </enumeration>

  <element name="recipient">
    <attribute name="email" type="string" length="80" label="Email" desc="Email of recipient"/>
    <attribute name="created" type="datetime" label="Date of creation" default="GetDate()"/>
    <attribute name="gender" type="byte" label="gender" enum="gender"/>
    <element name="location" label="Location">
      <attribute name="city" type="string" length="50" label="City" userEnum="city"/>
   </element>
  </element>
</srcSchema>
```

## Coleções {#collections}

Uma coleção é uma lista de elementos com o mesmo nome e o mesmo nível hierárquico.

O atributo **unbound** com o valor &quot;true&quot; permite preencher um elemento de coleção.

**Exemplo**: definição do elemento de coleção **`<group>`** no esquema.

```xml
<element name="group" unbound="true" label="List of groups">
  <attribute name="label" type="string" label="Label"/>
</element>
```

Com projeção do conteúdo XML:

```xml
<group label="Group1"/>
<group label="Group2"/>
```

## Referência com XPath {#reference-with-xpath}

A linguagem XPath é usada no Adobe Campaign para referenciar um elemento ou atributo que pertence a um esquema de dados.

XPath é uma sintaxe que permite localizar um nó na árvore de um documento XML.

Os elementos são designados pelo nome e os atributos são designados pelo nome precedido pelo caractere &quot;@&quot;.

**Exemplo**:

* **@email**: seleciona o email,
* **location/@city**: seleciona o atributo &quot;city&quot; no elemento **`<location>`**
* **../@email**: seleciona o endereço de email do elemento pai do elemento atual
* **group`[1]/@label`**: seleciona o atributo &quot;label&quot; que é filho do primeiro elemento de coleção **`<group>`**
* **group`[@label='test1']`**: seleciona o atributo &quot;label&quot; que é filho do elemento **`<group>`** e contém o valor &quot;test1&quot;

>[!NOTE]
>
>Uma restrição adicional é adicionada quando o caminho cruza um subelemento. Nesse caso, a seguinte expressão deve ser colocada entre colchetes:
>
>* **location/@city** não é válido; use **`[location/@city]`**
>* **`[@email]`** e **@email** são equivalentes
>

Também é possível definir expressões complexas, como as seguintes operações aritméticas:

* **@gender+1**: adiciona 1 ao conteúdo do atributo **gender**,
* **@email + &#39;(&#39;+@created+&#39;)&#39;**: constrói uma cadeia de caracteres pegando o valor do endereço de email adicionado à data de criação entre parênteses (para o tipo de cadeia de caracteres, coloque a constante entre aspas).

Foram adicionadas funções de alto nível às expressões, a fim de enriquecer o potencial dessa linguagem.

Você pode acessar a lista de funções disponíveis por meio de qualquer editor de expressão no Console do cliente do Adobe Campaign:

![Árvore de funções do editor de expressão com grupos Aggregate, String, Date e Numerical, como Abs, Ceil e Round.](assets/schema_function.png)

**Exemplo**:

* **GetDate()**: retorna a data atual
* **Year(@created)**: retorna o ano da data contida no atributo &quot;created&quot;.
* **GetEmailDomain(@email)**: retorna o domínio do endereço de email.

## Criação de uma string através do comando compute string {#building-a-string-via-the-compute-string}

Uma **cadeia de caracteres de computação** é uma expressão XPath usada para construir uma cadeia de caracteres que representa um registro em uma tabela associada ao esquema. A **Cálculo de cadeia de caracteres** é usada principalmente na interface gráfica para exibir o rótulo de um registro selecionado.

A **Cálculo de cadeia de caracteres** é definida por meio do elemento **`<compute-string>`** sob o elemento principal do esquema de dados. Um atributo **expr** contém uma expressão XPath para calcular a exibição.

**Exemplo**: cadeia de caracteres de cálculo da tabela de destinatários.

```xml
<srcSchema name="recipient" namespace="nms">  
  <element name="recipient">
    <compute-string expr="@lastName + ' ' + @firstName +' (' + @email + ')' "/>
    ...
  </element>
</srcSchema>
```

Resultado da cadeia de caracteres computada para um destinatário: **Doe John (john.doe@aol.com)**

>[!NOTE]
>
>Se o esquema não contiver uma Cálculo de cadeia de caracteres, uma Cálculo de cadeia de caracteres será preenchida por padrão com os valores da chave primária do esquema.
