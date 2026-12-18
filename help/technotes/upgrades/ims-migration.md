---
title: Migração de usuários técnicos para o console do Adobe Developer
description: Saiba como migrar operadores técnicos do Campaign para a conta técnica no console do Adobe Developer
feature: Technote
role: Admin
exl-id: 775c5dbb-ef73-48dd-b163-23cfadc3dab8
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1794'
ht-degree: 0%
---
# Migração de operadores técnicos do Campaign para o Adobe Developer Console {#migrate-tech-users-to-ims}

>[!BEGINSHADEBOX]

**Nesta página:** saiba como criar um projeto do Adobe Developer Console, adicionar a API do Adobe Campaign, selecionar perfis de produto e atualizar integrações de API de terceiros para reforçar a segurança e a autenticação.

>[!ENDSHADEBOX]

Como parte do esforço para reforçar a segurança e o processo de autenticação, a partir do Campaign v8.5, o processo de autenticação para o Campaign v8 está sendo aprimorado. Os operadores técnicos agora podem usar o [Adobe Identity Management System (IMS)](https://helpx.adobe.com/br/enterprise/using/identity.html){target="_blank"} para se conectar ao Campaign. Saiba mais sobre o novo processo de autenticação de servidor para servidor na [documentação do Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/){target="_blank"}.

Um operador técnico é um perfil de usuário do Campaign que foi explicitamente criado para integração com a API. Este artigo detalha as etapas necessárias para migrar um operador técnico para uma conta técnica por meio do console do Adobe Developer.


## Você será afetado?{#ims-impacts}

Se você estiver fazendo chamadas de API de um sistema externo ao Campaign para a instância de Marketing do Campaign ou para a instância do Centro de mensagens em tempo real, será necessário migrar o(s) operador(es) técnico(s) para a(s) conta(s) técnica(s) por meio da Adobe Developer Console, conforme detalhado abaixo.

Essa alteração é aplicável a partir do Campaign v8.5 e será **obrigatória** a partir do Campaign v8.6.


## Processo de migração {#ims-migration-procedure}

Siga as etapas abaixo para criar contas técnicas no Adobe Developer Console e, em seguida, use essas contas recém-criadas para alterar os métodos de autenticação para todos os seus sistemas externos que fazem chamadas de API no Adobe Campaign.

Uma visão geral das etapas são:

* Criação de um projeto na Adobe Developer Console
* Atribuir as APIs apropriadas ao projeto recém-criado
* Conceder os Perfis de produto do Campaign necessários ao projeto
* Atualização das APIs para usar as credenciais de conta técnica recém-criadas
* Remover os operadores técnicos herdados da instância do Campaign

### Pré-requisitos para a migração{#ims-migration-prerequisites}

<!--To be able to create the technical accounts which replace the technical operators, the prerequisite that the proper Campaign Product Profiles exist within the Admin Console for all Campaign instances need to be validated. You can learn more about Product Profiles within the Adobe Console in [Adobe Developer Console documentation](https://developer.adobe.com/developer-console/docs/guides/projects/){target="_blank"}.-->

Para chamadas de API nas instâncias do Centro de mensagens, um perfil de produto deve ter sido criado durante a atualização para o Campaign v8.5 ou durante o provisionamento da instância. Este perfil de produto é nomeado como:

`campaign - <your campaign instance> - messagecenter`

Se você já estiver usando a autenticação IMS para acesso de usuários ao Campaign, os perfis de produto necessários para as chamadas de API já deverão existir no Admin Console. Se você usar um grupo de operadores personalizado no Campaign para as chamadas de API para a instância de marketing, deverá criar esse perfil de produto no Admin Console.

Para outros casos, entre em contato com o Gerenciador de transição do Adobe para que as equipes técnicas da Adobe possam migrar seus grupos de operadores e direitos nomeados existentes para os Perfis de produto no Admin Console.


### Etapa 1 - Criar o projeto do Campaign na Adobe Developer Console {#ims-migration-step-1}

Integrações são criadas como parte de um **Projeto** no Adobe Developer Console. Saiba mais sobre Projetos na [documentação do Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/projects/){target="_blank"}.

Você pode usar qualquer projeto criado anteriormente por você ou criar um novo projeto. As etapas para criar um projeto estão detalhadas na [documentação do Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/getting-started/){target="_blank"}. Você pode encontrar as principais etapas abaixo

<!--
For this migration, you must add below APIs in your project: **I/O Management API** and **Adobe Campaign**.

![](assets/do-not-localize/ims-products-and-services.png)
-->

Para criar um novo projeto, clique em **Criar novo projeto** na tela principal do Adobe Developer Console.

![Página inicial do Adobe Developer Console com a opção de início rápido Criar novo projeto realçada.](assets/New-Project.png)

Você pode usar o botão **Editar projeto** para renomear este projeto.


### Etapa 2 - Adicionar APIs ao projeto {#ims-migration-step-2}

Na tela do projeto recém-criado, adicione as APIs necessárias para usar esse projeto como uma conta técnica para suas chamadas de API para o Adobe Campaign.

Para adicionar APIs ao seu projeto, siga estas etapas:

1. Clique em **Adicionar API** para selecionar as APIs a serem adicionadas ao seu projeto.
   ![Nova página de projeto vazia no Adobe Developer Console com as opções Adicionar API, Adicionar evento e Adicionar plug-in.](assets/do-not-localize/ims-updates-01.png)
1. Selecione e adicione a API do Adobe Campaign ao seu projeto marcando a caixa no canto superior direito do cartão Adobe Campaign, que aparece ao passar o mouse sobre o cartão
   ![Adicione uma tela de API com o cartão Adobe Campaign selecionado na Experience Cloud e o botão Avançar.](assets/do-not-localize/ims-updates-02.png)
1. Clique em **Avançar** na parte inferior da tela.

### Etapa 3 - Selecionar o tipo de autenticação  {#ims-migration-step-3}

Na tela **Configurar API**, selecione o tipo de autenticação necessário. A autenticação de **servidor para servidor do OAuth** é necessária para este projeto. Verifique se ele está selecionado e clique em **Avançar** na parte inferior da tela.

![Configure a tela da API com a opção Servidor a Servidor do OAuth selecionada, um campo de nome de credencial e o botão Avançar.](assets/do-not-localize/ims-updates-03.png)

<!--
Once your project is created in the Adobe Developer Console, add an API that uses Server-to-Server authentication. Learn how to set up the OAuth Server-to-Server credential in [Adobe Developer Console documentation](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/implementation/){target="_blank"}.

When the API has been successfully connected, you can access the newly generated credentials including Client ID and Client Secret, as well as generate an access token.
-->

### Etapa 4 - Selecionar os perfis de produto {#ims-migration-step-4}

Conforme descrito na seção pré-requisitos, você deve atribuir os perfis de produto apropriados a serem usados pelo projeto. Nesta etapa, você deve selecionar o perfil ou os perfis de produto a serem usados pela conta técnica que está sendo criada.

Se essa conta técnica for usada para fazer chamadas de API para a instância do Centro de Mensagens, certifique-se de selecionar o perfil de produto Criação de Adobe que termina com `messagecenter`.

Para chamadas de API para as instâncias de Marketing, selecione o perfil de produto correspondente à instância e ao Grupo de operadores.

Após selecionar os perfis de produto necessários, clique em **Salvar API configurada** na parte inferior da tela.

<!--
You can now add your Campaign product profile to the project, as detailed below:

1. Open the Adobe Campaign API.
1. Click the **Edit product profiles** button

    ![](assets/do-not-localize/ims-edit-api.png)

1. Assign all the relevant Product Profiles to the API, for example 'messagecenter', and save your changes.
1. Browse to the **Credential details** tab of your project, and copy the **Technical Account Email** value.
-->

### Etapa 5 - Adicionar a API de gerenciamento de E/S ao projeto {#ims-migration-step-5}


Na tela do projeto, clique em **[!UICONTROL + Add to Project]** e escolha **[!UICONTROL API]** no canto superior esquerdo da tela para poder adicionar a API de Gerenciamento de E/S a este projeto.

![A página da API do Adobe Campaign com o menu Adicionar ao projeto é aberta, mostrando a API, o Evento e o Plug-in.](assets/do-not-localize/ims-updates-04.png)

Na tela **Adicionar uma API**, role para baixo para localizar o cartão **API de Gerenciamento de E/S**. Selecione-a clicando na caixa de seleção exibida ao passar o mouse sobre o cartão. Em seguida, clique em **Avançar** na parte inferior da tela.

![Adicione uma tela de API com o cartão da API de Gerenciamento de E/S selecionado e o botão Avançar.](assets/do-not-localize/ims-updates-05.png)


Na tela **Configurar API**, a autenticação de servidor para servidor OAuth já existe. Clique em **Salvar API configurada** na parte inferior da tela.


![Tela Configurar API mostrando a credencial do OAuth Server para servidor existente e o botão Salvar API configurada.](assets/do-not-localize/ims-updates-06.png)

Isso leva você de volta à tela Projeto na API de gerenciamento de E/S do projeto recém-criado. Clique no nome do projeto na navegação estrutural na parte superior da tela a ser retornada à página principal Detalhes do projeto.


### Etapa 6 - Verificar a configuração do projeto {#ims-migration-step-6}

Revise seu projeto para garantir que ele seja semelhante ao mostrado abaixo com a **API de Gerenciamento de E/S** e a **API do Adobe Campaign** visíveis na seção Produtos e Serviços e o **OAuth Server-to-Server** na seção Credenciais.

![Visão geral do projeto listando a API de Gerenciamento de E/S e o Adobe Campaign em Produtos e serviços, além de OAuth Server-to-Server.](assets/do-not-localize/ims-updates-07.png)


### Etapa 7 — validação da configuração {#ims-migration-step-7}

Para experimentar a conexão, siga as etapas detalhadas no [guia de credenciais do Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/implementation/#generate-access-tokens){target="_blank"} para gerar um token de acesso e copiar o comando cURL de amostra fornecido. Você pode criar uma chamada soap usando essas credenciais para testar se é possível autenticar e se conectar às instâncias do Adobe Campaign corretamente. Recomendamos fazer essa validação antes de fazer todas as alterações nas integrações de API de terceiros.

### Etapa 8 - Atualizar as integrações de API de terceiros {#ims-migration-step-8}

Agora você deve atualizar todas as integrações de API que fazem chamadas para o Adobe Campaign para usar a conta técnica recém-criada.

Para obter mais detalhes sobre as etapas de integração da API, incluindo um código de exemplo para uma integração suave, consulte a [documentação de autenticação da Adobe Developer Console](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/){target="_blank"}.

Abaixo estão exemplos de chamadas do SOAP que mostram as chamadas de migração de antes e depois dos sistemas de terceiros.

Ao usar a autenticação do Adobe Identity Management System (IMS), para gerar um arquivo WSDL, você deve adicionar o `Authorization: Bearer <IMS_Technical_Token_Token>` na chamada do postman:

```
curl --location --request POST 'https://<instance_url>/nl/jsp/schemawsdl.jsp?schema=nms:rtEvent' \--header 'Authorization: Bearer <Technical account access token>'
```

Depois que o processo de migração é alcançado e validado, as chamadas Soap são atualizadas conforme abaixo:

* Antes da migração: não havia suporte para o token de acesso da conta técnica.

  ```sql
  POST /nl/jsp/soaprouter.jsp HTTP/1.1
  Host: localhost:8080
  Content-Type: application/soap+xml;
  SOAPAction: "nms:rtEvent#PushEvent"
  charset=utf-8
  
  <?xml version="1.0" encoding="utf-8"?>  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:nms:rtEvent">
  <soapenv:Header/>
  <soapenv:Body>
      <urn:PushEvent>
          <urn:sessiontoken>SESSION_TOKEN</urn:sessiontoken>
          <urn:domEvent>
              <!--You may enter ANY elements at this point-->
              <rtEvent type="type" email="name@domain.com"/>
          </urn:domEvent>
      </urn:PushEvent>
  </soapenv:Body>
  </soapenv:Envelope>
  ```

* Após a migração: há suporte para o token de acesso da conta técnica. Espera-se que o token de acesso seja fornecido no cabeçalho `Authorization` como token de portador. O uso do token de sessão deve ser ignorado aqui, como mostrado na amostra de chamada soap abaixo.

  ```sql
  POST /nl/jsp/soaprouter.jsp HTTP/1.1
  Host: localhost:8080
  Content-Type: application/soap+xml;
  SOAPAction: "nms:rtEvent#PushEvent"
  charset=utf-8
  Authorization: Bearer <IMS_Technical_Token_Token>
  
  <?xml version="1.0" encoding="utf-8"?>  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:nms:rtEvent">
  <soapenv:Header/>
  <soapenv:Body>
      <urn:PushEvent>
          <urn:sessiontoken></urn:sessiontoken>
          <urn:domEvent>
              <!--You may enter ANY elements at this point-->
              <rtEvent type="type" email="name@domain.com"/>
          </urn:domEvent>
      </urn:PushEvent>
  </soapenv:Body>
  </soapenv:Envelope>
  ```

### Etapa 9 - (opcional) Atualizar o operador de conta técnica no console do cliente do Campaign {#ims-migration-step-9}

Esta etapa é opcional e só está disponível nas Instâncias de marketing, não em nenhuma instância do Centro de mensagens. Se permissões específicas de pasta ou direitos nomeados tiverem sido definidos para o Operador técnico, não por meio dos Grupos de operadores atribuídos. Agora, seria necessário atualizar o usuário recém-criado da conta técnica no Admin Console para conceder as permissões da pasta ou os direitos nomeados necessários.

Observe que o usuário da conta técnica NÃO existirá no Adobe Campaign até que pelo menos uma chamada à API seja feita para a instância do Campaign, momento em que o IMS criará o usuário no Campaign. Se não conseguir localizar os usuários técnicos no Campaign, verifique se você conseguiu enviar uma chamada de API com êxito, conforme descrito [na Etapa 7](#ims-migration-step-7).

1. Para aplicar as alterações necessárias para o novo Usuário da conta técnica, localize-as no console do cliente do Campaign por endereço de email. Esse endereço de email foi criado durante as etapas de Criação e autenticação de projeto acima.

   Você pode localizar este endereço de email clicando no cabeçalho **Servidor a Servidor OAuth** na seção **Credenciais** do Projeto.

   ![Visão geral do projeto com a credencial Servidor a Servidor OAuth a ser selecionada na seção Credenciais.](assets/do-not-localize/ims-updates-07.png)

   Na tela Credenciais, role para baixo para localizar o **Email da conta técnica** e clique no botão **Copiar**.

   ![Detalhes de credencial do servidor para servidor OAuth com o botão Gerar token de acesso, ID do cliente e segredo do cliente.](assets/do-not-localize/ims-updates-08.png)

1. Agora é necessário atualizar o operador técnico recém-criado no console do cliente do Adobe Campaign. Você deve aplicar as permissões existentes da pasta do operador técnico ao novo operador técnico.

   Para atualizar esse operador, siga estas etapas:

   1. No explorador do console do cliente do Campaign, navegue até **Administração > Gerenciamento de acesso > Operadores**.
   1. Acesse o operador técnico existente usado para APIs.
   1. Navegue até as permissões da pasta e verifique os direitos.
   1. Aplique as mesmas permissões ao operador técnico recém-criado. O email deste operador é o valor **Email da Conta Técnica** copiado anteriormente.
   1. Salve as alterações.


>[!CAUTION]
>
>O novo operador técnico deve ter feito pelo menos uma chamada à API para ser adicionada ao console do cliente do Campaign.
>

### Etapa 10 - Remover o operador técnico antigo do Adobe Campaign {#ims-migration-step-10}

Depois de migrar todos os sistemas de terceiros para usar a nova conta técnica com autenticação IMS, é possível excluir o operador técnico antigo do console do cliente do Campaign.

Para fazer isso, faça logon no console do cliente do Campaign, navegue até **Administração > Gerenciamento de acesso > Operadores**, localize os usuários técnicos antigos e exclua-os.
