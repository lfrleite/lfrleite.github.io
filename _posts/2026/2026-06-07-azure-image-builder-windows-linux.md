---
#layout: post
title: "Azure VM Image Builder na prática: Windows Server 2022/2025, Ubuntu 24.04 e Debian 13"
date: 2026-06-07 08:00:00 -03:00
categories: [Azure]
tags: [azure, azure-image-builder, windows-server, linux, golden-image]
slug: 'azure-image-builder-windows-linux'
mermaid: true
image:
  path: assets/img/008/001-azure-image-builder-windows-linux.png
---

Fala pessoALL! Tranquilidade total?

Hoje vamos montar imagens personalizadas de Windows Server e Linux usando o **Azure VM Image Builder**.

Quem trabalha com infraestrutura conhece o trabalho de instalar os mesmos pacotes e repetir configurações em várias VMs. Fazer isso manualmente resolve no começo, mas não ajuda muito quando precisamos padronizar dezenas de máquinas.

A proposta é preparar essas imagens uma vez e publicá-las na **Azure Compute Gallery**. Depois poderemos criar novas VMs utilizando uma versão conhecida da imagem.

Vou trabalhar com quatro sistemas operacionais:

- Windows Server 2022;
- Windows Server 2025;
- Ubuntu 24.04 LTS;
- Debian 13.

Vamos configurar a rede, criar as permissões e preparar os templates. Depois executaremos os builds e criaremos uma VM de cada sistema para conferir as customizações.

> **Status do laboratório:** a rede, a Managed Identity, a galeria e as quatro definições de imagem já estão criadas. Os builds, a publicação das versões e os testes nas VMs ainda não foram executados. As próximas capturas serão acrescentadas após cada validação.
{: .prompt-warning }

Agora vamos colocar a mão na massa!

---

## O que é o Azure VM Image Builder?

O **Azure VM Image Builder (AIB)** pega uma imagem de origem, executa os comandos que configuramos e publica o resultado. Podemos atualizar pacotes, instalar ferramentas e deixar a imagem preparada para provisionar novas VMs.

Vamos utilizar a **Azure Compute Gallery** para armazenar as imagens e suas versões. É dessas versões que criaremos as VMs de teste.

O caminho que seguiremos é simples: **Marketplace → Image Builder → Compute Gallery → VM de teste**.

```mermaid
flowchart TB
    A["Matriz de Imagens<br/>Azure Image Builder"]

    A --> W["Windows Server"]
    A --> L["Linux"]

    W --> W22["Windows Server 2022"]
    W --> W25["Windows Server 2025"]

    L --> U24["Ubuntu 24.04"]
    L --> D13["Debian 13"]

    W22 --> C1["Customizações Windows"]
    W25 --> C1

    U24 --> C2["Customizações Linux"]
    D13 --> C2

    C1 --> G["Azure Compute Gallery"]
    C2 --> G

    G --> V["Versões das Imagens"]
    V --> VM["VMs Padronizadas"]
```

---

## O que vamos construir neste laboratório?

Escolhi estas quatro imagens para o laboratório:

| Sistema Operacional | Imagem base                                   | Destino               |
| ------------------- | --------------------------------------------- | --------------------- |
| Windows Server 2022 | Windows Server 2022 Datacenter: Azure Edition | Azure Compute Gallery |
| Windows Server 2025 | Windows Server 2025 Datacenter: Azure Edition | Azure Compute Gallery |
| Ubuntu 24.04 LTS    | Ubuntu 24.04 LTS Server Gen2                  | Azure Compute Gallery |
| Debian 13           | Debian 13 Gen2                                | Azure Compute Gallery |

Todas as definições serão criadas como:

```text
Generalized
Generation 2
TrustedLaunchSupported
```

Vamos trabalhar com imagens **Generalized**. Durante a preparação, informações específicas da VM de origem são removidas para que cada VM nova tenha seu próprio provisionamento. O modelo **Specialized** preserva o estado da máquina original e não será utilizado neste laboratório.


## Arquitetura do laboratório

Antes de entrar no Portal, veja como organizei as permissões, a rede usada no build e a galeria que receberá as imagens.

**GOVERNANÇA E PERMISSÕES**

```mermaid
flowchart TB
    MG["Management Group<br/>LABS_PRD"] --> SUB["Subscription do laboratório"]
    SUB --> RG["Resource Group do AIB"]
    MG --> ROLE["Custom Role - definição"]
    ROLE -. "Atribuição no RG" .-> RG
    RG --> MI["Managed Identity"]
    RG --> GAL["Azure Compute Gallery"]
    MI -. "Permissões para publicar" .-> GAL
```

---
**REDE E PROCESSO DE BUILD**
```mermaid
flowchart LR
    PIP["Public IP Standard"] --> NAT["NAT Gateway<br/>Saída explícita"]

    subgraph VNET["VNet dedicada"]
        direction TB

        SB["Subnet de Build<br/>VM temporária"]
        SA["Subnet de ACI<br/>Delegada"]
    end

    NAT --> SB
    NAT --> SA

    AIB["Azure VM Image Builder"] --> SRG["Staging Resource Group<br/>Recursos temporários"]

    SRG --> VM["VM temporária de Build"]
    SRG --> ACI["Azure Container Instance<br/>Build isolado"]

    SB --> VM
    SA --> ACI

    VM --> CUSTOM["Customizações<br/>Atualizações e configurações"]
    ACI --> CUSTOM

    CUSTOM --> VALIDATE["Validações da imagem"]
    VALIDATE --> OUTPUT["Artefato de imagem<br/>Pronto para publicação"]
```
---
**PUBLICAÇÃO E VALIDAÇÃO DA IMAGEM CRIADA**
```mermaid
flowchart LR
    OUTPUT["Artefato produzido<br/>pelo Image Builder"]

    ACG["Azure Compute Gallery"] --> IDF["Image Definition<br/>Windows ou Linux"]

    OUTPUT --> VERSION["Image Version<br/>1.0.0, 1.0.1..."]
    IDF --> VERSION

    VERSION --> TESTVM["VM de validação<br/>Sem IP público"]
    TESTNET["Subnet de Teste"] --> TESTVM

    TESTVM --> TESTS["Testes de boot, agente,<br/>rede e customizações"]

    TESTS -->|Aprovada| READY["Imagem homologada<br/>Pronta para consumo"]
    TESTS -->|Reprovada| FIX["Ajustar template<br/>e executar novo build"]

    FIX --> OUTPUT
```

---

## Sobre a nomenclatura

Para facilitar os testes, vou seguir um padrão de nomes baseado no Cloud Adoption Framework (CAF).

| Recurso                       | Nome sugerido                |
| ----------------------------- | ---------------------------- |
| Resource Group                | `rg-aib-lab-wus2-001`        |
| Virtual Network               | `vnet-aib-lab-wus2-001`      |
| Subnet para Build VM          | `snet-aib-build-wus2-001`    |
| Subnet para ACI               | `snet-aib-aci-wus2-001`      |
| Subnet para VMs de teste      | `snet-aib-test-wus2-001`     |
| Public IP do NAT Gateway      | `pip-nat-aib-lab-wus2-001`   |
| NAT Gateway                   | `nat-aib-lab-wus2-001`       |
| Managed Identity              | `id-aib-lab-wus2-001`        |
| Azure Compute Gallery         | `gal_aib_lab_wus2_001`       |
| Custom Role                   | `role-aib-lab-image-builder` |
| Image Definition Windows 2022 | `imgdef-winsrv2022`       |
| Image Definition Windows 2025 | `imgdef-winsrv2025`       |
| Image Definition Ubuntu 24.04 | `imgdef-ubuntu2404`       |
| Image Definition Debian 13    | `imgdef-debian13`         |

> O nome da galeria usa underline (`_`) porque esse recurso tem regras próprias de nomenclatura. 
{: .prompt-info }

> As subnets estão privadas (`defaultOutboundAccess: false`) e utilizaremos um NAT Gateway para saída. Também precisamos garantir que o ACI consiga se comunicar com a VM temporária usada no build. 
{: .prompt-info }

---

## Pré-requisitos

Confira os pré-requisitos antes de começar:

* Permissões para criar os recursos e gerenciar atribuições RBAC. Como a Custom Role será criada no Management Group, é necessário possuir `Microsoft.Authorization/roleDefinitions/write` naquele escopo. Ser Owner apenas da subscription não garante essa permissão;
* Região com suporte ao Azure VM Image Builder;
* Cotas disponíveis para criação temporária de recursos de build;
* Nenhuma Azure Policy bloqueando recursos temporários, como:
  * Virtual Machine;
  * Network Interface;
  * Disk;
  * Storage Account;
  * Azure Container Instance;
  * Network Security Group;
  * Private Endpoint, dependendo da topologia.

> Confira as Azure Policies aplicadas à assinatura. O Image Builder cria recursos temporários durante o build, e alguma política pode impedir essa criação. 
{: .prompt-warning }

> **Custo:** o NAT Gateway gera cobrança mesmo sem build, enquanto estiver provisionado. As versões das imagens também consomem armazenamento. Confira os preços da região antes de executar. 
{: .prompt-info }

---

## Imagens base que serão utilizadas

Estes são os identificadores das imagens que iremos consultar no Marketplace da região **West US 2**. A disponibilidade precisa ser confirmada antes de criar cada template.

### Windows Server 2022

```text
Publisher: MicrosoftWindowsServer
Offer: WindowsServer
SKU: 2022-datacenter-azure-edition
Version: latest
```

### Windows Server 2025

```text
Publisher: MicrosoftWindowsServer
Offer: WindowsServer
SKU: 2025-datacenter-azure-edition
Version: latest
```

### Ubuntu 24.04 LTS

```text
Publisher: Canonical
Offer: ubuntu-24_04-lts
SKU: server
Version: latest
```

### Debian 13

```text
Publisher: Debian
Offer: debian-13
SKU: 13-gen2
Version: latest
```

---

## Passo 1 - Registrar os providers necessários

Vamos começar conferindo os Resource Providers necessários. Se algum ainda não estiver registrado, faça o registro antes de avançar.

No Cloud Shell:

```bash
az provider register --namespace Microsoft.VirtualMachineImages
az provider register --namespace Microsoft.Compute
az provider register --namespace Microsoft.KeyVault
az provider register --namespace Microsoft.Storage
az provider register --namespace Microsoft.Network
az provider register --namespace Microsoft.ContainerInstance
az provider register --namespace Microsoft.ManagedIdentity
```

![azure-image-builder](assets/img/008/002-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

Em seguida valide se os providers foram registrados corretamente:

```bash
az provider show --namespace Microsoft.VirtualMachineImages --query registrationState -o tsv
az provider show --namespace Microsoft.Compute --query registrationState -o tsv
az provider show --namespace Microsoft.Network --query registrationState -o tsv
az provider show --namespace Microsoft.ContainerInstance --query registrationState -o tsv
```

![azure-image-builder](assets/img/008/003-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

Os providers utilizados devem retornar **Registered**.

> Caso algum provider esteja como `Registering`, consulte novamente até aparecer `Registered`. 
{: .prompt-info }

---

## Passo 2 - Criar o Resource Group

Crie um Resource Group para manter os recursos do laboratório organizados. Vou utilizar **West US 2**.

No Portal:

1 - Acesse **Resource groups** e clique em **Create**;

2 - Na aba **Basics**, selecione a mesma subscription que está ativa no Cloud Shell;

3 - Em **Resource group**, informe:

```text
rg-aib-lab-wus2-001
```

4 - Em **Region**, selecione **West US 2**;

5 - Clique em **Review + Create** e depois em **Create**.

A região do Resource Group não define a região dos recursos criados nele. Por isso, também vamos selecionar **West US 2** ao criar a VNet, o NAT Gateway e a Managed Identity.

![azure-image-builder](assets/img/008/004-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

---

## Passo 3 - Criar a VNet dedicada para o build

A rede terá três subnets, cada uma com uma função:

| Subnet | Uso |
| --- | --- |
| `snet-aib-build-wus2-001` | VM temporária do build |
| `snet-aib-aci-wus2-001` | ACI usado no build isolado |
| `snet-aib-test-wus2-001` | VMs usadas nos testes das imagens |

A subnet do ACI precisa ser delegada ao serviço Azure Container Instances. Vamos fazer isso no Passo 5.

1. Pesquise por **Virtual networks**;
2. Clique em **Create**;
3. Informe:
   * Resource group: `rg-aib-lab-wus2-001`;
   * Name:
   ```text
   vnet-aib-lab-wus2-001
   ```
   * Region: `West US 2`;
4. Em **IP Addresses**, configure:

   * Address space:
   ```text
   10.250.0.0/16
   ```
5. Crie as subnets:

   * Subnet para criação da VM Temporária:
   ```text
   snet-aib-build-wus2-001
   ``` 
   com 
   ```text
   10.250.1.0/24
   ```
   
   * Subnet para criação do ACI de forma isolada:
    ```text
    snet-aib-aci-wus2-001
    ``` 
    com 
    ```text
    10.250.2.0/24
    ```

   * Subnet para as VMs de validação da imagem:
    ```text
    snet-aib-test-wus2-001
    ``` 
    com 
    ```text
    10.250.3.0/24
    ```
6. Clique em **Review + Create**;
7. Clique em **Create**.

![azure-image-builder](assets/img/008/005-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

> Na criação das subnets, confira se **Private subnet** (sem acesso de saída padrão) está habilitado. No próximo passo, vamos associar o NAT Gateway para permitir a saída necessária durante os builds e os testes.
{: .prompt-warning }

---

## Passo 4 - Criar o NAT Gateway

Como as subnets são privadas, precisamos configurar a saída para a internet. O NAT Gateway ficará associado às três subnets para permitir que o ACI e a VM de build acessem os serviços necessários durante a execução.

1. Pesquise por **NAT Gateways**;
2. Clique em **Create**;
3. Informe:
   * Resource group: `rg-aib-lab-wus2-001`;
   * Name:
   ```text
   nat-aib-lab-wus2-001
   ```
   * Region: `West US 2`;
   * SKU: selecione `Standard`;
4. Em **Outbound IP**, configure:
   * Clique em **Add public IP addresses or prefixes**;
   * Clique em **Create a public IP address**;
   * Name:
   ```text
   pip-nat-aib-lab-wus2-001
   ```
   * Clique em **OK** e depois em **Save**.

![azure-image-builder](assets/img/008/013-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

5. Em **Networking**, selecione a VNet `vnet-aib-lab-wus2-001` e associe as três subnets:
   * `snet-aib-build-wus2-001`;
   * `snet-aib-aci-wus2-001`;
   * `snet-aib-test-wus2-001`.
6. Clique em **Review + Create** e depois em **Create**.

![azure-image-builder](assets/img/008/014-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

O NAT Gateway fornece conectividade de saída. Ele não libera conexões de entrada para as VMs.

---

## Passo 5 - Preparar a subnet do ACI e a Managed Identity

### Delegar a subnet do ACI

A subnet reservada para o ACI precisa da delegação `Microsoft.ContainerInstance/containerGroups`. Vou configurar isso pelo Cloud Shell:

```bash
az network vnet subnet update \
  --resource-group rg-aib-lab-wus2-001 \
  --vnet-name vnet-aib-lab-wus2-001 \
  --name snet-aib-aci-wus2-001 \
  --delegations Microsoft.ContainerInstance/containerGroups
```

![azure-image-builder](assets/img/008/006-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

### Criar a Managed Identity

O Image Builder vai utilizar essa identidade para acessar a rede e publicar as versões na Compute Gallery. As permissões serão configuradas no Passo 8.

1 - No Portal, pesquise por **Managed Identities** e clique em **Create**:

![azure-image-builder](assets/img/008/008-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

2 - Informe:
   * Resource group: `rg-aib-lab-wus2-001`;
   * Region: `West US 2`;
   * Name: `id-aib-lab-wus2-001`.
3 - Em **Isolation Scope**, mantenha `None` para reproduzir a configuração deste laboratório. Se optar por `Regional`, a identidade só poderá ser atribuída a recursos de origem na mesma região. Faça essa escolha antes da criação; o Portal não permite alterá-la depois. [Documentação sobre Isolation Scope](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/configure-managed-identities-isolation-scope).
4 - Inclua as tags conforme a governança que estiver utilizando.
5 - Clique em **Review + Create** e depois em **Create**.

![azure-image-builder](assets/img/008/009-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

### Consultar os IDs usados nos próximos passos

Como o Portal e o Cloud Shell estão na mesma subscription, não precisamos trocar o contexto. Vou consultar os IDs que serão referenciados nos templates e na atribuição RBAC.

Execute este bloco na mesma sessão do Cloud Shell:

```bash
SUBSCRIPTION_ID=$(az account show --query id -o tsv)

IDENTITY_ID=$(az identity show \
  --resource-group rg-aib-lab-wus2-001 \
  --name id-aib-lab-wus2-001 \
  --query id -o tsv)

IDENTITY_PRINCIPAL_ID=$(az identity show \
  --resource-group rg-aib-lab-wus2-001 \
  --name id-aib-lab-wus2-001 \
  --query principalId -o tsv)

BUILD_SUBNET_ID=$(az network vnet subnet show \
  --resource-group rg-aib-lab-wus2-001 \
  --vnet-name vnet-aib-lab-wus2-001 \
  --name snet-aib-build-wus2-001 \
  --query id -o tsv)

ACI_SUBNET_ID=$(az network vnet subnet show \
  --resource-group rg-aib-lab-wus2-001 \
  --vnet-name vnet-aib-lab-wus2-001 \
  --name snet-aib-aci-wus2-001 \
  --query id -o tsv)

printf 'SUBSCRIPTION_ID=%s\nIDENTITY_ID=%s\nIDENTITY_PRINCIPAL_ID=%s\nBUILD_SUBNET_ID=%s\nACI_SUBNET_ID=%s\n' \
  "$SUBSCRIPTION_ID" "$IDENTITY_ID" "$IDENTITY_PRINCIPAL_ID" "$BUILD_SUBNET_ID" "$ACI_SUBNET_ID"
```

Os valores têm funções diferentes:

- `SUBSCRIPTION_ID`: identifica a subscription nos templates e no escopo da atribuição RBAC;
- `IDENTITY_ID`: Resource ID da Managed Identity, utilizado no template;
- `IDENTITY_PRINCIPAL_ID`: identifica a identidade na atribuição da Custom Role;
- `BUILD_SUBNET_ID` e `ACI_SUBNET_ID`: Resource IDs das subnets, utilizados em `vmProfile.vnetConfig`.

Mantenha essa sessão do Cloud Shell aberta. Se abrir outra sessão, execute o bloco novamente.

<!-- PRINT PENDENTE: substituir as antigas capturas 007 e 010 por uma única captura do bloco consolidado, mostrando a subscription e os cinco valores. -->

---

## Passo 6 - Criar a Azure Compute Gallery

Vamos criar a **Azure Compute Gallery**, que receberá as versões geradas pelo Image Builder.

 
{: .prompt-info }

Pelo portal:

1. Pesquise por **Azure Compute Galleries**;
2. Clique em **Create**;
3. Na aba **Basics** informe:
   * Resource group: `rg-aib-lab-wus2-001`;
   * Name: 
   ```text
   gal_aib_lab_wus2_001
   ```
   * Region: `West US 2`;
   * Description: `Esta galeria de imagens será utilizada para criações padronizadas exclusivas ao Azure Image Builder` - *A descrição é opcional, mas altamente recomendável*

![azure-image-builder](assets/img/008/011-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

4. Na aba **Sharing** manteremos o método via RBAC, pois não iremos produzir uma imagem a ser compartilhada publicamente para comunidade;
5. Adicione as **Tags** conforme a governança da sua empresa;
6. Clique em **Review + Create**;
7. Clique em **Create**.

![azure-image-builder](assets/img/008/012-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

---

## Passo 7 - Criar as Image Definitions

Antes dos comandos, precisamos diferenciar três elementos:

| Conceito         | Explicação                                                   |
| ---------------- | ------------------------------------------------------------ |
| Gallery          | Galeria onde as imagens ficam organizadas                    |
| Image Definition | Definição lógica da imagem                                   |
| Image Version    | Versão publicada da imagem                                   |
| Generalized      | Imagem preparada para criar novas VMs                        |
| Specialized      | Imagem ainda ligada à identidade/configuração original da VM |

As quatro definições serão criadas como:

* `Generalized`;
* Hyper-V Generation `V2`;
* `TrustedLaunchSupported`.

A definição `TrustedLaunchSupported` permite que a imagem seja utilizada tanto em VMs Gen2 padrão quanto em VMs configuradas com Trusted Launch.

Vamos trabalhar com imagens **Generalized**, pois queremos criar VMs independentes a partir da mesma versão.

**As atividades abaixo utilizaremos o Cloud Shell:**

### Windows Server 2022

```bash
az sig image-definition create \
  --resource-group rg-aib-lab-wus2-001 \
  --gallery-name gal_aib_lab_wus2_001 \
  --gallery-image-definition imgdef-winsrv2022 \
  --publisher RuizSolutions \
  --offer base-windows \
  --sku winsrv2022 \
  --os-type Windows \
  --os-state Generalized \
  --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

![azure-image-builder](assets/img/008/015-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>
---

### Windows Server 2025

```bash
az sig image-definition create \
  --resource-group rg-aib-lab-wus2-001 \
  --gallery-name gal_aib_lab_wus2_001 \
  --gallery-image-definition imgdef-winsrv2025 \
  --publisher RuizSolutions \
  --offer base-windows \
  --sku winsrv2025 \
  --os-type Windows \
  --os-state Generalized \
  --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

![azure-image-builder](assets/img/008/016-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>
---

### Ubuntu 24.04

```bash
az sig image-definition create \
  --resource-group rg-aib-lab-wus2-001 \
  --gallery-name gal_aib_lab_wus2_001 \
  --gallery-image-definition imgdef-ubuntu2404 \
  --publisher RuizSolutions \
  --offer base-linux \
  --sku ubuntu2404 \
  --os-type Linux \
  --os-state Generalized \
  --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

![azure-image-builder](assets/img/008/017-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>
---

### Debian 13

```bash
az sig image-definition create \
  --resource-group rg-aib-lab-wus2-001 \
  --gallery-name gal_aib_lab_wus2_001 \
  --gallery-image-definition imgdef-debian13 \
  --publisher RuizSolutions \
  --offer base-linux \
  --sku debian13 \
  --os-type Linux \
  --os-state Generalized \
  --hyper-v-generation V2 \
  --features SecurityType=TrustedLaunchSupported
```

![azure-image-builder](assets/img/008/018-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

> **Antes dos builds:** confirme se a imagem de origem é Gen2 e se o tipo de segurança é compatível com a definição da galeria. No AIB, a Microsoft exige compatibilidade entre origem e destino quando utilizamos `TrustedLaunchSupported`. Uma imagem de origem Gen2 comum não deve ser tratada automaticamente como `TrustedLaunchSupported`. Vamos verificar cada SKU antes de executar os templates. 
{: .prompt-warning }

---

## Passo 8 - Criar a Custom Role para o Azure Image Builder

Já temos a rede, a identidade e a galeria. Agora vamos configurar as permissões da Managed Identity.

Vou criar uma **Custom Role** com as ações necessárias. Para esse cenário, não precisamos conceder Contributor à Managed Identity no Resource Group inteiro.

### Preparando o JSON

**Baixe o arquivo [Custom_Role_AIB.json](https://github.com/lfrleite/Ruiz-Online/blob/main/Azure%20Image%20Builder/Custom_Role_AIB.json) no meu repositório.**

O arquivo contém estas permissões:

```json
{
  "properties": {
    "roleName": "role-aib-lab-image-builder",
    "description": "Permissões necessárias para o Azure VM Image Builder publicar imagens na Azure Compute Gallery utilizando VNet dedicada.",
    "assignableScopes": [
      "/providers/Microsoft.Management/managementGroups/<MANAGEMENT_GROUP_ID>"
    ],
    "permissions": [
      {
        "actions": [
          "Microsoft.Compute/galleries/read",
          "Microsoft.Compute/galleries/images/read",
          "Microsoft.Compute/galleries/images/versions/read",
          "Microsoft.Compute/galleries/images/versions/write",
          "Microsoft.Compute/images/read",
          "Microsoft.Compute/images/write",
          "Microsoft.Compute/images/delete",
          "Microsoft.Network/virtualNetworks/read",
          "Microsoft.Network/virtualNetworks/subnets/join/action"
        ],
        "notActions": [],
        "dataActions": [],
        "notDataActions": []
      }
    ]
  }
}
```

Antes de importar, substitua `<MANAGEMENT_GROUP_ID>` pelo ID do seu Management Group. Se precisar consultar, use o Cloud Shell:

```bash
az account management-group list --query "[].{Nome:displayName, Id:name}" -o table
```

> Esse arquivo é para a opção **Start from JSON** do Portal. O formato utilizado pelo comando `az role definition create` é diferente. Não misture os dois.
{: .prompt-warning }

> Para criar essa role no Management Group, é necessário ter permissão `Microsoft.Authorization/roleDefinitions/write` nesse escopo. Ser Owner somente da assinatura não é suficiente.
{: .prompt-info }

### Criando a role pelo Azure Portal

1. Acesse **Management groups** e abra o grupo que contém a assinatura do laboratório. No meu caso, `LABS_PRD`.
2. Entre em **Access control (IAM)** e clique em **Add > Add custom role**.

![azure-image-builder](assets/img/008/019-azure-image-builder-windows-linux.png){: .shadow .rounded-10 }
<br>

3. Na aba **Basics**, selecione **Start from JSON**. Os campos estarão vazios antes de importar o arquivo.

<!-- PRINT 020 PENDENTE: Basics com Start from JSON antes do upload. -->

4. Clique no ícone de pasta em **File** e escolha `Custom_Role_AIB.json`. Confira se o nome `role-aib-lab-image-builder` e a descrição foram carregados corretamente.

<!-- PRINT 021 PENDENTE: Basics após upload do JSON, mostrando nome, descrição e validação. -->

5. Abra **Permissions** e confira se as ações foram importadas. Entre elas devem aparecer `Microsoft.Compute/galleries/images/versions/write` e `Microsoft.Network/virtualNetworks/subnets/join/action`.

<!-- PRINT 022 PENDENTE: Aba Permissions com as nove ações da Custom Role. -->

6. Em **Assignable scopes**, confira se o Management Group informado no JSON está correto.

<!-- PRINT 023 PENDENTE: Aba Assignable scopes mostrando o Management Group. -->

> **Assignable scopes** informa onde a role poderá ser utilizada. Isso não concede permissão automaticamente a nenhuma identidade.
{: .prompt-info }

7. Acesse a aba **JSON** e confira o resultado final. Valide o nome da role, as ações e o escopo.

<!-- PRINT 024 PENDENTE: Aba JSON com a definição completa da Custom Role. -->

8. Clique em **Review + create** e finalize em **Create**.

<!-- PRINT 025 PENDENTE: Confirmação da criação da Custom Role. -->

### Atribuindo a role à Managed Identity

Criar a role e atribuí-la à identidade são etapas diferentes. Vamos fazer a atribuição no Resource Group do laboratório.

1. Abra o Resource Group `rg-aib-lab-wus2-001` e acesse **Access control (IAM)**.
2. Clique em **Add > Add role assignment**.
3. Procure a role `role-aib-lab-image-builder`.
4. Em **Members**, selecione **Managed identity** e escolha `id-aib-lab-wus2-001`.
5. Confirme o escopo do Resource Group e finalize em **Review + assign**.
6. Volte em **Role assignments** e confirme se a identidade aparece com a role correta.

<!-- PRINT 026 PENDENTE: IAM do Resource Group mostrando a atribuição à Managed Identity. -->

Se preferir fazer a atribuição pelo Cloud Shell, utilize as variáveis que obtivemos no Passo 5. Confira o escopo antes de executar:

```bash
az role assignment create \
  --assignee-object-id $IDENTITY_PRINCIPAL_ID \
  --assignee-principal-type ServicePrincipal \
  --role "role-aib-lab-image-builder" \
  --scope /subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-aib-lab-wus2-001
```

Para validar a atribuição sem alterar nenhum recurso:

```bash
RG="rg-aib-lab-wus2-001"
IDENTITY="id-aib-lab-wus2-001"
PID=$(az identity show -g "$RG" -n "$IDENTITY" --query principalId -o tsv)
az role assignment list --assignee-object-id "$PID" --all --include-inherited --fill-principal-name false --query "[].{Role:roleDefinitionName,Scope:scope}" -o table
```

Precisamos encontrar a role atribuída à identidade no Resource Group (ou em um escopo herdado que cubra os recursos). Se a consulta não mostrar nenhuma atribuição, ainda não podemos considerar essa etapa concluída.

---

## Passo 9 - Conferir os recursos temporários do Image Builder

Antes do primeiro template, veja onde o Image Builder cria os recursos temporários.

Durante o build, o serviço cria um Resource Group de staging com os recursos temporários para preparar a imagem. A Managed Identity que configuramos será utilizada para acessar recursos como a galeria e a VNet.

Você provavelmente verá um Resource Group temporário parecido com:

```text
IT_rg-aib-lab-wus2-001_<nome-do-template>
```

Dentro dele podem aparecer recursos como:

* VM temporária de build;
* Discos temporários;
* NIC;
* Storage Account;
* Azure Container Instance;
* NSG;
* Recursos de rede temporários.

O staging Resource Group pode continuar existindo depois do build. A exclusão do staging criado pelo serviço está associada à exclusão do Image Template, por isso não devemos presumir que tudo desaparecerá ao terminar a execução.

> Não exclua o staging Resource Group manualmente. Primeiro confira o status e salve os logs; a limpeza será feita pela exclusão do Image Template. 
{: .prompt-danger }



---

## Passo 10 - Criar o template da imagem Windows Server 2022

A infraestrutura está preparada, mas ainda precisamos confirmar a atribuição da Custom Role antes de criar o primeiro Image Template.

Se você abriu outra sessão do Cloud Shell, recupere as variáveis abaixo. Elas serão usadas nos quatro templates; os IDs não precisam aparecer nos prints publicados:

```bash
RG="rg-aib-lab-wus2-001"
VNET="vnet-aib-lab-wus2-001"
SUBSCRIPTION_ID=$(az account show --query id -o tsv)
IDENTITY_ID=$(az identity show -g "$RG" -n id-aib-lab-wus2-001 --query id -o tsv)
BUILD_SUBNET_ID=$(az network vnet subnet show -g "$RG" --vnet-name "$VNET" -n snet-aib-build-wus2-001 --query id -o tsv)
ACI_SUBNET_ID=$(az network vnet subnet show -g "$RG" --vnet-name "$VNET" -n snet-aib-aci-wus2-001 --query id -o tsv)
```

Também confira se a SKU da imagem de origem está disponível em West US 2. A opção `latest` permite pegar a versão mais recente do Marketplace, mas, para reproduzir o mesmo resultado futuramente, será importante registrar a versão efetivamente utilizada.

Vamos começar com Windows Server 2022.

**Os quatro templates JSON estão descritos abaixo.** Depois dos testes, vou colocar as versões validadas no [repositório de apoio](https://github.com/lfrleite/Ruiz-Online/tree/main/Azure%20Image%20Builder).

No Cloud Shell Bash, abra um arquivo com o editor:

```bash
nano aib-winsrv2022-template.json
```

Cole o JSON abaixo. No `nano`, salve com **Ctrl+O**, confirme com **Enter** e saia com **Ctrl+X**.

> No Windows, o customizer `WindowsUpdate` está limitado a **20 atualizações** por execução. Isso não garante que o sistema ficará totalmente atualizado. Vamos verificar o estado das atualizações na VM de teste depois do build. O `WindowsRestart` foi incluído porque algumas atualizações exigem reinicialização.
{: .prompt-info }

Conteúdo:

```json
{
  "type": "Microsoft.VirtualMachineImages/imageTemplates",
  "location": "westus2",
  "identity": {
    "type": "UserAssigned",
    "userAssignedIdentities": {
      "<IDENTITY_ID>": {}
    }
  },
  "properties": {
    "buildTimeoutInMinutes": 180,
    "source": {
      "type": "PlatformImage",
      "publisher": "MicrosoftWindowsServer",
      "offer": "WindowsServer",
      "sku": "2022-datacenter-azure-edition",
      "version": "latest"
    },
    "customize": [
      {
        "type": "PowerShell",
        "name": "CreateBaseFolders",
        "inline": [
          "New-Item -Path 'C:\\Temp' -ItemType Directory -Force",
          "New-Item -Path 'C:\\BuildInfo' -ItemType Directory -Force",
          "Set-Content -Path 'C:\\BuildInfo\\image-info.txt' -Value 'Imagem base Windows Server 2022 criada via Azure VM Image Builder'"
        ]
      },
      {
        "type": "PowerShell",
        "name": "InstallBasicWindowsFeatures",
        "inline": [
          "Install-WindowsFeature -Name Web-Server -IncludeManagementTools",
          "Set-TimeZone -Id 'E. South America Standard Time'"
        ]
      },
      {
        "type": "WindowsUpdate",
        "name": "InstallWindowsUpdates",
        "searchCriteria": "IsInstalled=0",
        "filters": [
          "exclude:$_.Title -like '*Preview*'",
          "include:$true"
        ],
        "updateLimit": 20
      },
      {
        "type": "WindowsRestart",
        "name": "RestartAfterUpdates",
        "restartTimeout": "30m"
      }
    ],
    "distribute": [
      {
        "type": "SharedImage",
        "galleryImageId": "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-winsrv2022",
        "runOutputName": "runoutput-winsrv2022",
        "artifactTags": {
          "source": "azure-image-builder",
          "os": "windows-server-2022",
          "environment": "lab"
        },
        "replicationRegions": [
          "westus2"
        ],
        "excludeFromLatest": false
      }
    ],
    "vmProfile": {
      "vmSize": "Standard_D2ds_v5",
      "osDiskSizeGB": 127,
      "vnetConfig": {
        "subnetId": "<BUILD_SUBNET_ID>",
        "containerInstanceSubnetId": "<ACI_SUBNET_ID>"
      }
    }
  }
}
```

Agora substitua os parâmetros:

```bash
sed -i "s|<IDENTITY_ID>|$IDENTITY_ID|g" aib-winsrv2022-template.json
sed -i "s|<SUBSCRIPTION_ID>|$SUBSCRIPTION_ID|g" aib-winsrv2022-template.json
sed -i "s|<BUILD_SUBNET_ID>|$BUILD_SUBNET_ID|g" aib-winsrv2022-template.json
sed -i "s|<ACI_SUBNET_ID>|$ACI_SUBNET_ID|g" aib-winsrv2022-template.json
python3 -m json.tool aib-winsrv2022-template.json > /dev/null && echo "JSON com sintaxe válida"
```

Crie o Image Template (esse comando faz uma alteração no Azure):

```bash
az resource create \
  --resource-group rg-aib-lab-wus2-001 \
  --name aib-winsrv2022 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --api-version 2024-02-01 \
  --properties @aib-winsrv2022-template.json \
  --is-full-object
```



Com o Image Template criado e o estado de provisionamento validado, podemos iniciar o build:

```bash
az resource invoke-action \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-winsrv2022 \
  --api-version 2024-02-01 \
  --action Run
```

---


<!-- PRINT 027 PENDENTE: Windows Server 2022 — Image Template criado e execução iniciada. -->

## Passo 11 - Acompanhar o build da imagem Windows Server 2022

Durante o build, acesse:

1. Resource Group `rg-aib-lab-wus2-001`;
2. Procure pelo recurso `aib-winsrv2022`;
3. Acesse o template;
4. Valide o status da última execução.

Também é possível acompanhar pelo Cloud Shell:

```bash
az resource show \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-winsrv2022 \
  --query properties.lastRunStatus
```

A estrutura da resposta pode ser parecida com a abaixo. **É apenas um exemplo do formato**, não é o resultado de um build executado neste laboratório:

```json
{
  "runState": "Succeeded",
  "runSubState": "Completed",
  "message": ""
}
```





---

## Passo 12 - Validar a versão criada na Azure Compute Gallery

Depois que o build terminar com sucesso, acesse:

1. **Azure Compute Gallery**;
2. Galeria `gal_aib_lab_wus2_001`;
3. Image definition `imgdef-winsrv2022`;
4. Clique em **Versions**.

Se o build for concluído e a distribuição funcionar, aparecerá uma versão nessa Image Definition. Precisamos registrar o identificador real da versão e verificar o estado de provisionamento.



---


<!-- PRINT 028 PENDENTE: Windows Server 2022 — lastRunStatus e versão na Compute Gallery. -->

## Passo 13 - Criar o template da imagem Windows Server 2025

Agora vamos repetir o processo para Windows Server 2025.

O processo é o mesmo do Windows Server 2022. Mudam a SKU do Marketplace, o destino na galeria e os identificadores do template.

No Cloud Shell Bash, abra um arquivo com o editor:

```bash
nano aib-winsrv2025-template.json
```

Cole o JSON abaixo. No `nano`, salve com **Ctrl+O**, confirme com **Enter** e saia com **Ctrl+X**.

Conteúdo:

```json
{
  "type": "Microsoft.VirtualMachineImages/imageTemplates",
  "location": "westus2",
  "identity": {
    "type": "UserAssigned",
    "userAssignedIdentities": {
      "<IDENTITY_ID>": {}
    }
  },
  "properties": {
    "buildTimeoutInMinutes": 180,
    "source": {
      "type": "PlatformImage",
      "publisher": "MicrosoftWindowsServer",
      "offer": "WindowsServer",
      "sku": "2025-datacenter-azure-edition",
      "version": "latest"
    },
    "customize": [
      {
        "type": "PowerShell",
        "name": "CreateBaseFolders",
        "inline": [
          "New-Item -Path 'C:\\Temp' -ItemType Directory -Force",
          "New-Item -Path 'C:\\BuildInfo' -ItemType Directory -Force",
          "Set-Content -Path 'C:\\BuildInfo\\image-info.txt' -Value 'Imagem base Windows Server 2025 criada via Azure VM Image Builder'"
        ]
      },
      {
        "type": "PowerShell",
        "name": "InstallBasicWindowsFeatures",
        "inline": [
          "Install-WindowsFeature -Name Web-Server -IncludeManagementTools",
          "Set-TimeZone -Id 'E. South America Standard Time'"
        ]
      },
      {
        "type": "WindowsUpdate",
        "name": "InstallWindowsUpdates",
        "searchCriteria": "IsInstalled=0",
        "filters": [
          "exclude:$_.Title -like '*Preview*'",
          "include:$true"
        ],
        "updateLimit": 20
      },
      {
        "type": "WindowsRestart",
        "name": "RestartAfterUpdates",
        "restartTimeout": "30m"
      }
    ],
    "distribute": [
      {
        "type": "SharedImage",
        "galleryImageId": "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-winsrv2025",
        "runOutputName": "runoutput-winsrv2025",
        "artifactTags": {
          "source": "azure-image-builder",
          "os": "windows-server-2025",
          "environment": "lab"
        },
        "replicationRegions": [
          "westus2"
        ],
        "excludeFromLatest": false
      }
    ],
    "vmProfile": {
      "vmSize": "Standard_D2ds_v5",
      "osDiskSizeGB": 127,
      "vnetConfig": {
        "subnetId": "<BUILD_SUBNET_ID>",
        "containerInstanceSubnetId": "<ACI_SUBNET_ID>"
      }
    }
  }
}
```

Substitua os parâmetros:

```bash
sed -i "s|<IDENTITY_ID>|$IDENTITY_ID|g" aib-winsrv2025-template.json
sed -i "s|<SUBSCRIPTION_ID>|$SUBSCRIPTION_ID|g" aib-winsrv2025-template.json
sed -i "s|<BUILD_SUBNET_ID>|$BUILD_SUBNET_ID|g" aib-winsrv2025-template.json
sed -i "s|<ACI_SUBNET_ID>|$ACI_SUBNET_ID|g" aib-winsrv2025-template.json
python3 -m json.tool aib-winsrv2025-template.json > /dev/null && echo "JSON com sintaxe válida"
```

Crie o template:

```bash
az resource create \
  --resource-group rg-aib-lab-wus2-001 \
  --name aib-winsrv2025 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --api-version 2024-02-01 \
  --properties @aib-winsrv2025-template.json \
  --is-full-object
```

Execute o build:

```bash
az resource invoke-action \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-winsrv2025 \
  --api-version 2024-02-01 \
  --action Run
```



---


<!-- PRINT 029 PENDENTE: Windows Server 2025 — Image Template, build e resultado. -->

## Passo 14 - Criar o template da imagem Ubuntu 24.04

> A execução de `apt-get upgrade` pode atualizar pacotes que exigem uma nova inicialização. Por isso, os testes de boot, do Azure Linux Agent e dos pacotes serão feitos nas VMs criadas a partir das imagens, não apenas pela saída dos customizers.
{: .prompt-info }

No Ubuntu, utilizaremos o customizer `Shell` para atualizar pacotes, instalar ferramentas e gravar um arquivo de identificação da imagem.

No Cloud Shell Bash, abra um arquivo com o editor:

```bash
nano aib-ubuntu2404-template.json
```

Cole o JSON abaixo. No `nano`, salve com **Ctrl+O**, confirme com **Enter** e saia com **Ctrl+X**.

Conteúdo:

```json
{
  "type": "Microsoft.VirtualMachineImages/imageTemplates",
  "location": "westus2",
  "identity": {
    "type": "UserAssigned",
    "userAssignedIdentities": {
      "<IDENTITY_ID>": {}
    }
  },
  "properties": {
    "buildTimeoutInMinutes": 120,
    "source": {
      "type": "PlatformImage",
      "publisher": "Canonical",
      "offer": "ubuntu-24_04-lts",
      "sku": "server",
      "version": "latest"
    },
    "customize": [
      {
        "type": "Shell",
        "name": "UpdatePackages",
        "inline": [
          "sudo apt-get update -y",
          "sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y"
        ]
      },
      {
        "type": "Shell",
        "name": "InstallBasicPackages",
        "inline": [
          "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl wget vim net-tools htop unzip ca-certificates gnupg lsb-release"
        ]
      },
      {
        "type": "Shell",
        "name": "ConfigureTimezone",
        "inline": [
          "sudo timedatectl set-timezone America/Sao_Paulo"
        ]
      },
      {
        "type": "Shell",
        "name": "CreateBuildInfo",
        "inline": [
          "sudo mkdir -p /opt/buildinfo",
          "echo 'Imagem base Ubuntu 24.04 criada via Azure VM Image Builder' | sudo tee /opt/buildinfo/image-info.txt",
          "date | sudo tee -a /opt/buildinfo/image-info.txt"
        ]
      },
      {
        "type": "Shell",
        "name": "InspectAzureLinuxAgent",
        "inline": [
          "systemctl status walinuxagent --no-pager || true"
        ]
      },
      {
        "type": "Shell",
        "name": "CleanUp",
        "inline": [
          "sudo apt-get autoremove -y",
          "sudo apt-get clean",
          "sudo rm -rf /var/lib/apt/lists/*"
        ]
      }
    ],
    "distribute": [
      {
        "type": "SharedImage",
        "galleryImageId": "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-ubuntu2404",
        "runOutputName": "runoutput-ubuntu2404",
        "artifactTags": {
          "source": "azure-image-builder",
          "os": "ubuntu-24.04",
          "environment": "lab"
        },
        "replicationRegions": [
          "westus2"
        ],
        "excludeFromLatest": false
      }
    ],
    "vmProfile": {
      "vmSize": "Standard_D2ds_v5",
      "osDiskSizeGB": 64,
      "vnetConfig": {
        "subnetId": "<BUILD_SUBNET_ID>",
        "containerInstanceSubnetId": "<ACI_SUBNET_ID>"
      }
    }
  }
}
```

Substitua os parâmetros:

```bash
sed -i "s|<IDENTITY_ID>|$IDENTITY_ID|g" aib-ubuntu2404-template.json
sed -i "s|<SUBSCRIPTION_ID>|$SUBSCRIPTION_ID|g" aib-ubuntu2404-template.json
sed -i "s|<BUILD_SUBNET_ID>|$BUILD_SUBNET_ID|g" aib-ubuntu2404-template.json
sed -i "s|<ACI_SUBNET_ID>|$ACI_SUBNET_ID|g" aib-ubuntu2404-template.json
python3 -m json.tool aib-ubuntu2404-template.json > /dev/null && echo "JSON com sintaxe válida"
```

Crie o template:

```bash
az resource create \
  --resource-group rg-aib-lab-wus2-001 \
  --name aib-ubuntu2404 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --api-version 2024-02-01 \
  --properties @aib-ubuntu2404-template.json \
  --is-full-object
```

Execute o build:

```bash
az resource invoke-action \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-ubuntu2404 \
  --api-version 2024-02-01 \
  --action Run
```



---


<!-- PRINT 030 PENDENTE: Ubuntu 24.04 — Image Template, build e resultado. -->

## Passo 15 - Criar o template da imagem Debian 13

Vamos preparar também o Debian 13. Antes do build, confirme a SKU disponível no Marketplace. A imagem ser criada com sucesso não significa que o Azure Update Manager dará suporte a esse sistema operacional.

No Cloud Shell Bash, abra um arquivo com o editor:

```bash
nano aib-debian13-template.json
```

Cole o JSON abaixo. No `nano`, salve com **Ctrl+O**, confirme com **Enter** e saia com **Ctrl+X**.

Conteúdo:

```json
{
  "type": "Microsoft.VirtualMachineImages/imageTemplates",
  "location": "westus2",
  "identity": {
    "type": "UserAssigned",
    "userAssignedIdentities": {
      "<IDENTITY_ID>": {}
    }
  },
  "properties": {
    "buildTimeoutInMinutes": 120,
    "source": {
      "type": "PlatformImage",
      "publisher": "Debian",
      "offer": "debian-13",
      "sku": "13-gen2",
      "version": "latest"
    },
    "customize": [
      {
        "type": "Shell",
        "name": "UpdatePackages",
        "inline": [
          "sudo apt-get update -y",
          "sudo DEBIAN_FRONTEND=noninteractive apt-get upgrade -y"
        ]
      },
      {
        "type": "Shell",
        "name": "InstallBasicPackages",
        "inline": [
          "sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl wget vim net-tools htop unzip ca-certificates gnupg lsb-release"
        ]
      },
      {
        "type": "Shell",
        "name": "ConfigureTimezone",
        "inline": [
          "sudo timedatectl set-timezone America/Sao_Paulo"
        ]
      },
      {
        "type": "Shell",
        "name": "CreateBuildInfo",
        "inline": [
          "sudo mkdir -p /opt/buildinfo",
          "echo 'Imagem base Debian 13 criada via Azure VM Image Builder' | sudo tee /opt/buildinfo/image-info.txt",
          "date | sudo tee -a /opt/buildinfo/image-info.txt"
        ]
      },
      {
        "type": "Shell",
        "name": "InspectAzureLinuxAgent",
        "inline": [
          "systemctl status walinuxagent --no-pager || true"
        ]
      },
      {
        "type": "Shell",
        "name": "CleanUp",
        "inline": [
          "sudo apt-get autoremove -y",
          "sudo apt-get clean",
          "sudo rm -rf /var/lib/apt/lists/*"
        ]
      }
    ],
    "distribute": [
      {
        "type": "SharedImage",
        "galleryImageId": "/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-debian13",
        "runOutputName": "runoutput-debian13",
        "artifactTags": {
          "source": "azure-image-builder",
          "os": "debian-13",
          "environment": "lab"
        },
        "replicationRegions": [
          "westus2"
        ],
        "excludeFromLatest": false
      }
    ],
    "vmProfile": {
      "vmSize": "Standard_D2ds_v5",
      "osDiskSizeGB": 64,
      "vnetConfig": {
        "subnetId": "<BUILD_SUBNET_ID>",
        "containerInstanceSubnetId": "<ACI_SUBNET_ID>"
      }
    }
  }
}
```

Substitua os parâmetros:

```bash
sed -i "s|<IDENTITY_ID>|$IDENTITY_ID|g" aib-debian13-template.json
sed -i "s|<SUBSCRIPTION_ID>|$SUBSCRIPTION_ID|g" aib-debian13-template.json
sed -i "s|<BUILD_SUBNET_ID>|$BUILD_SUBNET_ID|g" aib-debian13-template.json
sed -i "s|<ACI_SUBNET_ID>|$ACI_SUBNET_ID|g" aib-debian13-template.json
python3 -m json.tool aib-debian13-template.json > /dev/null && echo "JSON com sintaxe válida"
```

Crie o template:

```bash
az resource create \
  --resource-group rg-aib-lab-wus2-001 \
  --name aib-debian13 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --api-version 2024-02-01 \
  --properties @aib-debian13-template.json \
  --is-full-object
```

Execute o build:

```bash
az resource invoke-action \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-debian13 \
  --api-version 2024-02-01 \
  --action Run
```



---


<!-- PRINT 031 PENDENTE: Debian 13 — Image Template, build e resultado. -->

## Passo 16 - Validar todas as versões na Azure Compute Gallery

<!-- PRINT 032 PENDENTE: Azure Compute Gallery — Versions das quatro definições e estados de publicação. -->

Depois de executar os builds, vamos conferir se as versões foram publicadas na galeria:

1. **Azure Compute Galleries**;
2. `gal_aib_lab_wus2_001`;
3. Valide cada Image Definition:

   * `imgdef-winsrv2022`;
   * `imgdef-winsrv2025`;
   * `imgdef-ubuntu2404`;
   * `imgdef-debian13`;
4. Em cada uma, acesse **Versions**.

A definição da imagem não é suficiente. Precisamos confirmar que existe uma versão publicada para cada sistema operacional e verificar seu estado.



---

## Passo 17 - Criar uma VM a partir da imagem customizada

<!-- PRINT 033-036 PENDENTE: Para cada VM, registrar a imagem/versão de origem, estado de provisionamento e comandos de validação dentro do SO. -->

Depois de publicar cada versão, vamos criar uma VM de teste. Assim conseguimos conferir se o sistema inicia e se as customizações foram aplicadas.

As VMs de teste utilizarão a `snet-aib-test-wus2-001`, associada ao NAT Gateway. Antes de criar a VM, confira se a versão já está disponível na Compute Gallery.

> Para esses testes, não vamos criar IP público nem abrir regras de entrada para SSH ou RDP. Utilize o **Run command** do Portal para os comandos de validação ou um Azure Bastion existente. 
{: .prompt-warning }

Antes de criar as VMs Windows, defina uma senha forte no Cloud Shell sem deixá-la escrita no comando ou no histórico:

```bash
read -r -s -p "Senha para as VMs Windows do laboratório: " VM_ADMIN_PASSWORD
echo
```

A variável de senha vale para a sessão atual do Cloud Shell. Para Linux, usaremos chave SSH. Nos testes sem IP público, o Run command pode ser suficiente para comprovar as configurações.

Os comandos abaixo criam **VMs sem IP público**. Para validar o resultado, podemos utilizar **Run command** no Portal Azure ou Azure Bastion, se estiver configurado.

> O comando `az vm create` abaixo utilizará a versão `latest` da definição escolhida. Confirme antes se há uma versão válida na Compute Gallery; se quiser reproduzir um build específico, substitua `latest` pela versão exata publicada.

### Criando uma VM Windows Server 2022

```bash
az vm create \
  --resource-group rg-aib-lab-wus2-001 \
  --name vm-test-winsrv2022-aib-001 \
  --location westus2 \
  --image "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-winsrv2022/versions/latest" \
  --admin-username azureuser \
  --admin-password "$VM_ADMIN_PASSWORD" \
  --vnet-name vnet-aib-lab-wus2-001 \
  --subnet snet-aib-test-wus2-001 \
  --public-ip-address "" \
  --nsg-rule NONE \
  --size Standard_D2s_v5 \
  --security-type TrustedLaunch
```

> A senha é informada na sessão atual do Cloud Shell, e não escrita diretamente no comando. Ao terminar a criação das VMs Windows, remova a variável com `unset VM_ADMIN_PASSWORD`. 
{: .prompt-warning }

Depois que a VM for criada, execute os comandos abaixo pelo **Run command** ou por uma conexão administrativa privada:

```powershell
Get-Content C:\BuildInfo\image-info.txt
Get-WindowsFeature Web-Server
Get-TimeZone
```



---

### Criando uma VM Windows Server 2025

```bash
az vm create \
  --resource-group rg-aib-lab-wus2-001 \
  --name vm-test-winsrv2025-aib-001 \
  --location westus2 \
  --image "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-winsrv2025/versions/latest" \
  --admin-username azureuser \
  --admin-password "$VM_ADMIN_PASSWORD" \
  --vnet-name vnet-aib-lab-wus2-001 \
  --subnet snet-aib-test-wus2-001 \
  --public-ip-address "" \
  --nsg-rule NONE \
  --size Standard_D2s_v5 \
  --security-type TrustedLaunch
```

Na VM Windows Server 2025, valide as mesmas customizações:

```powershell
Get-Content C:\BuildInfo\image-info.txt
Get-WindowsFeature Web-Server
Get-TimeZone
```

---

### Criando uma VM Ubuntu 24.04

```bash
az vm create \
  --resource-group rg-aib-lab-wus2-001 \
  --name vm-test-ubuntu2404-aib-001 \
  --location westus2 \
  --image "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-ubuntu2404/versions/latest" \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name vnet-aib-lab-wus2-001 \
  --subnet snet-aib-test-wus2-001 \
  --public-ip-address "" \
  --nsg-rule NONE \
  --size Standard_D2s_v5 \
  --security-type TrustedLaunch
```

Valide:

```bash
cat /opt/buildinfo/image-info.txt
timedatectl
which curl
which wget
which vim
systemctl status walinuxagent --no-pager
```



---

### Criando uma VM Debian 13

```bash
az vm create \
  --resource-group rg-aib-lab-wus2-001 \
  --name vm-test-debian13-aib-001 \
  --location westus2 \
  --image "/subscriptions/$SUBSCRIPTION_ID/resourceGroups/rg-aib-lab-wus2-001/providers/Microsoft.Compute/galleries/gal_aib_lab_wus2_001/images/imgdef-debian13/versions/latest" \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name vnet-aib-lab-wus2-001 \
  --subnet snet-aib-test-wus2-001 \
  --public-ip-address "" \
  --nsg-rule NONE \
  --size Standard_D2s_v5 \
  --security-type TrustedLaunch
```

Valide:

```bash
cat /opt/buildinfo/image-info.txt
timedatectl
which curl
which wget
which vim
systemctl status walinuxagent --no-pager
```



---

## O que poderíamos adicionar em um cenário corporativo?

Até aqui os templates têm poucas customizações. Isso foi proposital: fica mais fácil verificar o resultado e entender por que um build falhou.

No Windows, estamos instalando o IIS, ajustando o fuso horário e gravando um arquivo em `C:\BuildInfo`. No Linux, os testes envolvem atualização de pacotes, ferramentas básicas e `/opt/buildinfo/image-info.txt`.

Em um ambiente corporativo, poderíamos acrescentar scripts de configuração, agentes de monitoramento e segurança ou ajustes específicos da aplicação. Eu prefiro começar com uma imagem base que funcione e acrescentar esses componentes depois, testando uma alteração por vez.

> Não coloque instaladores, segredos ou agentes de produção no template só para demonstrar um recurso. Primeiro valide a imagem com os componentes básicos.
{: .prompt-warning }

---

## Boas práticas para usar Azure Image Builder

Separei os cuidados que quero conferir antes de utilizar uma imagem em outras VMs:

### 1. Não misture tudo em uma única imagem

Uma VM de aplicação não precisa receber todos os componentes de uma VM de banco de dados. Mantenha imagens base separadas por sistema operacional e crie variações somente quando existir uma necessidade real. Isso reduz o tempo do build e facilita a manutenção.

### 2. Versione as imagens

Uma convenção simples é utilizar versões como `1.0.0`, `1.0.1` ou `1.1.0`. Os números abaixo são **exemplos de versionamento**, não versões que já foram publicadas neste laboratório.

Como podemos organizar:

| Versão  | Significado              |
| ------- | ------------------------ |
| `1.0.0` | Primeira imagem base     |
| `1.0.1` | Correção pequena         |
| `1.1.0` | Novos pacotes ou ajustes |
| `2.0.0` | Mudança maior na imagem  |

### 3. Teste antes de liberar

O status `Succeeded` do build não garante que a VM vai funcionar como esperamos. Depois de publicar a versão, crie uma VM de teste e confira o boot, o agente do Azure, a rede e as alterações feitas pelo template. No Windows, validaremos o IIS e o fuso horário. No Linux, o arquivo em `/opt/buildinfo` e os pacotes instalados.

Se um desses testes falhar, registre o erro antes de tentar outro build.

### 4. Cuidado com secrets

Não grave senhas, tokens ou chaves de API nos templates nem na imagem. Lembre-se de que os comandos inline ficam visíveis na definição do Image Builder.

Se precisar utilizar um segredo durante o build, avalie Azure Key Vault e autenticação com Managed Identity. Não coloque credenciais nos scripts inline.

### 5. Documente cada imagem

Registre os dados reais de cada build, por exemplo:

```text
Imagem: imgdef-ubuntu2404
Versão publicada: <VERSAO_GERADA>
Data de execução: <DATA_DO_BUILD>
Origem: Canonical:ubuntu-24_04-lts:server:<VERSAO_UTILIZADA>
Customizações verificadas: <RESULTADOS_DOS_TESTES>
```

O importante é conseguir relacionar a versão publicada ao template e aos testes que foram feitos.

### 6. Cuidado com Azure Policy

Antes do primeiro build, confira se as Azure Policies permitem os recursos temporários que o serviço precisa criar. No nosso cenário isso inclui VM, discos, interfaces de rede, Storage Account e ACI. Verifique também se a região e o tamanho da VM de build estão liberados.

Se houver uma falha, use o **Activity Log** e a mensagem do serviço para identificar qual recurso foi bloqueado.

### 7. Não apague o Resource Group temporário manualmente

O Resource Group de staging pode guardar logs importantes. Antes de apagar qualquer coisa, confira o status do template e salve os arquivos de diagnóstico. Depois remova o Image Template; não exclua o staging manualmente.

---

## Erros comuns

### Erro de permissão na galeria

Se a publicação na galeria falhar, confira primeiro a role atribuída à Managed Identity e o escopo dessa atribuição.

Confirme o principal da Managed Identity e consulte suas atribuições:

```bash
RG="rg-aib-lab-wus2-001"
PID=$(az identity show -g "$RG" -n id-aib-lab-wus2-001 --query principalId -o tsv)
az role assignment list --assignee-object-id "$PID" --all --include-inherited --fill-principal-name false --query "[].{Role:roleDefinitionName,Scope:scope}" -o table
```

Se a lista estiver vazia, ainda precisamos atribuir a role à identidade. A existência da Custom Role no Management Group não é suficiente.

---

### Erro de subnet

Nesse caso, confira se a identidade tem permissão para ingressar na subnet. A ação necessária é:

```text
Microsoft.Network/virtualNetworks/subnets/join/action
```

---

### Erro de imagem não encontrada

A primeira verificação é confirmar se o publisher, a oferta e a SKU realmente existem na região. Para Debian 13, consulte:

```bash
az vm image list-skus --location westus2 --publisher Debian --offer debian-13 -o table
```

Não presuma que a imagem está disponível só porque a Image Definition foi criada. São recursos diferentes.

---

### Erro por Azure Policy

Se existir uma política bloqueando recursos na assinatura, o Image Builder pode falhar antes mesmo de executar as customizações. Consulte o **Activity Log** e o resultado da implantação para identificar a política e o recurso afetado. Não altere uma política sem entender o impacto.

---

### Build que trava baixando pacotes ou atualizações

Se o build ficar parado na atualização de pacotes, confira a saída da subnet. A VM precisa alcançar os repositórios e os endpoints utilizados durante o processo.

Comece conferindo a associação da subnet de build ao NAT Gateway:

```bash
az network vnet subnet show \
  --resource-group rg-aib-lab-wus2-001 \
  --vnet-name vnet-aib-lab-wus2-001 \
  --name snet-aib-build-wus2-001 \
  --query "{PrivateSubnet:defaultOutboundAccess, NatGateway:natGateway.id}"
```

---

### Erro de delegation na subnet do ACI

Se o ACI não for provisionado, confira a delegação da subnet e as regras de conectividade. Para o modelo com duas subnets próprias, a Microsoft documenta saída do ACI para a internet nas portas **443 e 445** e comunicação do ACI com a VM de build nas portas **22 (Linux)** ou **5986 (Windows)**. As regras de rede não podem bloquear esses fluxos.

```bash
az network vnet subnet show \
  --resource-group rg-aib-lab-wus2-001 \
  --vnet-name vnet-aib-lab-wus2-001 \
  --name snet-aib-aci-wus2-001 \
  --query delegations
```

A delegação deve apontar para `Microsoft.ContainerInstance/containerGroups`. Se ela estiver correta, investigue o NSG, as rotas e os logs do staging Resource Group antes de alterar a infraestrutura.

---

## Checklist final

Este checklist é para a execução completa. As etapas que ainda não foram testadas continuarão desmarcadas até termos os respectivos resultados e prints:

* [ ] Resource Group criado;
* [ ] Providers registrados;
* [ ] VNet criada;
* [ ] Subnet de build criada;
* [ ] Subnet de ACI criada e delegada;
* [ ] Subnet de teste criada;
* [ ] Managed Identity criada;
* [ ] Azure Compute Gallery criada;
* [ ] Image Definitions criadas;
* [ ] Role customizada criada no Management Group;
* [ ] Role atribuída à Managed Identity no Resource Group;
* [ ] Template Windows Server 2022 criado;
* [ ] Build Windows Server 2022 concluído;
* [ ] Template Windows Server 2025 criado;
* [ ] Build Windows Server 2025 concluído;
* [ ] Template Ubuntu 24.04 criado;
* [ ] Build Ubuntu 24.04 concluído;
* [ ] Template Debian 13 criado;
* [ ] Build Debian 13 concluído;
* [ ] Versões publicadas na Azure Compute Gallery;
* [ ] VMs de teste criadas para os quatro sistemas operacionais;
* [ ] Customizações validadas;
* [ ] Evidências coletadas;
* [ ] Recursos temporários revisados.

---

## Limpeza do ambiente

**Esta etapa é opcional e destrutiva.** Antes de limpar, salve os logs e confira se você realmente não precisa mais das versões publicadas na galeria. Comece removendo os Image Templates:

```bash
az resource delete \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-winsrv2022
```

```bash
az resource delete \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-winsrv2025
```

```bash
az resource delete \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-ubuntu2404
```

```bash
az resource delete \
  --resource-group rg-aib-lab-wus2-001 \
  --resource-type Microsoft.VirtualMachineImages/imageTemplates \
  --name aib-debian13
```

Antes de remover o Resource Group inteiro, consulte os recursos que ainda estão nele:

```bash
az resource list -g rg-aib-lab-wus2-001 --query "[].{Name:name,Type:type}" -o table
```

Só execute o comando abaixo se tiver certeza de que todos os recursos desse Resource Group podem ser excluídos. Isso inclui a Compute Gallery, as versões de imagem, a rede e a Managed Identity.

```bash
az group delete \
  --name rg-aib-lab-wus2-001 \
  --yes \
  --no-wait
```

> **Atenção:** `az group delete` remove todos os recursos do Resource Group indicado e não é uma limpeza seletiva. Não execute esse comando durante a coleta dos prints ou enquanto precisar das imagens. 
{: .prompt-danger }

---

## Artigos

| Nome | Link |
| :---: | :---: |
| Arquivos deste laboratório | <https://github.com/lfrleite/Ruiz-Online/tree/main/Azure%20Image%20Builder> |
| Azure VM Image Builder overview | <https://learn.microsoft.com/en-us/azure/virtual-machines/image-builder-overview> |
| Create a Windows VM image by using Azure VM Image Builder | <https://learn.microsoft.com/en-us/azure/virtual-machines/windows/image-builder> |
| Create a Linux image and distribute it to Azure Compute Gallery | <https://learn.microsoft.com/en-us/azure/virtual-machines/linux/image-builder> |
| Configure Azure VM Image Builder permissions | <https://learn.microsoft.com/en-us/azure/virtual-machines/linux/image-builder-permissions-cli> |
| Azure VM Image Builder networking options | <https://learn.microsoft.com/en-us/azure/virtual-machines/linux/image-builder-networking> |
| Isolated Image Builds for Azure VM Image Builder | <https://learn.microsoft.com/en-us/azure/virtual-machines/security-isolated-image-builds-image-builder> |
| Azure Compute Gallery overview | <https://learn.microsoft.com/en-us/azure/virtual-machines/shared-image-galleries> |
| Default outbound access in Azure | <https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access> |
| Create or update Azure custom roles using the Azure portal | <https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles-portal> |
| Cloud Adoption Framework - Naming convention | <https://learn.microsoft.com/pt-br/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming> |
| Ubuntu images on Azure | <https://documentation.ubuntu.com/azure/azure-how-to/instances/find-ubuntu-images/> |
| Debian on Microsoft Azure | <https://wiki.debian.org/Cloud/MicrosoftAzure> |

---

## The End!

É isso aí, pessoALL! Chegamos ao final das configurações que já conseguimos validar no laboratório.

A VNet, o NAT Gateway, a Managed Identity e as quatro Image Definitions estão criados. Ainda faltam os Image Templates, os builds, as versões publicadas e os testes nas VMs.

Vou acrescentar essas etapas com os comandos que funcionaram e os prints das execuções. Também disponibilizarei os arquivos JSON validados no repositório para facilitar a reprodução.

Se você estiver acompanhando o laboratório, confira principalmente o RBAC da Managed Identity antes de iniciar o primeiro build. É justamente a etapa que estamos revisando agora.

Obrigado por acompanhar mais um artigo. Nos vemos na próxima!
