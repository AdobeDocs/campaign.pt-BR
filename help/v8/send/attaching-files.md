---
product: campaign
title: Anexo de arquivos
description: Anexo de arquivos
feature: Email
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 27d13642-2971-466b-818d-39328c198b14
TQID: 'https://experienceleague.adobe.com/4GMBlA0-rTnn8kBciPmJLozcPU1qmwM9-5sTFhxkua4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1321'
ht-degree: 71%
---
# Anexar arquivos a um email{#attaching-files}

>[!BEGINSHADEBOX]

**Nesta página:** Aprenda a seguir as medidas de proteção do anexo, anexar um arquivo local e criar anexos calculados para personalizar o conteúdo do anexo para cada destinatário.

>[!ENDSHADEBOX]

## Sobre anexos de email {#about-email-attachments}

Você pode anexar um ou mais arquivos a uma entrega de email.

>[!NOTE]
>
>Para evitar problemas de desempenho, é recomendável não incluir mais de um anexo por email. O limite recomendado pode ser configurado na lista de opções do Campaign. Consulte a [documentação do Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=pt-BR#delivery).

Há dois casos possíveis:

* Selecione um arquivo para anexar à entrega como está.
* Personalize o conteúdo do anexo para cada destinatário. Nesse caso, você precisa criar um **anexo calculado**: o nome do anexo é computado no momento da entrega de cada mensagem, dependendo do destinatário. O conteúdo também pode ser personalizado e convertido em formato PDF no momento da entrega, se você tiver a opção **Impressão digital de variáveis**.

>[!NOTE]
>
>Esse tipo de configuração é geralmente executada nos modelos da entrega. Para obter mais informações, consulte esta [página](../send/create-templates.md).

## Medidas de proteção {#attachments-guardrails}

Para evitar problemas de desempenho, as imagens incluídas nos emails não podem exceder 100 KB. Esse limite, definido por padrão, pode ser alterado na opção `NmsDelivery_MaxDownloadedImageSize`. No entanto, a Adobe recomenda fortemente evitar imagens grandes em entregas por email.

A Adobe também recomenda limitar o tamanho e o número de arquivos anexados. Por padrão, só é possível adicionar um arquivo como anexo a um email. Esse limite pode ser configurado na opção `NmsDelivery_MaxRecommendedAttachments`.

Saiba mais na lista de opções do Campaign na [documentação do Campaign Classic](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=pt-BR#delivery).

## Anexar um arquivo local {#attaching-a-local-file}

Para anexar um arquivo local a uma entrega, siga as etapas abaixo.

>[!NOTE]
>
>Você pode anexar vários arquivos a uma entrega. Os anexos podem estar em qualquer formato, incluindo o formato zipado.

1. Clique no link **[!UICONTROL Attachments]**.
1. Clique no botão **[!UICONTROL Add]**.
1. Clique em **[!UICONTROL File...]** para selecionar o arquivo a ser anexado à entrega.

   ![Caixa de diálogo Editar arquivos anexados com o menu Adicionar aberto e Arquivo... selecionada para anexar um arquivo a uma entrega de email](assets/s_ncs_user_wizard_email_attachement.png)

Você também pode arrastar e soltar o arquivo diretamente no campo **[!UICONTROL Attachments]** da entrega, ou usar o ícone **[!UICONTROL Attach]** na barra de ferramentas do assistente de entrega,

![Ícone Anexar na barra de ferramentas do assistente de entrega, ao lado da seção Parâmetros de email](assets/s_ncs_user_wizard_add_file_ico.png)

Após selecionar o documento, ele será carregado imediatamente no servidor para estar disponível no momento da entrega. Está listado no campo **[!UICONTROL Attachments]**.

![Parâmetros de email com o arquivo carregado listado no campo Anexos](assets/s_ncs_user_wizard_email_attachement_e.png)

## Criação de anexos calculados {#creating-a-calculated-attachment}

Quando você cria um anexo calculado, o nome do anexo pode ser computado durante a análise ou a entrega de cada mensagem e pode depender do destinatário. Ele também pode ser personalizado e convertido em PDF.

![Caixa de diálogo Editar arquivos anexados com o menu Adicionar aberto e o anexo Calculado... selecionado](assets/s_ncs_user_wizard_attachment.png)

Para criar um anexo personalizado, siga estas etapas:

1. Clique no link **[!UICONTROL Attachments]**.
1. Clique no botão **[!UICONTROL Add]** e selecione **[!UICONTROL Calculated attachment]**.
1. Selecione o tipo de cálculo na lista suspensa **[!UICONTROL Type]**:

![Caixa de diálogo de definição de anexo com a lista suspensa Tipo mostrando as quatro opções de anexo calculadas](assets/s_ncs_user_wizard_email01_136.png)

As seguintes opções estão disponíveis:

* **O nome do arquivo é especificado ao criar o modelo da entrega**
* **O conteúdo do arquivo é personalizado e convertido em PDF durante a entrega de cada mensagem**
* **O nome do arquivo é computado durante a análise de entrega (não pode depender do perfil do destinatário)**
* **O nome do arquivo é computado no momento da entrega para cada destinatário (pode depender do destinatário)**

### Anexar um arquivo local {#attach-a-local-file}

Se o anexo for um arquivo local, selecione a opção: **[!UICONTROL File name is specified when creating the delivery template]**. O arquivo é selecionado no local e carregado no servidor. Siga as etapas abaixo:

1. Selecione o arquivo a ser carregado no campo **[!UICONTROL Local file]**.
1. Especifique o rótulo se necessário. O rótulo substitui o nome do arquivo quando visualizado em sistemas de mensagens. Se nada for especificado, o nome do arquivo será usado por padrão.

   ![Guia Geral de definição de anexo com campos Tipo, Rótulo e Arquivo local e a opção Carregar arquivo no servidor](assets/s_ncs_user_wizard_email_calc_attachement_02.png)

1. Se necessário, selecione **[!UICONTROL Upload file on the server]** e clique em **[!UICONTROL Update on server]** para iniciar a transferência.

   ![Janela de progresso do carregamento listando as mensagens de log e mostrando a transferência de arquivos para o servidor em 100%](assets/s_ncs_user_wizard_email_calc_attachement_01.png)

O arquivo está então disponível no servidor para ser anexado às diferentes entregas criadas com base nesse modelo.

### Anexar uma mensagem personalizada {#attach-a-personalized-message}

A opção **[!UICONTROL The file content is personalized and converted into PDF format at the time of delivery for each message]** permite selecionar um arquivo com campos de personalização, como o sobrenome e o nome do destinatário pretendido.

![Documento do processador do Word contendo campos de personalização de nome e sobrenome do destinatário para um anexo do PDF](assets/s_ncs_user_wizard_email_calc_attachement_06.png)

Para este tipo de anexo, sigas as seguintes etapas de configuração:

1. Selecione o arquivo a ser carregado.
1. Especifique o rótulo se necessário.
1. Selecione **[!UICONTROL Upload file on the server]** e clique em **[!UICONTROL Update on server]** para iniciar a transferência.
1. Você pode exibir uma pré-visualização. Para fazer isso, selecione um destinatário.

   ![Caixa de diálogo de definição do anexo visualizando o PDF personalizado para um destinatário selecionado na lista de Visualização](assets/s_ncs_user_wizard_email_calc_attachement_07.png)

1. Analise sua entrega e, em seguida, inicie-a.

   Cada destinatário recebe um PDF personalizado anexado à entrega.

   ![Email recebido com um anexo personalizado do PDF, aberto para mostrar o nome do destinatário na saudação](assets/s_ncs_user_wizard_email_calc_attachement_08.png)



### Anexar um arquivo calculado {#attach-a-calculated-file}

Você pode calcular o nome do anexo durante a preparação da entrega. Para fazer isso, selecione a opção.**[!UICONTROL The file name is calculated during delivery analysis (it cannot depend on the recipient)]**

>[!NOTE]
>
>Essa opção é usada somente quando a entrega é enviada por um processo externo ou um fluxo de trabalho.

1. Especifique o rótulo que deseja aplicar ao anexo.
1. Especifique o caminho de acesso do arquivo e seu nome exato na janela de definição.

   >[!IMPORTANT]
   >
   >O arquivo deve estar presente no servidor.

   ![Definição de anexo com um script que calcula o caminho e o nome do arquivo, incluindo a data, durante a análise de entrega](assets/s_ncs_user_wizard_email_calc_attachement_04.png)

1. Analise e inicie sua entrega.

   A computação do nome de arquivo pode ser vista no log de análise.

   ![Log de análise de entrega com a linha mostrando o resultado do nome de arquivo de anexo computado realçado](assets/s_ncs_user_wizard_email_calc_attachement_05.png)

### Anexar um arquivo personalizado {#attach-a-personalized-file}

Ao selecionar o anexo, você pode escolher a opção **[!UICONTROL The file name is calculated during delivery for each recipient (it can depend on the recipient)]**. Em seguida, você pode mapear os dados de personalização do destinatário com o nome do arquivo a ser enviado.

>[!NOTE]
>
>Essa opção é usada somente quando a entrega é enviada por um processo externo ou um fluxo de trabalho.

1. Especifique o rótulo que deseja aplicar ao anexo.
1. Especifique o caminho de acesso do arquivo e seu nome exato na janela de definição. Se o nome do arquivo for personalizado, você poderá usar os Campos de personalização para os valores relevantes.

   ![Anexar definição usando o sobrenome do destinatário no caminho do arquivo para escolher um arquivo diferente para cada destinatário](assets/s_ncs_user_wizard_email_calc_attachement_010.png)

   >[!IMPORTANT]
   >
   >O arquivo deve estar presente no servidor.

1. Analise e inicie sua entrega.

   No exemplo abaixo, o arquivo anexado foi escolhido de acordo com seu nome definido nos campos de mesclagem.

   ![Email recebido com um arquivo anexado cujo nome foi compilado do sobrenome do destinatário](assets/s_ncs_user_wizard_email_calc_attachement_011.png)

### Configurações do anexo {#attachment-settings}

Para as duas primeiras opções, escolha **[!UICONTROL Upload file on the server]** ao selecionar a opção apropriada. O link **[!UICONTROL Update the file on the server]** permite iniciar o upload.

![Guia Geral de definição de anexo com Carregar arquivo no servidor selecionado e o link Atualizar no servidor](assets/s_ncs_user_wizard_email01_137.png)

Uma mensagem informa que o arquivo foi carregado no servidor:

![Definição de anexo mostrando que o arquivo já existe na mensagem do servidor](assets/s_ncs_user_wizard_email01_1371.png)

Para uma alteração de arquivo, uma mensagem de aviso é exibida:

![Definição de anexo mostrando o aviso de que o arquivo local não é igual ao do servidor](assets/s_ncs_user_wizard_email01_1372.png)

A guia **[!UICONTROL Advanced]** permite definir opções avançadas em arquivos anexados:

* Você pode definir opções de filtro para evitar o envio do arquivo anexado a todos os destinatários. A opção **[!UICONTROL Enable filtering of recipients who will receive the attachment]** ativa um campo de entrada usado para definir um script de seleção de destinatário, que deve ser inserido em JavaScript.
* Você pode criar um script do nome do arquivo para personalizá-lo.

  Insira seu texto na janela e use os campos de personalização disponíveis na lista suspensa. No exemplo a seguir, o nome do arquivo é personalizado para conter a data de hoje e o nome do destinatário.

  ![Guia Avançado com um script que personaliza o nome do arquivo anexo e o email mostrando o nome resultante](assets/s_ncs_user_wizard_email_calc_attachement_09.png)
