---
#layout: post
title: "Atualizando o Windows Server em uma VM do Azure sem surpresas"
date: 2026-03-16 12:00:00 -03:00
categories: [Azure]
tags: [azure, windows-server, upgrade, in-place-upgrade, virtual-machine]
slug: 'upgrade-in-place-windows-server-azure-vm'
image:
  path: assets/img/005/001-windows-server-upgrade-azure.png
---

Fala pessoALL! Estava um pouco sumido né? Mas agora estamos com a nossa programação normal de volta!

Quando falamos de atualização de um Windows Server de uma VM do Azure, muita gente ainda pensa que o único caminho é criar uma nova máquina, migrar tudo manualmente e depois descomissionar a antiga.

Imagine aquele ambiente onde você já tem uma VM pronta, com aplicação instalada, integrações funcionando, acessos configurados, ajustes finos feitos ao longo do tempo e uma janela de manutenção relativamente curta. Nesses casos, recriar tudo do zero pode gerar muito retrabalho. É justamente aqui que o **upgrade in-place** pode fazer bastante sentido.

Hoje a Microsoft já possui um processo suportado para realizar **upgrade in-place em VMs Windows Server no Azure**, permitindo elevar a versão do sistema operacional sem necessariamente reconstruir toda a máquina do zero.

**Neste artigo, vamos realizar um *upgrade in-place de Windows Server em uma VM do Azure*, entendendo os pré-requisitos, tomando todos os cuidados necessários, criando uma mídia temporária para o upgrade e a execução do processo de forma organizada, prática e suportada.**

---

## Quando esse método faz sentido?

Antes de sair clicando em tudo, precisamos alinhar as expectativa. O upgrade in-place costuma fazer bastante sentido quando você tem:

- Uma VM já em produção com aplicações configuradas;
- Integrações que dariam trabalho para recriar;
- Necessidade de reduzir tempo de rebuild e atualizar o sistema operacional mantendo a estrutura atual;

---

### Pre-requisitos

- Possuir as permissões RBAC necessárias para as operações, preferencialmente no escopo de menor privilégio;
- Validar previamente a matriz de upgrade da versão atual para a versão de destino - [Versões](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows-in-place-upgrade#prerequisites);
- Garantir espaço livre suficiente para o upgrade; os 32 GB são um mínimo de instalação, não uma garantia de espaço para a atualização;
- Validar a edição, o idioma da mídia (en-US) e o licenciamento por volume/ativação KMS quando aplicável;
- Somente **Managed Disks** é aceito, outro tipo não é suportado;
- Criar snapshots do disco do sistema operacional e dos discos de dados, além de garantir backup consistente e plano de rollback;
- Avaliar a orientação da Microsoft sobre antivírus, antispyware e firewall; em ambiente corporativo, qualquer desabilitação temporária precisa ser aprovada e revertida posteriormente.

> A Microsoft também recomenda a execução da ferramenta de assessment antes do processo para validar compatibilidade e possíveis impedimentos.
{: .prompt-info }

---

## Mão na massa!

#### Passo 1

A primeira tarefa é confirmar se a sua origem e o seu destino fazem parte de um caminho de upgrade suportado.

Na prática, não é porque a VM está no Azure que qualquer salto de versão será permitido. O ideal é sempre consultar a matriz oficial antes de começar, principalmente se você estiver trabalhando com versões mais antigas ou planejando um salto maior.

Hoje, para cenários não clusterizados, o Windows Server 2025 aceita upgrade direto a partir do **Windows Server 2012 R2 e versões posteriores**. Já para outras versões, a recomendação continua sendo validar a matriz oficial antes da execução.

![winserver-upgrade](assets/img/005/002-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

***Opcional***
<br>
A Microsoft sugere que executemos **[Ferramenta de avaliação de atualização do sistema operacional Windows da VM do Azure](https://learn.microsoft.com/pt-br/troubleshoot/azure/virtual-machines/windows/windows-vm-osupgradeassessment-tool)** onde valida se o Sistema Operacional possui compatibilidade com o modelo de upgrade in-place. É uma ferramenta bem simples e de fácil utilização, onde você irá realizar o download da ferramenta diretamente do [repositório oficial no Github](https://github.com/Azure/azure-support-scripts/blob/master/RunCommand/Windows/Windows_OSUpgrade_Assessment_Validation) para a VM que será realizada essa atualização e executá-lo.

Caso ocorra alguma falha, ele retornará uma imagem parecida com essa:
![winserver-upgrade](assets/img/005/003-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> Em ambiente real, esse é o tipo de etapa que evita retrabalho antes mesmo da janela de manutenção começar.
{: .prompt-tip }

---

#### Passo 2

Como todo administrador, você precisa pensar sempre na proteção e restauração em caso de algum problema durante o processo de atualização. Nessa etapa iremos realizar um snapshot do disco para (caso seja necessário) restaurá-lo em seguida.

> Caso você tenha sido designado para realizar um upgrade de mais de **5 / 10 / 50** VMs, nós temos um artigo que lhe auxiliará a realizar esses snapshots de forma automatizada! [Criando Snapshots de VMs no Azure com TAGs](https://blog.ruizsolutions.online/posts/criando-snapshot-de-vms-atraves-de-tags/). 
{: .prompt-info }
<br>
Essa etapa é o que vai te salvar caso o upgrade falhe no meio do processo ou o sistema não volte de forma saudável.

> Upgrade in-place sem snapshot e plano de recuperação é aposta. E ambiente corporativo não combina com aposta. 
{: .prompt-danger }
<br>
1 - No portal do Azure, acesse o Disco da VM em questão em Disks > OS Disk:
![winserver-upgrade](assets/img/005/004-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/005-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

2 - Já no disco, selecione **"Create Snapshot"**, insira um nome fácil de identificar e seguindo as melhores práticas de nomemclatura sugeridas pelo CAF. Mude o tipo de snapshot para FULL e selecione o tipo de storage para Standard HDD (locally-redundant storage):

![winserver-upgrade](assets/img/005/006-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/007-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

E então siga com as demais configurações padrões até que seja gerado um snapshot do disco do Sistema Operacional:

![winserver-upgrade](assets/img/005/008-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

---

#### Passo 3

No Azure, o processo oficial para Windows Server utiliza uma mídia de upgrade em formato de **Managed Disk**, criada a partir de uma imagem especial do Marketplace.

Essa imagem utiliza como base:

- **Publisher:** `MicrosoftWindowsServer`
- **Offer:** `WindowsServerUpgrade`
- **SKU:** varia conforme a versão de destino, como por exemplo `server2025Upgrade`, `server2022Upgrade`, `server2019Upgrade`, `server2016Upgrade` ou `server2012Upgrade`

Mas e se você estiver em um ambiente onde a criação de recursos sem TAGs é bloqueada por uma Azure Policy? Se tentarmos criar o disco primeiro para depois inserir as TAGs, provavelmente nem chegaremos nessa segunda etapa!

Para contemplar esse cenário, vamos utilizar uma versão adaptada do script da Microsoft, que identifica a região e a zona da própria VM, consulta as TAGs do disco de sistema operacional, da VM e do Resource Group e já provisiona o disco de upgrade com as TAGs que configurarmos.

1. Abra o **Cloud Shell** no portal do Azure e selecione PowerShell (Para melhor visualização sugerimos que após o carregamento do Cloud Shell você clique em NOVA SESSÃO, assim ele abrirá uma nova aba para facilitar o manuseio);
2. Ajuste os parâmetros iniciais do script conforme a VM que você irá atualizar;
3. Execute o código abaixo inicialmente com `$execute = $false` para validar as informações antes de criar o disco.

```powershell
& {
    $ErrorActionPreference = "Stop"

    # Source VM
    $subscriptionId = ""
    $resourceGroup = "rg-windows-server"
    $vmName = "vm-windows-server"

    # Upgrade disk
    $sku = "server2025Upgrade"
    $diskName = "$vmName-$sku-Disk"
    $managedDiskSKU = "Standard_LRS"
    $execute = $false

    # Tags
    $inheritTags = @("Environment","CostCenter","Owner","Application","Project","Department")
    $requiredTags = @()
    $customTags = @{}

    $publisher = "MicrosoftWindowsServer"
    $offer = "WindowsServerUpgrade"
    $validSkus = @("server2025Upgrade","server2022Upgrade","server2019Upgrade","server2016Upgrade","server2012Upgrade")

    try {
        if ($sku -notin $validSkus) {
            throw "Invalid upgrade SKU: $sku"
        }

        if ($subscriptionId) {
            Set-AzContext -SubscriptionId $subscriptionId | Out-Null
        }

        $context = Get-AzContext

        if (-not $context.Subscription.Id) {
            throw "No Azure subscription selected."
        }

        $rg = Get-AzResourceGroup -Name $resourceGroup
        $vm = Get-AzVM -ResourceGroupName $resourceGroup -Name $vmName

        if ($vm.StorageProfile.OsDisk.OsType -ne "Windows") {
            throw "The selected VM does not have a Windows OS disk."
        }

        $location = $vm.Location
        $zone = $vm.Zones | Select-Object -First 1
        $osDiskId = $vm.StorageProfile.OsDisk.ManagedDisk.Id

        if (-not $osDiskId -or $vm.StorageProfile.OsDisk.DiffDiskSettings.Option -eq "Local") {
            throw "The VM must have a persistent managed OS disk."
        }

        $osDisk = Get-AzResource -ResourceId $osDiskId
        $tags = @{}
        $tagSources = @{}

        $sources = @(
            @{Name = "OS Disk"; Tags = $osDisk.Tags}
            @{Name = "Virtual Machine"; Tags = $vm.Tags}
            @{Name = "Resource Group"; Tags = $rg.Tags}
        )

        foreach ($source in $sources) {
            foreach ($key in $inheritTags) {
                if (-not $tags.ContainsKey($key) -and $source.Tags) {
                    $value = $source.Tags[$key]
                    if (-not [string]::IsNullOrWhiteSpace([string]$value)) {
                        $tags[$key] = [string]$value
                        $tagSources[$key] = $source.Name
                    }
                }
            }
        }

        foreach ($key in $customTags.Keys) {
            $tags[$key] = [string]$customTags[$key]
            $tagSources[$key] = "Custom"
        }

        Write-Host "=== CONSOLIDATED TAGS ===" -ForegroundColor Cyan

        if ($tags.Count -gt 0) {
            $tags.Keys | Sort-Object | ForEach-Object {
                [PSCustomObject]@{
                    Tag = $_
                    Value = $tags[$_]
                    Source = $tagSources[$_]
                }
            } | Format-Table -AutoSize
        } else {
            Write-Warning "No tags were configured or inherited."
        }

        $missingTags = @($requiredTags | Where-Object {
            [string]::IsNullOrWhiteSpace([string]$tags[$_])
        })

        if ($missingTags.Count -gt 0) {
            throw "Missing required tags: $($missingTags -join ', ')"
        }

        if ($tags.Count -gt 50) {
            throw "The Azure limit of 50 tags per resource was exceeded."
        }

        $existingDisk = Get-AzDisk -ResourceGroupName $resourceGroup | Where-Object {$_.Name -eq $diskName}

        if ($existingDisk) {
            throw "The disk '$diskName' already exists. No changes were made."
        }

        Write-Host "Searching for the latest upgrade image..." -ForegroundColor Cyan

        $latestImage = Get-AzVMImage -PublisherName $publisher -Location $location -Offer $offer -Skus $sku | Sort-Object -Property {[version]$_.Version} -Descending | Select-Object -First 1

        if (-not $latestImage) {
            throw "Upgrade image '$sku' is not available in '$location'."
        }

        $image = Get-AzVMImage -Location $location -PublisherName $publisher -Offer $offer -Skus $sku -Version $latestImage.Version

        $diskParams = @{
            SkuName = $managedDiskSKU
            CreateOption = "FromImage"
            Location = $location
        }

        if ($tags.Count -gt 0) {
            $diskParams["Tag"] = $tags
        }

        if ($zone) {
            $diskParams["Zone"] = [string]$zone
        }

        $diskConfig = New-AzDiskConfig @diskParams
        $diskConfig = Set-AzDiskImageReference -Disk $diskConfig -Id $image.Id -Lun 0

        Write-Host "=== DEPLOYMENT SUMMARY ===" -ForegroundColor Cyan

        [PSCustomObject]@{
            Subscription = $context.Subscription.Name
            SubscriptionId = $context.Subscription.Id
            ResourceGroup = $resourceGroup
            SourceVM = $vmName
            DiskName = $diskName
            DiskSKU = $managedDiskSKU
            Location = $location
            AvailabilityZone = $(if ($zone) {$zone} else {"Regional"})
            ImageSKU = $sku
            ImageVersion = $latestImage.Version
            Tags = $tags.Count
            ExecutionMode = $(if ($execute) {"Deployment"} else {"Simulation"})
        } | Format-List

        if (-not $execute) {
            Write-Host "Simulation completed. No Azure resources were created or modified." -ForegroundColor Yellow
            Write-Host 'Review the configuration and set $execute = $true to deploy.'
            return
        }

        Write-Host "Creating managed disk '$diskName'..." -ForegroundColor Yellow

        $newDisk = New-AzDisk -ResourceGroupName $resourceGroup -DiskName $diskName -Disk $diskConfig
        $newDisk | Select-Object Name,ResourceGroupName,Location,Zones,DiskSizeGB,ProvisioningState,Id | Format-List

        if ($newDisk.ProvisioningState -ne "Succeeded") {
            throw "Verify the disk provisioning state in the Azure portal."
        }

        if ($newDisk.Tags) {
            Write-Host "Applied tags:" -ForegroundColor Cyan
            $newDisk.Tags.GetEnumerator() | Sort-Object Name | Format-Table -AutoSize
        }

        Write-Host "Upgrade disk created. The source VM has not been modified." -ForegroundColor Green
    } catch {
        Write-Host $_.Exception.Message -ForegroundColor Red
        if ($_.ErrorDetails.Message) {
            Write-Host $_.ErrorDetails.Message -ForegroundColor Yellow
        }
        throw
    }
}
```

Vamos entender os parâmetros que precisamos alterar:

| Parâmetro | O que precisamos informar? |
| :--- | :--- |
| `$subscriptionId` | ID da Subscription. Se deixar vazio, será utilizada a Subscription selecionada no Cloud Shell. |
| `$resourceGroup` | Resource Group onde está a VM que será atualizada. |
| `$vmName` | Nome da VM que será atualizada. |
| `$sku` | Versão do Windows Server para a qual iremos realizar o upgrade. |
| `$diskName` | Nome do disco de upgrade. Por padrão, será composto pelo nome da VM e o SKU escolhido. |
| `$execute` | `false` para simular ou `true` para criar o disco. |

**E como ficam as TAGs?**

Na variável `$inheritTags` iremos informar quais TAGs queremos aproveitar dos recursos que já existem. Os nomes que coloquei no script são apenas exemplos, portanto fique à vontade para ajustá-los conforme o padrão do seu ambiente. Caso não queira herdar nenhuma TAG, basta deixar `$inheritTags = @()`.

O script procura primeiro no disco do Sistema Operacional, depois na VM e, por último, no Resource Group. Caso a mesma TAG exista em mais de um recurso, prevalece o primeiro valor não vazio encontrado.

Se no seu ambiente existirem TAGs obrigatórias, você poderá informá-las da seguinte forma:

```powershell
$requiredTags = @("Environment","CostCenter","Owner")
```

Caso uma TAG obrigatória não esteja na lista de herança, inclua-a em `$inheritTags` ou informe seu valor em `$customTags`. Se alguma TAG obrigatória estiver ausente ou vazia, o script não criará o disco.

Agora imagine que você precise incluir uma TAG que não existe em nenhum desses recursos ou que o valor de uma TAG herdada precise ser diferente no disco de upgrade. Nesse caso, podemos utilizar:

```powershell
$customTags = @{
    Environment = "Production"
    CostCenter = "IT-001"
    Owner = "Infrastructure"
    Purpose = "Windows Server In-Place Upgrade"
    Lifecycle = "Temporary"
}
```

As TAGs informadas em `$customTags` terão prioridade sobre as demais. Lembre-se de que esses valores são apenas exemplos e precisam respeitar as políticas do seu ambiente. Em um ambiente de laboratório sem essa exigência, você pode deixar tanto `$requiredTags` quanto `$customTags` vazios.

> Não saia copiando todas as TAGs de uma VM sem antes entender para que elas são utilizadas. Algumas podem estar associadas a rotinas de automação, backup ou atualização, que não necessariamente se aplicam a um disco temporário.
{: .prompt-tip }

Após a primeira execução, valide a Subscription, o nome da VM, a região, a zona, a versão da imagem e principalmente as TAGs que serão inseridas. Se está tudo OK, altere o parâmetro `$execute = $true` e execute novamente o script completo.

> A simulação não cria recursos e não executa uma avaliação completa das Azure Policies. Caso ocorra um erro `RequestDisallowedByPolicy` durante a criação, valide a política indicada no erro e ajuste as TAGs ou demais parâmetros conforme necessário.
{: .prompt-warning }

Ao fim da execução, teremos o disco provisionado no mesmo Resource Group da VM. Abaixo estão os prints da execução com a versão original do script, para que você possa identificar o resultado esperado no Azure:

![winserver-upgrade](assets/img/005/009-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/010-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> OBS 1 - Não precisamos mais informar manualmente a região ou a zona. O script irá consultar essas informações na VM de origem.
{: .prompt-info }
> OBS 2 - Nessa etapa a VM não será desligada, reiniciada ou modificada. Estamos apenas criando a mídia que será anexada no próximo passo.
{: .prompt-info }
> OBS 3 - Mesmo sendo um disco temporário, ele gera custo de armazenamento enquanto existir. Após finalizar e validar o upgrade, lembre-se de desanexá-lo e excluí-lo.
{: .prompt-info }

---

#### Passo 4

Com o disco criado, vamos anexar esse disco de upgrade na VM.

1 - No portal do Azure, navegue até a sua VM > clique em Disks > clique em Attach existing disks > Selecione o disco de upgrade criado anteriormente > e salve a configuração.

![winserver-upgrade](assets/img/005/011-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> Esse disco precisa estar na mesma região da VM e, se a VM estiver em zona, na mesma zona também. 
{: .prompt-info }

---

#### Passo 5

Agora sim vem a cereja do bolo, com a VM em execução, conecte-se via RDP ou Azure Bastion e identifique se o disco foi montado corretamente na VM.

1 - No botão do Windows, clique com o botão direito e selecione Gerenciamento de Disco (Ou Disk Management):
![winserver-upgrade](assets/img/005/012-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/013-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

Se está tudo OK, podemo seguir com a atualização.

2 - Abra o PowerShell com privilégios de administrador e então navegue até a unidade onde o disco de upgrade foi montado:
![winserver-upgrade](assets/img/005/014-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

3 - Nesse ponto vamos executar a atualização do Windows, para isso você precisará validar qual a versão do Windows a ser executada.
Para Windows Server 2016, 2019, 2022 ou 2025, você pode utilizar o seguinte comando:

```powershell
.\setup.exe /auto upgrade /dynamicupdate disable /eula accept
```

Esse comando ajuda a automatizar o processo e evita travas por aceite manual do contrato de licença.

Ou, se você estiver lidando especificamente com um alvo Windows Server 2012, o fluxo é mais manual e o setup é iniciado apenas com:

```powershell
.\setup.exe
```

![winserver-upgrade](assets/img/005/015-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/016-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

Depois disso, irá aparecer as opções de seleção para qual sistema operacional será realizado o upgrade:

![winserver-upgrade](assets/img/005/017-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> Selecione com atenção a imagem correta de destino conforme a versão atual e a matriz de upgrade suportada. 
{: .prompt-warning }
<br>
Em seguida o upgrade in-place estará sendo executado, nesse ponto é só aguardar.

![winserver-upgrade](assets/img/005/018-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

---

#### Passo 6

Durante o processo, a VM vai reiniciar e sua sessão RDP será desconectada automaticamente e isso é esperado.

Nesse momento, você pode acompanhar o progresso por meio da funcionalidade de screenshot / boot diagnostics no portal do Azure, o que é muito útil quando a VM ainda não voltou para acesso remoto.

![winserver-upgrade](assets/img/005/019-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> Por se tratar de um snapshot (print de tela), ele não atualizará a imagem sozinho, você pode clicar no botão Refresh/Atualizar logo acima para acompanhar todo o processo de atualização:
{: .prompt-tip }
<br>
![winserver-upgrade](assets/img/005/020-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

Quando a VM voltar à tela de logon, podemos iniciar as validações do próximo passo. Essa tela, por si só, não confirma que todo o upgrade e as aplicações foram homologados:
![winserver-upgrade](assets/img/005/021-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

---

#### Passo 7

Concluído o upgrade, valide cuidadosamente o ambiente:
* Verifique a versão do Windows Server;
![winserver-upgrade](assets/img/005/022-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/023-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
* Valide serviços e aplicações instaladas;
* Confirme a conectividade de rede;
* Revise roles e features;
* Verifique o status de ativação/licenciamento;
* Confirme a integridade geral da VM.
* Depois disso, faça a limpeza dos artefatos temporários:
* * Remova o disco de mídia de upgrade;
* * Reabilite antivírus, antispyware e firewall, caso tenham sido desabilitados;
* * Mantenha os snapshots por uma janela segura e remova-os quando não forem mais necessários.

> Utilize a limpeza de Disco somente após a homologação. Antes de remover instalações anteriores, confirme que não serão mais necessárias para recuperação ou rollback. 
{: .prompt-warning }

![winserver-upgrade](assets/img/005/024-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>
![winserver-upgrade](assets/img/005/025-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

---

Outro detalhe que você poderá notar no Portal do Azure é a versão do sistema operacional reportada pela VM. No exemplo abaixo, ela foi atualizada:

**Versão anterior:**
![winserver-upgrade](assets/img/005/026-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

**Versão Atual:**
![winserver-upgrade](assets/img/005/027-windows-server-upgrade-azure.png){: .shadow .rounded-10}
<br>

> Mesmo com a versão atualizada dentro da VM, os metadados da imagem original no Azure podem permanecer inalterados. A Microsoft não oferece suporte oficial a Azure Update Manager, Automatic Guest Patching, Automatic OS Image Upgrades e Hotpatching após esse tipo de upgrade. Esses recursos podem funcionar ou falhar; se o suporte a eles for necessário, a recomendação é criar uma nova VM com a imagem de destino. [Saiba mais](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows-in-place-upgrade).
{: .prompt-warning }

---

## Checklist

- [x] Passo 1 - Validar o caminho de upgrade suportado
- [x] Passo 2 - Executar o OS Upgrade Assessment Tool
- [x] Passo 3 - Verificar disco, licenciamento, idioma e uso de Managed Disks
- [x] Passo 4 - Criar snapshot do disco do sistema e dos discos de dados
- [x] Passo 5 - Validar as TAGs e criar a mídia de upgrade em formato de Managed Disk
- [x] Passo 6 - Anexar o disco de upgrade na VM
- [x] Passo 7 - Executar o setup do Windows Server
- [x] Passo 8 - Acompanhar o progresso e aguardar reinicializações
- [x] Passo 9 - Validar o sistema após a atualização
- [x] Passo 10 - Remover artefatos temporários e revisar impactos no Azure

---

## Troubleshooting: quando o upgrade in-place não sai como planejado

Em projetos de upgrade do Windows Server, encontramos algumas situações que merecem atenção. Separei o que fazer em cada uma delas, incluindo os resultados obtidos.

#### 1 - Azure Backup: Standard Policy x Enhanced Policy

Se, além do upgrade do S.O., você pretende habilitar o Trusted Launch, se atente a um detalhe importante! Uma VM já protegida por uma Standard Policy no Azure Backup precisa migrar para Enhanced Policy antes dessa alteração.

![Bloqueio do Trusted Launch devido à Standard Policy](assets/img/005/030-windows-server-upgrade-azure.webp){: .shadow .rounded-10}
<br>

**Como resolver:**

1. Confirme que não há jobs de backup em andamento e acesse **Recovery Services Vault > Backup Items > Azure Virtual Machine**;
2. Selecione a VM e, em **Change Backup Policy**, escolha o subtipo **Enhanced** e uma política compatível com os requisitos de proteção;
3. Em **Backup Jobs**, acompanhe as operações **Configure backup (Migrate policy)** e **Backup**. Aguarde a conclusão de ambas e valide os pontos de recuperação.

A migração foi concluída com sucesso em aproximadamente **6 horas**, incluindo o backup disparado pelo processo. Faça essa etapa antecipadamente, pois a duração varia conforme o ambiente e não representa necessariamente indisponibilidade da VM.

![Jobs de migração e backup concluídos](assets/img/005/031-windows-server-upgrade-azure.webp){: .shadow .rounded-10}
*Recorte anonimizado dos jobs concluídos: 5h50min de migração e 5h48min de backup.*
<br>

> A migração pode gerar custos adicionais e, após concluída, não permite retornar à Standard Policy. Revise a frequência e a retenção da nova política. [Saiba mais](https://learn.microsoft.com/pt-br/azure/backup/backup-azure-vm-migrate-enhanced-policy).
{: .prompt-warning }

#### 2 - Conversão de Gen1 para Gen2 e falha no Secure Boot (0xc0000428)

Em outra oportunidade, ao atualizar uma VM com Windows Server 2019 Datacenter para Windows Server 2025 Datacenter, também precisávamos modernizá-la para Generation 2 com Trusted Launch. Não confunda essa conversão com o upgrade do S.O., são procedimentos distintos!

Valide os [pré-requisitos de Gen1 para Gen2](https://learn.microsoft.com/pt-br/azure/virtual-machines/trusted-launch-existing-vm-gen-1), incluindo tamanho da VM, backup, ASR e criptografia.

Com o backup e o rollback preparados, execute na VM de origem como administrador:

```powershell
mbr2gpt /validate /allowFullOS
```

> A conversão não pode ser revertida simplesmente alterando a geração pelo Portal do Azure. A recuperação depende do backup ou restore point anterior.
{: .prompt-danger }

Somente se a validação for bem-sucedida, execute:

```powershell
mbr2gpt /convert /allowFullOS
```

Em seguida, siga o procedimento oficial para configurar Trusted Launch no Azure, com a VM desalocada. Não reinicie a VM convertida antes de concluir a alteração no Azure.

Após a conversão, ao habilitar o Secure Boot, encontramos o erro `0xc0000428`:

![Windows Boot Manager com erro de assinatura digital 0xc0000428](assets/img/005/028-windows-server-upgrade-azure.webp){: .shadow .rounded-10}
*Falha na validação da assinatura digital durante o boot.*
<br>

**Diagnóstico e recuperação offline do Windows**

Utilizamos uma [VM auxiliar para recuperação offline](https://learn.microsoft.com/pt-br/troubleshoot/azure/virtual-machines/windows/troubleshoot-recovery-disks-portal-windows). Prefira trabalhar em uma cópia do disco e valide a letra da unidade no Disk Management. No nosso caso era F:.

```powershell
Get-Disk | Format-Table Number,PartitionStyle
Get-Partition | Format-Table DiskNumber,PartitionNumber,DriveLetter,Type
chkdsk /f F:
DISM /Image:F:\ /Cleanup-Image /ScanHealth
DISM /Image:F:\ /Cleanup-Image /CheckHealth
```

O CHKDSK corrigiu inconsistências no NTFS. O disco estava em GPT, com uma partição do tipo System. Também executamos SFC offline, mas não preservamos os resultados conclusivos do SFC e do DISM.

Validamos ainda a assinatura do driver apontado pelo Windows Boot Manager:

```powershell
Get-AuthenticodeSignature 'F:\Windows\System32\drivers\InDsKflt.sys' | Select-Object Status,StatusMessage,SignatureType
```

O resultado foi `Valid`, porém isso não garante a aceitação do driver pelas [políticas de integridade de código em modo kernel](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/kernel-mode-code-signing-requirements--windows-vista-and-later-).

**Como recuperamos a inicialização?**

Após os testes, constatamos que o Windows voltava a inicializar quando desabilitávamos o Secure Boot, mantendo o vTPM habilitado. Fizemos esse ajuste em **Configuration > Security type** da VM, com ela desalocada:

![Trusted Launch com Secure Boot desabilitado e vTPM habilitado](assets/img/005/029-windows-server-upgrade-azure.webp){: .shadow .rounded-10}
*Configuração que permitiu recuperar a inicialização da VM.*
<br>

**Resultado:** a VM voltou a inicializar normalmente e pudemos retomar o upgrade do Windows Server.

> Não comprovamos a causa-raiz da falha de assinatura. A desabilitação do Secure Boot foi uma medida de recuperação, não uma recomendação permanente. Investigue os drivers e reavalie a habilitação.
{: .prompt-warning }

#### 3 - Falha no Windows Setup: DuplicateUserProfileFailure

Com a VM funcionando novamente, iniciamos o upgrade para 2025, porém o setup apresentou a mensagem `Windows Server installation has failed`.

**Diagnóstico**

Antes de tentar novamente, vamos analisar os logs e o SetupDiag:

```powershell
Get-Content 'C:\$WINDOWS.~BT\Sources\Panther\setuperr.log' -Tail 100
Get-Content 'C:\Windows\Logs\SetupDiag\SetupDiagResults.xml'
```

O [SetupDiag](https://learn.microsoft.com/en-us/windows/deployment/upgrade/setupdiag) identificou o bloqueio fatal:

```text
ProfileName: DuplicateUserProfileFailure
ErrorCode: 0x000004E5
```

O erro `0x8007001F` também aparecia nos logs de migração. Duas identidades distintas estavam associadas ao mesmo diretório de perfil. Para localizar possíveis duplicidades:

```powershell
Get-CimInstance Win32_UserProfile | Where-Object { -not $_.Special -and $_.LocalPath } | Group-Object LocalPath | Where-Object Count -gt 1 | ForEach-Object { $_.Group | Select-Object SID,LocalPath,Loaded }
```

Confira as associações no registro:

```powershell
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList\*' | Select-Object PSChildName,ProfileImagePath,State,RefCount
```

**Como corrigimos?**

Antes de corrigir, valide identidades, sessões, serviços, tarefas agendadas e permissões. Faça backup dos dados e do registro. A orientação do SetupDiag é remover a conta problemática por um método suportado, se ela não for necessária.

No nosso caso, removemos apenas a referência obsoleta no ProfileList, preservando a pasta de perfil e a conta do Active Directory.

> Não saia excluindo chaves do registro! Essa decisão foi específica do ambiente, após investigação das dependências, e não deve ser automatizada ou repetida sem validação e rollback.
{: .prompt-danger }

**Resultado:** após a correção, conseguimos concluir o upgrade para Windows Server 2025 Datacenter. A homologação das aplicações é uma etapa separada.

---

## Artigos

| Nome | Link |
| :--- | :--- |
| In-place upgrade for VMs running Windows Server in Azure | <https://learn.microsoft.com/pt-br/azure/virtual-machines/windows-in-place-upgrade> |
| Overview of Windows Server upgrades | <https://learn.microsoft.com/pt-br/windows-server/get-started/upgrade-overview> |
| New-AzDiskConfig | <https://learn.microsoft.com/pt-br/powershell/module/az.compute/new-azdiskconfig> |
| Set-AzDiskImageReference | <https://learn.microsoft.com/pt-br/powershell/module/az.compute/set-azdiskimagereference> |
| Azure Policy para TAGs | <https://learn.microsoft.com/pt-br/azure/azure-resource-manager/management/tag-policies> |
| Requisitos de hardware do Windows Server | <https://learn.microsoft.com/pt-br/windows-server/get-started/hardware-requirements?tabs=storage&pivots=windows-server-2025> |
| Conversão Gen1 para Gen2 | <https://learn.microsoft.com/pt-br/azure/virtual-machines/trusted-launch-existing-vm-gen-1> |
| Migração do Azure Backup para Enhanced Policy | <https://learn.microsoft.com/pt-br/azure/backup/backup-azure-vm-migrate-enhanced-policy> |
| Recuperação offline de VM Windows | <https://learn.microsoft.com/pt-br/troubleshoot/azure/virtual-machines/windows/troubleshoot-recovery-disks-portal-windows> |
| SetupDiag | <https://learn.microsoft.com/en-us/windows/deployment/upgrade/setupdiag> |
| Logs de upgrade do Windows | <https://learn.microsoft.com/en-us/windows/deployment/upgrade/log-files> |

---

## The End!

E chegamos ao fim de mais um artigo em nosso blog!

A ideia aqui foi te mostrar que, **sim é possível realizar um upgrade in-place de Windows Server em uma VM do Azure de forma suportada e organizada**, desde que você respeite o caminho de upgrade, tenha um plano de rollback e entenda os impactos operacionais no Azure.

No próximo artigo irei trazer como realizar esta mesma configuração, porém em uma VM Client, ou seja, iremos atualizar juntos uma VM com Windows 10 para Windows 11!

Até a próxima!
