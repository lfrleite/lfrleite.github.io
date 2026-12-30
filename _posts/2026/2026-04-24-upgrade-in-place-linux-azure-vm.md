---
#layout: post
title: "Atualizando VMs Linux no Azure sem reconstruir tudo do zero"
date: 2026-04-24 18:00:00 -03:00
categories: [Azure]
tags: [azure, linux, ubuntu, debian, upgrade, in-place-upgrade, virtual-machine]
slug: 'upgrade-in-place-linux-azure-vm'
mermaid: true
image:
  path: assets/img/007/001-upgrade-in-place-linux-azure-vm.png
---

Fala pessoALL! Tranquilidade total?

Dando sequência aos artigos de atualizações de S.O., mas agora falaremos sobre distros Linux (Ubuntu e Debian). 

Surgiu aquela necessidade de atualizarmos VMs no Azure com o S.O. Linux Ubuntu Server (versões 16, 18, 20 ou 22) ou Debian (versões 8, 9, 10, 11 ou 12), o caminho mais seguro seria: **criar uma nova máquina, instalar tudo novamente, migrar a aplicação e depois desligar a antiga**.

Mas e o esforço administrativo da equipe de Infra e aplicação para realizar esta atividade com o menor tempo possível? Com a chegada da IA onde empresas estão automatizando o que for possível automatizar e assim aumentando a sua produção, a equipe de TI/Infra precisa entregar o igual ou maior com o menor esforço possível, e é justamente aqui que o **upgrade in-place** pode fazer sentido.

**Daremos continuidade aos artigos anteriores ([Upgrade In-Place para Windows Server](https://blog.ruizsolutions.online/posts/upgrade-in-place-windows-server-azure-vm) e [Upgrade In-Place para Windows Client](https://blog.ruizsolutions.online/posts/upgrade-in-place-windows-client-azure-vm/)). Neste artigo, realizaremos um upgrade in-place em VMs Linux do Azure**


A ideia aqui não é sair dando *upgrade* em tudo de qualquer jeito. O que eu quero é fazer você entender **quando esse método faz sentido, o que precisa ser validado antes, como reduzir risco e como executar os saltos de versão de forma segura**.

Agora, aqui vai um ponto importante:

> Nem toda VM Linux é uma boa candidata para upgrade in-place. Se a máquina tiver muitos repositórios de terceiros, kernels customizados, dependências legadas, pacotes em hold ou aplicação muito amarrada a versão antiga do sistema, talvez seja mais inteligente reconstruir do zero. Portanto, seja cauteloso e busque aprovação de todos os responsáveis antes de seguir.
{: .prompt-warning }

---

### Matriz e fluxos sugeridos para este artigo

**Matriz de Atualizações**:
```mermaid
flowchart TD
    U[Ubuntu 16.04] --> A[Ubuntu 18.04]
    A --> B[Ubuntu 20.04]
    B --> C[Ubuntu 22.04]
    C --> D[Ubuntu 24.04]

    J[Debian 8] --> S[Debian 9]
    S --> E[Debian 10]
    E --> F[Debian 11]
    F --> H[Debian 12]
    H --> G[Debian 13]
```

---

**Fluxo Sugerido para atualizações**:
```mermaid
flowchart TD
    A[Inventário da VM] --> B[Snapshot e backup]
    B --> C[Revisão de repositórios e pacotes]
    C --> D[Atualização da release atual]
    D --> E[Upgrade para a próxima release]
    E --> F[Reboot e validação]
    F --> G{Existe outro salto necessário?}
    G -- Sim --> D
    G -- Não --> H[Validação final e limpeza]
```

> Esse é o fluxo que eu seguiria em ambiente real. Nada de pular de uma versão muito antiga direto para a final sem validar no meio do caminho. Os destinos escolhidos neste artigo são Ubuntu 24.04 e Debian 12 ou 13, conforme a compatibilidade. Versões legadas podem exigir um caminho diferente de recuperação/migração por conta do fim do suporte.
{: .prompt-tip }

---

### Pré-requisitos

- Possuir permissões RBAC suficientes na VM e nos recursos envolvidos (discos, snapshots, backup e recuperação). Não é necessário ter Contributor em toda a Subscription se as permissões no escopo correto forem suficientes;
- Acesso administrativo ao sistema operacional via **SSH (Terminal)** ou **Azure Bastion**, incluindo validação de sudo e de uma alternativa de recuperação;
- Criar **snapshot do OS Disk** e dos discos de dados necessários para recuperação, além de backup consistente das aplicações e teste do plano de rollback;
- Validar se existe espaço livre suficiente em **/**, **/boot** e, quando existir, em volumes usados por logs e cache;
- revisar **repositórios de terceiros**, PPAs, backports, pinning e pacotes em hold;
- alinhar uma janela de manutenção realista;
- validar se há dependência de agentes de monitoramento, backup, segurança, EDR ou antivírus que possam precisar de ajuste após o upgrade.

> Não existe diretamente uma documentação na Microsoft que informa o mínimo de recursos que você precisará para realizar esta atividade, como por exemplo X de vCPU, Y de GBs de RAM e Z de GBs livres.
{: .prompt-info }

---

## Mão na massa!

#### Passo 1

Antes de pensar em destino, descubra o estado atual da VM.

1 - Acesse as VMs que irão realizar o upgrade via SSH e execute os comandos abaixo:

```bash
cat /etc/os-release
uname -r
df -h
sudo apt-mark showhold
```

---

*Se quiser uma visão ainda melhor dos repositórios ativos:*

```bash
grep -RhvE '^\s*#|^\s*$' /etc/apt/sources.list /etc/apt/sources.list.d/* 2>/dev/null
```
**VM UBUNTU**
![lnxclient-upgrade](assets/img/007/002-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

**VM DEBIAN**
![lnxclient-upgrade](assets/img/007/003-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Aqui o objetivo é responder estas perguntas:

1. Em qual versão do **Ubuntu (16.04, 18.04, 20.04 ou 22.04)** estou?
2. Em qual versão do **Debian (8, 9, 10, 11 ou 12)** estou?
3. Existem pacotes presos com **hold**?
4. Existem repositórios não oficiais ativos?
5. Tenho espaço suficiente para passar pelo processo?
6. Os repositórios estão acessíveis, o DPKG está íntegro e as aplicações são compatíveis com a próxima versão?

Antes de iniciar, também recomendo conferir a elevação de privilégios e o estado dos pacotes:

```bash
sudo -l
sudo dpkg --audit
sudo apt check
df -i
```

> Se você identificar muito resíduo, muito pacote fora do padrão ou muitas dependências de terceiros, **pare imediatamente**, organize as pendências primeiro e só então retome os próximos passos para seguir com o upgrade.
{: .prompt-danger }

---

#### Passo 2

Assim como os artigos anteriores, para isso se faz necessário realizar um **snapshot** do disco do Sistema Operacional (e caso tenha disco de dados também é altamente recomendável).

Como já abordamos no artigo anterior como realizar esses passos, basta seguir as etapas já publicadas [AQUI!](https://blog.ruizsolutions.online/posts/upgrade-in-place-windows-server-azure-vm/#passo-2)

> Se o upgrade falhar, o snapshot pode ser um caminho rápido para restauração do disco, mas não é um backup consistente de todas as aplicações automaticamente. Se possível, encerre os serviços e desligue o S.O. de forma controlada antes de capturar o conjunto de discos. Valide o backup da aplicação, os discos de dados e o procedimento para recriar e substituir o OS Disk antes de iniciar.
{: .prompt-tip }

---

#### Passo 3

Nesse ponto eu sugiro que você atualize totalmente a release atual antes de mudar de versão.

O comando abaixo funcionará tanto no **Ubuntu** quanto no **Debian**, ainda na release de origem. Execute uma linha de cada vez. Não avance se houver erros ou fontes necessárias que não foram atualizadas, mesmo que o APT tenha retornado ao prompt. Confira as propostas de atualização e remoção antes de aceitar cada etapa:

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
```

> Esse cuidado evita levar pendência de uma versão antiga para dentro da próxima.
{: .prompt-info }

> Caso a VM Debian não esteja mais atualizando e retorne o erro **404 Not Found**, valide o codename e se a distribuição já foi arquivada. No caso do Debian 10 (Buster), podemos utilizar temporariamente o Debian Archive. O ajuste da URL é que permite acessar a release arquivada; non-free é um componente do repositório, não a solução do erro.
{: .prompt-warning }

![lnxclient-upgrade](assets/img/007/004-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

**Para o Debian 10, podemos apontar para o repositório arquivado correto:**

Antes, preserve a configuração APT existente, incluindo fontes adicionais. O exemplo abaixo substitui o arquivo principal do Debian 10; só utilize se ele corresponder ao seu cenário e após revisar as demais fontes. A disponibilidade do arquivo não equivale a suporte de segurança vigente.

```bash
sudo cp -a /etc/apt/sources.list /etc/apt/sources.list.pre-upgrade
```

```bash
sudo tee /etc/apt/sources.list >/dev/null <<'EOF'
deb https://archive.debian.org/debian buster main contrib non-free
deb https://archive.debian.org/debian-security buster/updates main contrib non-free
EOF
```

![lnxclient-upgrade](assets/img/007/005-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

#### Passo 4

##### Agora vamos enfim iniciar os upgrades. Primeiramente faremos o upgrade do **Ubuntu 18.04 para 20.04**.

Se a sua VM ainda está com Ubuntu 16.04, será necessário passar primeiro pelo 18.04 (veja o troubleshooting 1 mais abaixo). Verifique se a release subsequente está disponível e revise as notas de atualização antes de iniciar.

Primeiro, garanta que o sistema está configurado para seguir somente LTS:

```bash
sudo sed -i 's/^Prompt=.*/Prompt=lts/' /etc/update-manager/release-upgrades
cat /etc/update-manager/release-upgrades
```

![lnxclient-upgrade](assets/img/007/006-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Validadas as informações acima, agora vamos para o que interessa: **O upgrade!**

Execute o comando abaixo:

```bash
sudo do-release-upgrade
```

1 - Nesta primeira tela, leia a informação e, se estiver de acordo, pode digitar a letra **Y** e pressionar a tecla **ENTER**. Caso esteja via SSH, confira a necessidade de uma sessão de recuperação antes de seguir:

![lnxclient-upgrade](assets/img/007/007-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Em seguida clique em **ENTER** novamente *(as telas podem variar, por isso analise com cuidado antes de sair aceitando nas primeiras tentativas)*:

---

2 - Receberemos o questionamento se gostaríamos de inicializar mesmo o upgrade, com algumas informações que serão removidos alguns pacotes e incluídos novos pacotes. Inclusive também fornecerá a informação do tamanho do download.
Após analisado, pode digitar **Y** e novamente pressionar a tecla **ENTER**:

![lnxclient-upgrade](assets/img/007/008-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

3 - Irá aparecer uma informação sobre os serviços que precisarão ser reiniciados durante a atualização dos pacotes. Se a parada desses serviços estiver contemplada na janela de manutenção, selecione **YES**. A reinicialização da VM ao final é uma etapa separada:

![lnxclient-upgrade](assets/img/007/009-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

4 - Após as atualizações dos pacotes, a distro irá lhe retornar algumas opções de configuração *(como eu mencionei, isso pode variar de ambiente pra ambiente)*. Caso apareça o mesmo do print abaixo, eu recomendo que compare as configurações com a opção de visualizar as diferenças (quando disponível). Se precisar preservar as configurações locais e elas forem compatíveis, selecione a opção correspondente à preservação (neste exemplo, **N**). Valide especialmente o SSH e o sudoers:

![lnxclient-upgrade](assets/img/007/010-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Caso apareça uma informação sobre o pacote LXD, confira a versão apresentada e a compatibilidade dos containers antes de escolher. No cenário deste print a opção era a versão 4.0; isso não é uma recomendação universal para versões atuais:

![lnxclient-upgrade](assets/img/007/011-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

5 - Este será o último passo antes da reinicialização, a confirmação dos pacotes que serão removidos. Analise a lista primeiro; se nenhum pacote necessário estiver sendo removido e estiver de acordo com a alteração, digite **Y** e pressione **ENTER**.

![lnxclient-upgrade](assets/img/007/012-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

6 - Ao final irá solicitar que você reinicialize a VM, bastar digitar **Y** e pressionar **ENTER** novamente e aguardar o retorno da VM para validar o funcionamento.

> Valide no portal do Microsoft Azure como está atualmente a versão desta VM.
{: .prompt-tip }

**Versão Anterior - Linux (ubuntu 18.04)**

![lnxclient-upgrade](assets/img/007/013-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

**Versão Atual - Linux (ubuntu 20.04)**

![lnxclient-upgrade](assets/img/007/014-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

Agora conecte-se novamente na VM devidamente atualizada via SSH e execute esses comandos para revalidar conforme fizemos antes da atualização:

```bash
cat /etc/os-release
uname -r
df -h
sudo apt-mark showhold
```

```bash
grep -RhvE '^\s*#|^\s*$' /etc/apt/sources.list /etc/apt/sources.list.d/* 2>/dev/null
```

![lnxclient-upgrade](assets/img/007/015-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

> Nessa etapa aferimos a versão do S.O. e do kernel. Antes de considerar a VM pronta para a próxima versão, valide também rede, SSH, sudo, serviços, aplicações, agentes, APT/DPKG e a capacidade de recuperação.
{: .prompt-info }

> Antes de avançarmos para o upgrade da próxima versão do SO, **execute novamente os comandos para atualizar toda a base antes**.
{: .prompt-warning }

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
```

---

> Recomendo que após validar o upgrade e o kernel em execução, simule o autoremove e confira se não serão removidos componentes ainda necessários. Faça a limpeza somente quando aprovada, preservando um kernel funcional de recuperação.
{: .prompt-tip }

```bash
sudo apt -s autoremove
```

Se a lista estiver de acordo com o que você espera remover e a alteração estiver aprovada (inclusive a remoção de configurações feita pelo purge), execute:

```bash
sudo apt autoremove --purge && sudo apt clean
```

---

> Aqui eu não vou refazer todo o processo, basta você seguir os mesmos passos acima até a versão planejada neste artigo, Ubuntu 24.04, após validar cada release intermediária.
{: .prompt-tip }

---

##### **Upgrading Linux (ubuntu 20.04) → Linux (ubuntu 22.04)**

Reconfirme as validações, atualize a release de origem e revise a compatibilidade das aplicações e das fontes antes de executar o próximo salto.

```bash
sudo do-release-upgrade
```

![lnxclient-upgrade](assets/img/007/016-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

##### **Upgrading Linux (ubuntu 22.04) → Linux (ubuntu 24.04)**

Faça novamente o reboot e as validações do salto anterior antes de iniciar. Se o atualizador indicar remoção de uma aplicação crítica, não aceite!

```bash
sudo do-release-upgrade
```

![lnxclient-upgrade](assets/img/007/017-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

> Nesse momento todo upgrade para a VM Linux Ubuntu foi finalizada, agora valide novamente tudo o que for crítico no seu ambiente.
{: .prompt-tip }

---

#### Passo 5

Agora faremos o **Upgrade do Debian 10 para 11**. Aqui existe um detalhe importante: Não será possível utilizarmos o comando "**sudo do-release-upgrade**" - Portanto precisaremos mudar o 'sources.list' apontando para a versão subsequente.

> O processo de upgrade é direcionado pelos repositórios APT da próxima release: **Bullseye** para Debian 11, **Bookworm** para Debian 12 e **Trixie** para Debian 13. Faça os saltos consecutivos e siga as notas da próxima release. Confira também os casos Debian 8 e 9 no troubleshooting 1.
{: .prompt-tip }

O **Debian 10 (buster)** já saiu do ciclo LTS e normalmente exige uma atenção maior com repositórios antigos. Em muitos casos, antes do salto você precisará revisar os repositórios e, se necessário, utilizar temporariamente o **Debian Archive**.

1 - Primeiramente vamos conferir como está a versão atual:

```bash
cat /etc/debian_version
```

![lnxclient-upgrade](assets/img/007/018-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

2 - Se o seu **sources.list** ainda estiver apontando para entradas antigas e sem resposta, revise o arquivo. Faça backup da configuração APT (incluindo os arquivos em sources.list.d) e verifique se os endereços estão disponíveis para a versão em questão. O exemplo a seguir é específico do Debian 10.

> Um exemplo de base para **[buster em archive](https://www.debian.org/distrib/archive)** pode ficar assim:
{: .prompt-info }

```bash
sudo nano /etc/apt/sources.list
```

Copie abaixo o texto e cole no documento:

```bash
deb http://archive.debian.org/debian buster main contrib non-free
deb http://archive.debian.org/debian-security buster/updates main contrib non-free
```

![lnxclient-upgrade](assets/img/007/019-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Pressione em seguida **CTRL+X** para Salvar, digite **Y** e em seguida clique em **ENTER** para **Sair**

---

3 - Após alterado, agora vamos executar os comandos para atualizar os pacotes para preparar antes mesmo de realizarmos o upgrade. Para isso execute o comando abaixo:

```bash
sudo apt update
sudo apt upgrade
sudo apt full-upgrade
```

---

#### Passo 6

Agora com o terreno bem estruturado, partiremos para o **upgrade**!

Execute os comandos APT de cada etapa individualmente, não todos de uma vez. Pare se qualquer fonte necessária falhar, se houver problemas de assinatura ou se forem propostas remoções indevidas. Para o Debian, consulte as [notas de atualização da próxima versão](https://www.debian.org/releases/). A recomendação é fazer primeiro uma atualização mínima, que não inclui novos pacotes ou remoções, e depois o full-upgrade. Valide as fontes adicionais em `/etc/apt/sources.list.d/`, incluindo arquivos `.sources`, e desabilite as fontes de terceiros que não sejam compatíveis. Os exemplos abaixo representam fontes oficiais de cada release; adapte o arquivo sem perder as configurações necessárias. Para releases que já tenham sido arquivadas, confirme previamente o caminho disponível no Debian Archive.

##### **Upgrading Linux (Debian 10) → Linux (Debian 11)**

1 - Vamos alterar novamente o arquivo **sources.list** para **Bullseye**, removendo o *buster*. Acesse o arquivo utilizando o comando nano (ou vim) e cole o texto abaixo:

```bash
sudo nano /etc/apt/sources.list
```

```bash
deb http://deb.debian.org/debian bullseye main contrib non-free
deb http://security.debian.org/debian-security bullseye-security main contrib non-free
deb http://deb.debian.org/debian bullseye-updates main contrib non-free
```

![lnxclient-upgrade](assets/img/007/020-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

2 - Com o arquivo devidamente alterado, execute o comando abaixo para realizarmos o upgrade

```bash
sudo apt update
sudo apt upgrade --without-new-pkgs
sudo apt full-upgrade
```

> Assim como acompanhamos com a VM Linux Ubuntu, nessas etapas aparecerão praticamente as mesmas telas questionando sobre quais aplicações serão atualizadas e quais não serão
{: .prompt-info }

Abaixo apresento um print com o quantitativo de recursos que serão atualizados e quais não serão, como sempre, isso pode variar de recursos instalados por VM.

Revise os pacotes novos, atualizados e removidos. Se estiver de acordo com a alteração e não houver remoções indevidas, digite **Y** e pressione **ENTER**.

![lnxclient-upgrade](assets/img/007/021-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

3 - Logo em seguida aparecerão mais informações sobre os serviços e grep options, caso não apareça na tela todas as informações, role com o 'scroll' do mouse pra **baixo** ou tecle **page down** no teclado, assim você verá em seguida pedirá que pressione a tecla **Q** para sair

![lnxclient-upgrade](assets/img/007/022-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

4 - Agora aparecerão algumas informações em sequência como a biblioteca que estão armazenados os recursos como `libpam`, `libc` e `libssl`, nesse ponto ele informa apenas que os serviços precisarão serem restartados.

Basta selecionar **YES** e em seguida pressionar **ENTER** para continuar a configuração, desde que a reinicialização desses serviços esteja prevista na janela:

![lnxclient-upgrade](assets/img/007/023-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

5 - Caso a versão do openssh esteja desatualizada, pode aparecer uma informação sobre a nova versão como a imagem logo abaixo. Confira se a pergunta se refere à configuração local do OpenSSH ou à atualização do pacote. Preserve a configuração existente quando for adequada, compare as diferenças e valide a compatibilidade e a política de segurança. Não bloqueie o pacote indiscriminadamente, pois isso pode comprometer o upgrade e a segurança:

![lnxclient-upgrade](assets/img/007/024-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

6 - Ao final mostrará um resumo refernete aos pacotes que serão removidos, os que serão atualizados e outros que serão instalados como novos, analise a lista e, se aprovada, digite a tecla **Y** e pressione **ENTER** para finalizar:

![lnxclient-upgrade](assets/img/007/025-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

> Pode aparecer novamente algumas informações repetidas acima, basta ler com atenção e seguir as orientações que já foram repassadas anteriormente.
{: .prompt-tip }

---

7 - O APT pode finalizar o processo e voltar ao prompt sem reinicializar automaticamente a VM:

![lnxclient-upgrade](assets/img/007/026-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Vamos validar inicialmente com os comandos abaixo, se deu tudo certo. Os prints mostram a versão reportada após o APT; ainda precisamos validar o kernel após a reinicialização:

```bash
cat /etc/debian_version
uname -r
systemctl --failed
```

![lnxclient-upgrade](assets/img/007/027-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Da mesma maneira, podemos validar diretamente no Portal do Azure como está o *status* atual dessa VM:

![lnxclient-upgrade](assets/img/007/028-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Antes de avançar, valide `sudo dpkg --audit` e `sudo apt check`. Se não houver pendências e o ambiente estiver preparado para recuperar caso o boot falhe, reinicialize dentro da janela:

```bash
sudo reboot
```

Quando a VM retornar, repita as validações acima. Confira também rede, sudo, aplicações e agentes. Só prossiga se todas as validações críticas estiverem de acordo.

---

8 - Antes de seguirmos para a próxima release, assim como fizemos com o Ubuntu Server, vamos avaliar os pacotes que podem ser removidos. Simule, analise a lista e preserve um kernel de recuperação. Só então execute a remoção e limpeza aprovadas.

Execute o comando abaixo:

```bash
sudo apt -s autoremove
```

Se a lista estiver de acordo com o que você espera remover e a alteração estiver aprovada (inclusive a remoção de configurações feita pelo purge), execute:

```bash
sudo apt autoremove --purge && sudo apt clean
```

![lnxclient-upgrade](assets/img/007/029-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Se tudo estiver bem, e caso tenha sido criada anteriormente uma configuração temporária específica para o arquivo do Buster, valide o conteúdo antes de removê-la. Não mantenha exceções de validade antigas nas fontes da release vigente. O comando abaixo é específico para o exemplo deste arquivo, caso exista e tenha sido criado para essa finalidade:

```bash
sudo rm -f /etc/apt/apt.conf.d/99buster-archive
```

---

##### **Upgrading Linux (Debian 11) → Linux (Debian 12)**

Aqui usaremos a mesma lógica que fizemos para o Debian 11, vamos alterar as fontes oficiais da release de *Bullseye* para **BOOKWORM**.

1 - Com seu editor favorito (eu prefiro o nano) edite o arquivo `sources.list` através do caminho `/etc/apt/sources.list`:

```bash
sudo nano /etc/apt/sources.list
```

Após preservar a configuração e revisar as demais fontes, substitua as entradas oficiais da release anterior pelas correspondentes abaixo para este exemplo:

```bash
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security bookworm-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian bookworm-updates main contrib non-free non-free-firmware
```

Para salvar basta pressionar as teclas **CTRL + X** em seguida digite a tecla **Y** e por final tecle **ENTER** para sair.

![lnxclient-upgrade](assets/img/007/030-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

2 - Com o arquivo devidamente alterado, vamos executar novamente o comando abaixo para a realização do upgrade:

```bash
sudo apt update
sudo apt upgrade --without-new-pkgs
sudo apt full-upgrade
```

> Nessa etapa não vou repetir os prints, pois a lógica das telas é semelhante ao upgrade que fizemos do Debian 10 para o Debian 11. Os questionamentos e as dependências podem variar
{: .prompt-info }

> Valide com muita cautela cada etapa, funcionalidade, pacote e bibliotecas. Não avance se houver remoção de componentes necessários ou pendências no gerenciador de pacotes
{: .prompt-warning }

---

3 - E esse é o resultado do upgrade realizado do *Debian 11* para o **Debian 12**, após a atualização dos pacotes:

```bash
cat /etc/debian_version
uname -r
systemctl --failed
```

![lnxclient-upgrade](assets/img/007/031-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

![lnxclient-upgrade](assets/img/007/032-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Antes do próximo salto, confira o DPKG e o APT, reinicialize de forma controlada e repita as validações do Debian 11. Caso o Debian 12 seja o destino aprovado para a VM, encerre o upgrade do S.O. aqui e prossiga com a homologação.

---

##### **Upgrading Linux (Debian 12) → Linux (Debian 13)**

Aqui usaremos a mesma lógica que fizemos nos saltos anteriores, alterando o arquivo **sources.list** de *Bookworm* para **TRIXIE**. Mas se atente: não avance para o Debian 13 sem validar a aplicação, os agentes e a elegibilidade no Azure Update Manager (quando requerido). Em determinados ambientes de produção, optamos por permanecer no Debian 12 devido a restrições operacionais e de compatibilidade. Consulte as [notas oficiais do upgrade Bookworm para Trixie](https://www.debian.org/releases/trixie/release-notes/upgrading.en.html), pois existem etapas específicas e diferenças entre as versões.

1 - Com seu editor favorito (eu prefiro o nano) edite o arquivo `sources.list` através do caminho `/etc/apt/sources.list`:

```bash
sudo nano /etc/apt/sources.list
```

Após preservar a configuração e revisar as demais fontes, substitua as entradas oficiais da release anterior pelas correspondentes abaixo para este exemplo:

```bash
deb http://deb.debian.org/debian trixie main contrib non-free non-free-firmware
deb http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
deb http://deb.debian.org/debian trixie-updates main contrib non-free non-free-firmware
```

Para salvar basta pressionar as teclas **CTRL + X** em seguida digite a tecla **Y** e por final tecle **ENTER** para sair.

![lnxclient-upgrade](assets/img/007/033-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

2 - Com o arquivo devidamente alterado para buscar a atualização para a versão Debian 13, vamos executar novamente o comando abaixo:

```bash
sudo apt update
sudo apt upgrade --without-new-pkgs
sudo apt full-upgrade
```

> Como de costume, nessa etapa não vou repetir os prints, pois a lógica é semelhante ao upgrade que fizemos do Debian 11 para o Debian 12. Revise as mensagens específicas da sua VM
{: .prompt-info }

---

3 - E esse é o resultado do upgrade realizado do *Debian 12* para o **Debian 13**, após a atualização dos pacotes:

```bash
cat /etc/debian_version
uname -r
systemctl --failed
```

![lnxclient-upgrade](assets/img/007/034-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

---

![lnxclient-upgrade](assets/img/007/035-upgrade-in-place-linux-azure-vm.png){: .shadow .rounded-10 }
<br>

Confira o DPKG e o APT e faça a reinicialização controlada, conforme os saltos anteriores. Após a VM retornar, valide o kernel, a rede, o acesso, os serviços e as aplicações.

---

> E por último não se esqueça de revisar os resíduos deixados durante o upgrade. Após validar os serviços, simule a remoção antes de aceitar o autoremove:
{: .prompt-tip }

```bash
sudo apt -s autoremove
```

Se a lista estiver de acordo com o que você espera remover e a alteração estiver aprovada (inclusive a remoção de configurações feita pelo purge), execute:

```bash
sudo apt autoremove --purge && sudo apt clean
```

---

### Checklist

- [x] Passo 1 - Validar a versão atual do sistema operacional, kernel, espaço em disco e pacotes em hold;
- [x] Passo 2 - Revisar repositórios ativos e dependências de terceiros;
- [x] Passo 3 - Criar snapshot do disco do sistema e, se necessário, dos discos de dados;
- [x] Passo 4 - Atualizar totalmente a release atual antes de iniciar qualquer salto de versão;
- [x] Passo 5 - Executar os upgrades sequenciais no **Ubuntu** até a versão final;
- [x] Passo 6 - Executar os upgrades sequenciais no **Debian** até a versão final;
- [x] Passo 7 - Validar sistema operacional, kernel, rede, disco e serviços após cada upgrade;
- [x] Passo 8 - Revisar pacotes obsoletos e limpar o cache do APT após as validações de cada etapa;

Este checklist resume as etapas do laboratório acima. Mais abaixo deixei também os checklists operacionais para utilizarmos nas demais VMs, inclusive quando o cenário for diferente.

---


## Troubleshooting: quando o upgrade in-place não sai como planejado

Até aqui acompanhamos o upgrade em um cenário onde conseguimos avançar de versão em versão. Mas será que todas as VMs que encontramos em um ambiente real vão se comportar da mesma maneira? Infelizmente não!

Em projetos de atualização de VMs Linux, encontramos situações em que tivemos que interromper o upgrade, voltar um snapshot ou simplesmente não avançar para a versão que havíamos planejado inicialmente. Vou compartilhar alguns desses cenários com vocês.

Os comandos abaixo são sugestões para reproduzir o diagnóstico. Onde não tivemos confirmação da causa ou da resolução, deixei isso explícito. Não significa que todos os problemas aconteceram na mesma VM.

### Antes de iniciar o upgrade

#### 1 - Ubuntu 16.04 e Debian 8/9: por onde começar?

Em uma VM com Ubuntu 16.04, tivemos que incluir um salto a mais antes de seguirmos com o procedimento do Passo 4. A atualização chegou inicialmente ao Ubuntu 22.04; mais adiante chegou ao Ubuntu 24.04.5 LTS, mas o Docker não inicializou (falaremos sobre isso no item 15).

O primeiro detalhe é entender o ciclo de vida da distribuição. Ubuntu 16.04, 18.04 e 20.04 já ultrapassaram o período de manutenção padrão. Dependendo da versão e da assinatura, o Ubuntu Pro pode oferecer cobertura ESM ou estendida. Isso não significa que toda aplicação instalada nessas versões esteja coberta. Consulte o [ciclo de suporte da Canonical](https://ubuntu.com/about/release-cycle).

**Como proceder no Ubuntu 16.04?**

Com o backup e a recuperação preparados, valide a origem dos pacotes, a disponibilidade do repositório e atualize a versão atual conforme o Passo 3. Se o pacote de atualização oficial não estiver instalado, instale-o a partir de um repositório válido:

```bash
sudo apt install update-manager-core
grep '^Prompt=' /etc/update-manager/release-upgrades
sudo do-release-upgrade -c
```

Confirme que o `Prompt=lts` está configurado e que o destino apresentado pelo utilitário é o Ubuntu 18.04. Só então execute o `sudo do-release-upgrade`. Faça o reboot, valide a VM e repita o procedimento para as próximas versões LTS.

Se o utilitário não oferecer a versão esperada, não tente forçar o destino com `-d` nem altere os codenames do Ubuntu diretamente no APT. Investigue a disponibilidade do caminho e as condições de suporte. O método da Canonical é o salto entre versões LTS consecutivas.

No Debian, caso encontremos uma VM ainda mais antiga, o caminho entre releases consecutivas seria **8 (Jessie) → 9 (Stretch) → 10 (Buster) → 11 (Bullseye) → 12 (Bookworm)** e, se compatível, **13 (Trixie)**. Utilize as notas de cada versão no [site do Debian](https://www.debian.org/releases/) e os repositórios do [Debian Archive](https://www.debian.org/distrib/archive) quando aplicável. Não copie o sources.list de uma versão para outra sem revisar componentes, chaves e dependências.

> Releases arquivadas não recebem as atualizações regulares de segurança desse arquivo. Para uma máquina tão antiga, compare o esforço e o risco desses saltos com os de construir uma nova VM e migrar a aplicação. Faça o teste de recuperação fora de produção antes de assumir que o caminho será viável.
{: .prompt-warning }

**Resultado:** o S.O. do caso Ubuntu chegou ao destino, mas a aplicação ficou pendente de recuperação. Para Debian 8/9, a sequência acima é a referência para planejamento, não uma garantia de upgrade bem-sucedido.

---

#### 2 - Espaço em disco insuficiente

Encontramos VMs com falta de espaço para prosseguir. E aqui não adianta olhar somente o disco do S.O. no Portal do Azure! Uma VM pode ter um disco grande e, ainda assim, possuir a partição `/boot` ou `/var` cheia.

**Diagnóstico**

```bash
df -h
df -i
lsblk -f
findmnt
sudo du -sh /var/cache/apt/archives
sudo journalctl --disk-usage
sudo du -xhd1 /var 2>/dev/null
```

O `df -i` vai nos ajudar a descobrir se faltam inodes (espaço para novos arquivos), ainda que existam GBs livres. O `lsblk` e o `findmnt` ajudam a entender quais partições, volumes LVM e sistemas de arquivos estão em uso. Compare o espaço disponível com a estimativa apresentada pelo gerenciador de pacotes, incluindo a instalação do kernel e a geração do initramfs.

**Como resolver?**

Revise o cache APT, os logs e os kernels que não são mais necessários. O `sudo apt clean` remove pacotes baixados do cache, não os pacotes instalados. Para avaliar a remoção de dependências, utilize primeiro `sudo apt -s autoremove`. Só execute a remoção real depois de analisar a lista e preservar um kernel funcional de recuperação.

Se for necessário expandir um disco no Azure, valide o tipo de disco e a configuração da VM. Depois da expansão, talvez seja necessário expandir a partição, o volume LVM e o sistema de arquivos dentro do Linux. O procedimento varia conforme o layout; não há um comando universal. Faça backup antes da alteração.

**Validação:** repita os comandos de capacidade, confira o kernel atual com `uname -r` e garanta que haja espaço também durante a reinicialização. Não tivemos o registro da correção de cada VM; a recomendação é não iniciar o salto enquanto a capacidade continuar insuficiente.

---

#### 3 - do-release-upgrade interrompido por falta de conectividade

Durante um upgrade de Ubuntu 20.04 LTS recebemos as mensagens:

```text
Network is unreachable
Connection timed out
```

A VM não conseguia acessar `archive.ubuntu.com`. Antes de tentarmos o upgrade novamente, vamos validar se existe conectividade da VM com a origem dos pacotes.

```bash
ip addr
ip route
getent hosts archive.ubuntu.com
getent hosts security.ubuntu.com
getent hosts changelogs.ubuntu.com
curl -Iv --connect-timeout 10 https://archive.ubuntu.com
curl -Iv --connect-timeout 10 https://security.ubuntu.com
curl -Iv --connect-timeout 10 https://changelogs.ubuntu.com
```

Para identificar os servidores DNS em uso, consulte `resolvectl status` (quando disponível), `systemd-resolve --status` em versões antigas ou `cat /etc/resolv.conf`. Confira também se existe proxy configurado no APT (`apt-config dump`) ou nas variáveis de ambiente. Não compartilhe a saída contendo credenciais de proxy.

No Portal do Azure, acesse a NIC da VM e valide **Effective security rules** e **Effective routes**. Veja se a rota de saída aponta para a Internet de forma autorizada, para um firewall/NVA ou para outra rede; confirme o mecanismo de saída (NAT Gateway, firewall ou outro) e as regras do firewall corporativo. O [Connection troubleshoot do Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-connectivity-portal) pode auxiliar nessa etapa.

**Como retomar?** Teste o endereço e a porta realmente configurados no APT (nem toda fonte utiliza HTTPS), faça a correção de rede junto aos responsáveis e execute `sudo apt update`. Não desabilite firewall ou inspeção TLS para conseguir seguir com o upgrade. Se já houve instalação parcial, avalie o estado do DPKG conforme o item 7 antes de chamar o atualizador novamente.

**Resultado:** houve interrupção por conectividade; a causa exata da falha de saída e a retomada não foram documentadas nesse caso. O critério para prosseguir é conseguir baixar os índices sem erros e confirmar que o gerenciador de pacotes está íntegro.

---

#### 4 - DNS resolvendo, mas o HTTPS continua bloqueado

Em outra VM, agora com Debian 11, uma alteração temporária no DNS permitiu resolver os nomes dos repositórios. Ainda assim, a conexão via TCP 443 não era estabelecida. A investigação apontou um bloqueio seletivo no acesso à CDN utilizada pelo Debian.

Sabe aquele cenário em que conseguimos resolver o FQDN e logo pensamos que está tudo funcionando? Então, DNS é somente uma parte do caminho!

```bash
getent hosts deb.debian.org
getent hosts security.debian.org
getent hosts cdn-fastly.deb.debian.org
ip route
curl -Iv --connect-timeout 10 https://deb.debian.org
curl -Iv --connect-timeout 10 https://security.debian.org
openssl s_client -connect deb.debian.org:443 -servername deb.debian.org
```

O último comando verifica a negociação TLS com o nome correto do servidor (SNI). Encerre o comando com **CTRL+C** caso fique aguardando resposta. Interprete os resultados da seguinte maneira:

- O `getent` não resolve o nome: investigue DNS;
- O nome resolve, mas a conexão TCP falha: investigue rota, regras de saída, proxy, firewall e microssegmentação;
- O TCP conecta, mas o TLS falha: confira horário, cadeia de certificados, SNI, proxy e política de inspeção;
- O TLS funciona, mas há erro HTTP: confira URL, redirecionamento, autenticação e disponibilidade do repositório.

A ausência de resposta a um ping não é prova de bloqueio do HTTPS. CDNs também podem resolver para endereços diferentes conforme o momento e a localização.

**Como resolver?** Valide as URLs e protocolos usados nas fontes APT e solicite à equipe responsável a liberação específica, inclusive de redirecionamentos necessários. A porta 443 era necessária nesse caso; isso não significa que toda configuração APT deva usar essa porta. Não fixe um IP da CDN nem modifique o DNS corporativo de forma permanente para contornar a política de segurança.

**Resultado:** a resolução de nomes foi recuperada, mas o bloqueio de HTTPS exigia ajuste de rede. Não houve confirmação da liberação definitiva. Retome somente quando `apt update` funcionar com as fontes necessárias.

---

#### 5 - A VM está na versão correta, mas os repositórios não!

Em uma VM Debian 13 (Trixie), os repositórios oficiais do Debian funcionavam, porém havia um repositório configurado para Debian 12 (Bookworm) em `packages.microsoft.com`. A falha foi observada nos logs da extensão de atualização Linux do Azure.

O APT consulta todas as fontes habilitadas. Além do `/etc/apt/sources.list`, precisamos conferir os arquivos com extensão `.list` e `.sources`. O formato Deb822 utiliza campos como `URIs:`, `Suites:`, `Components:` e `Signed-By:`.

**Diagnóstico**

```bash
cat /etc/os-release
grep -RniE '^[[:space:]]*(deb(-src)?[[:space:]]|URIs:|Suites:|Components:|Signed-By:|Enabled:)' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
apt-cache policy
sudo apt update
```

O `apt update` atualiza os índices locais; não instala pacotes, mas pode identificar repositórios sem acesso, assinaturas inválidas ou metadados de uma release incorreta.

**Como resolver?**

1 - Identifique qual fonte retorna o erro, a aplicação que depende dela e se o fornecedor disponibiliza pacotes para a distribuição e versão de destino.

2 - Faça uma cópia da configuração APT em local protegido, fora de `/etc/apt/sources.list.d/`. Se for um repositório não utilizado ou temporariamente incompatível, desabilite somente a entrada identificada e aprovada: comente a linha correspondente no `.list` ou utilize `Enabled: no` na seção correta de um `.sources`.

3 - Caso o fabricante ofereça fonte compatível, configure-a seguindo a documentação dele, incluindo as chaves. Reexecute `sudo apt update` e revise `apt-cache policy`; se algum pacote crítico depender da fonte antiga, valide a alternativa antes de continuar. Restaure a configuração salva se o ajuste não funcionar e a fonte anterior ainda for necessária e válida.

> Não utilize um sed para substituir bookworm por trixie em todos os arquivos. Isso pode direcionar repositórios de terceiros para caminhos inexistentes ou, pior, selecionar pacotes incompatíveis.
{: .prompt-danger }

**Resultado:** a inconsistência e o repositório com falha foram identificados. Não temos confirmação de que a fonte foi corrigida ou de que o assessment posterior foi concluído. Valide tanto o APT quanto o Azure Update Manager após realizar o ajuste.

---

#### 6 - NO_PUBKEY e assinatura dos repositórios

Durante as atividades também encontramos problemas na validação de chaves GPG. O APT verifica a assinatura dos metadados da origem, que por sua vez contêm os hashes dos índices e dos pacotes. Se o APT apresentar `NO_PUBKEY` ou `EXPKEYSIG`, não ignore a validação!

```bash
date -u
ls -l /etc/apt/keyrings /usr/share/keyrings 2>/dev/null
sudo apt update
```

Confira se o horário está correto, qual repositório apresentou a mensagem e se a chave está instalada, válida e acessível pelo usuário `_apt`. Veja a impressão digital da chave obtida pelo canal oficial do fabricante, antes de confiar nela:

```bash
gpg --show-keys --with-fingerprint chave-do-fornecedor.asc
```

Substitua o nome do arquivo pelo arquivo baixado do fornecedor (em versões antigas do GnuPG, consulte o método suportado nelas) e compare o fingerprint completo com a informação publicada por ele em um canal confiável.

**Como corrigir?** Para as fontes oficiais, revise o pacote de keyring da distribuição usando uma origem confiável. Nas distribuições atuais, utilize o keyring específico recomendado pelo fornecedor (por exemplo em `/etc/apt/keyrings/`, para chaves administradas localmente) e referencie a chave por `signed-by=` na linha do `.list` ou `Signed-By:` no Deb822. Chaves ASCII devem usar extensão `.asc` e chaves binárias `.gpg` conforme a versão do APT. Em releases antigas, verifique quais formatos e opções são aceitos.

O ideal é não utilizar `apt-key` em novas configurações de repositórios. Também não recomendo `trusted=yes`, `--allow-unauthenticated` ou desabilitar a verificação de segurança para terminar o upgrade. São detalhes que podem comprometer a segurança de toda a VM. [Saiba mais sobre sources.list](https://manpages.debian.org/bookworm/apt/sources.list.5.en.html).

**Validação:** `apt update` deve concluir com todas as fontes necessárias autenticadas. Se a chave não puder ser confirmada, mantenha o upgrade bloqueado. Não foi registrada a correção final dessas ocorrências.

---

#### 7 - DPKG em estado inconsistente

Em um dos cenários a equipe interrompeu a atividade para avaliar o estado do gerenciador de pacotes. Uma instalação interrompida pode deixar pacotes descompactados mas ainda não configurados, dependências quebradas ou scripts de pós-instalação que não terminaram.

**Diagnóstico (sem instalar pacotes)**

```bash
sudo dpkg --audit
sudo apt check
sudo apt-mark showhold
ps -ef | grep -E '[a]pt|[d]pkg|[u]nattended'
sudo tail -n 100 /var/log/dpkg.log
sudo tail -n 100 /var/log/apt/history.log
sudo tail -n 100 /var/log/apt/term.log
```

Se ainda existe um apt/dpkg executando, valide o processo e aguarde seu término. Não remova os arquivos de lock para forçar outra instalação. Os locks existem justamente para evitar que dois processos alterem a mesma base simultaneamente.

**Como recuperar?**

Com o backup preparado, sem processos concorrentes e após investigar o erro original nos logs, podemos tentar configurar os pacotes pendentes. Os comandos a seguir **modificam o sistema** e podem reexecutar scripts ou reiniciar serviços:

```bash
sudo dpkg --configure -a
```

Agora simule uma eventual correção das dependências:

```bash
sudo apt -s --fix-broken install
```

Se a simulação mostrar uma remoção importante, não prossiga. Se a alteração proposta estiver correta e aprovada, execute:

```bash
sudo apt --fix-broken install
```

Use as fontes da release condizente com a etapa em que a atualização foi interrompida. Não misture fontes antigas e novas como tentativa aleatória de resolução.

**Validação:** o `dpkg --audit` deve deixar de apontar pendências e `apt check` não deve retornar dependências quebradas. Se a consistência não for recuperada dentro da janela, preserve os logs e avalie rollback. No caso original, a intervenção foi interrompida e não tivemos registro conclusivo da recuperação.

---

### Durante o upgrade e na reinicialização

#### 8 - Perdi as permissões de sudo!

Em algumas VMs, ao conectarmos novamente via SSH, o usuário utilizado para as atividades passou a solicitar uma senha ao executar comandos administrativos. Um cuidado que precisamos ter está justamente naquele questionamento sobre arquivos de configuração, que vimos no Passo 4.

O `sudoers` define quem pode elevar privilégios, em quais condições e para que comandos. Além do `/etc/sudoers`, algumas configurações utilizam arquivos em `/etc/sudoers.d/`. Substituir a configuração local pela padrão do pacote pode remover permissões que já existiam.

**Diagnóstico**

```bash
whoami
id
sudo -l
sudo visudo -c
sudo ls -la /etc/sudoers.d/
```

Se o próprio sudo não funcionar, os últimos comandos poderão falhar; nesse caso precisaremos de uma sessão root autorizada ou de outro caminho de recuperação. Se o DPKG tiver mantido versões como `.dpkg-old` ou `.dpkg-dist`, compare-as com o arquivo ativo a partir dessa sessão. Não copie uma versão sobre outra sem revisar as regras e inclusões.

**Como recuperar?**

Mantenha a sessão administrativa existente aberta. Com a configuração original preservada, utilize `visudo` para editar o arquivo principal, ou `visudo -f` seguido do caminho do arquivo específico em sudoers.d. Valide a sintaxe com `visudo -c` e abra uma nova sessão para validar as permissões do usuário original (inclusive `sudo -l`); só encerre a sessão de recuperação depois que isso funcionar.

Se não houver conta administrativa válida, utilize o fluxo de recuperação do item 9, em vez de tentar enfraquecer a autenticação do SSH ou conceder sudo irrestrito.

**Resultado:** a perda de elevação foi observada e a substituição de arquivos de configuração foi identificada como um risco. Não comprovamos que essa foi a causa de todos os casos nem temos confirmação de todas as correções.

> Ao receber a pergunta do DPKG, compare a configuração atual com a nova. Preservar a configuração existente (quando apropriado) não dispensa revisar as diferenças e as exigências da nova versão. E lembre-se: conseguir se conectar via SSH não significa que o usuário ainda tenha sudo!
{: .prompt-warning }

---

#### 9 - A VM responde, mas não consigo acessá-la administrativamente

Também tivemos situações em que o acesso privilegiado corporativo não conseguiu se conectar, as credenciais não funcionavam ou o reset via Azure não trouxe o resultado esperado.

Eu começaria pela separação dos sintomas:

| Sintoma | Onde validar primeiro |
| :--- | :--- |
| VM desligada | **Overview > Power state** e Activity Log |
| VM ligada, mas conexão expira | Boot Diagnostics, rede, NSG, UDR, firewall, destino e porta |
| `Connection refused` | Listener SSH, serviço e eventuais regras de rejeição da conexão |
| `Permission denied` | Credenciais, chave, conta, PAM, política de SSH e logs |
| SSH funciona, sudo não | Identidade, grupos e política sudo (item 8) |
| Cofre de acesso falha | Teste autorizado a partir do caminho de acesso e valide a integração com o cofre |

Se houver console autorizado disponível, podemos investigar localmente:

```bash
sudo ss -lntp
sudo sshd -t
systemctl status ssh
sudo journalctl -u ssh -b --no-pager
```

O nome do serviço costuma ser `ssh` em Ubuntu/Debian, podendo variar conforme a imagem; consulte também `sshd` e os logs de autenticação disponíveis. O `sshd -t` verifica a configuração sem reiniciar o serviço.

**Como recuperar o acesso?**

1 - No Portal do Azure valide **VM agent status** e **Extensions + applications**. Se o agente estiver Ready e for aprovada a recuperação de acesso, utilize **Help > Reset password** (VMAccess), com uma conta ou chave prevista no procedimento de emergência.

2 - Se o agente ou a extensão não responder, utilize o **Serial Console**, desde que os requisitos estejam atendidos. O **Run Command** também depende do Guest Agent e da execução de extensões dentro da VM.

3 - Se nenhum deles estiver disponível, trabalhe em um disco de recuperação a partir de um snapshot, como veremos no item 11. Siga o [procedimento de recuperação de acesso da Microsoft](https://learn.microsoft.com/pt-br/troubleshoot/azure/virtual-machines/linux/reset-password).

**Resultado:** o reset pelo Azure não resolveu alguns dos casos observados. Não foi comprovado um único motivo para as falhas de acesso. Valide uma nova sessão autorizada e a elevação de privilégios antes de retomar a manutenção. Remova as credenciais de emergência temporárias conforme a política.

---

#### 10 - Azure Serial Console estava desabilitado

Em uma VM Debian 11, o sistema ficou parado durante a inicialização aguardando uma interação (pressionar Enter). Ao tentar acessar a máquina, encontramos outro impedimento: o Serial Console estava desabilitado. Não conseguimos interagir com a máquina durante aquela janela.

**O que eu sugiro validar ANTES do upgrade:**

- A VM possui **Boot diagnostics** habilitado (em **Help > Boot diagnostics**, configure em Settings se necessário);
- O acesso ao Serial Console está permitido na Subscription e o operador possui as permissões necessárias;
- A imagem está configurada para comunicação pela porta serial `ttyS0` e disponibiliza um console de login;
- Existe uma conta local com senha autorizada para recuperação (com as permissões administrativas previstas), além do acesso por SSH;
- O navegador consegue abrir **Help > Serial console** e a autenticação foi testada;
- Existe um plano alternativo, caso tanto o console quanto o agente fiquem indisponíveis.

Em uma VM acessível, confira:

```bash
cat /proc/cmdline
systemctl status serial-getty@ttyS0.service
```

Se for necessário alterar parâmetros de console no GRUB ou habilitar o getty, siga o procedimento apropriado para a distribuição em [Azure Serial Console para Linux](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/serial-console-linux). Alterações de boot podem impedir o próximo boot; teste com rollback pronto.

**Resultado:** nessa janela a intervenção não foi possível. Não tivemos confirmação de recuperação via console. O Serial Console é independente da rede do guest, mas ainda depende dos pré-requisitos da plataforma e de uma configuração de console funcional no Linux.

---

#### 11 - Debian 10 não inicializa após o reboot

Em um upgrade a partir de Debian 10, encontramos uma falha durante a inicialização, com mensagens recorrentes relacionadas a uma interface entrando em modo promíscuo. Tentamos investigar o estado da máquina, o Boot Diagnostics, Run Command e o SSH. O Run Command não forneceu retorno útil e o Serial Console estava indisponível.

**Diagnóstico**

Antes de tudo, acesse a VM no Portal do Azure e, em **Boot diagnostics**, consulte o screenshot e o serial log. Identifique até qual etapa o sistema chegou:

- GRUB: carregamento do bootloader e seleção do kernel;
- Kernel e initramfs: carregamento de drivers e identificação do disco/volume raiz;
- Montagem dos sistemas de arquivos: confira UUIDs, LVM e `/etc/fstab`;
- systemd: inicialização das unidades, rede e serviços do sistema.

Se houver acesso ao console ou a algum ambiente de recuperação, podemos levantar mais informações:

```bash
uname -r
lsblk -f
cat /etc/fstab
ip addr
ip route
systemctl --failed
systemctl status systemd-networkd
journalctl -b -p err
journalctl -u ssh -b
```

O `systemd-networkd` não é o gerenciador de rede de todas as imagens. Ubuntu pode utilizar Netplan com diferentes backends, e Debian pode utilizar ifupdown ou NetworkManager. Confirme o serviço ativo antes de modificar a rede. Se os logs persistirem entre boots, `journalctl -b -1` também pode ajudar.

**Como recuperamos?**

Nesse caso precisávamos retornar ao estado anterior, então restauramos um snapshot. A VM voltou a ficar ligada, porém ainda apresentava `Connection refused` no SSH. O acesso administrativo foi restabelecido posteriormente, conforme o item 12.

Se o objetivo for investigar ou corrigir o boot antes de realizar o rollback, temos outra opção no Azure:

1 - Desaloque a VM conforme a janela aprovada. Em **Disks**, selecione o OS Disk e crie um snapshot para preservar o estado com falha.

2 - A partir do snapshot, crie um managed disk compatível com a VM (região, zona quando aplicável, criptografia e demais características). Anexe a cópia como data disk em uma VM auxiliar de recuperação Linux.

3 - Na VM auxiliar identifique o disco com `lsblk -f`, antes de montar qualquer volume. Comece pela inspeção sem escrita, com método apropriado ao sistema de arquivos. Em discos LVM ou criptografados, tome cuidado com nomes/UUIDs duplicados e chaves. Não execute fsck em volumes montados.

4 - Investigue as configurações e os logs da instalação original (não os da VM auxiliar). Se houver confirmação de corrupção, erro no fstab, no initramfs ou no GRUB, aplique a correção específica na cópia, de acordo com o modo de boot BIOS/UEFI, a distribuição e o layout dos volumes. Não execute comandos genéricos de reinstalação de GRUB/geração de initramfs na VM auxiliar sem preparar corretamente o ambiente de recuperação.

5 - Desmonte os volumes e desanexe o disco reparado da VM auxiliar. Na VM original, pelo menu **Disks > Swap OS disk**, selecione o disco compatível, siga a confirmação e inicialize. Preserve o disco anterior. A Microsoft descreve essas etapas [neste procedimento de recuperação](https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-recovery-disks-portal-linux).

**Resultado:** o rollback foi necessário, e a recuperação de acesso exigiu uma etapa adicional. Não comprovamos que o modo promíscuo foi a causa-raiz da falha de boot; as mensagens da interface eram um sintoma observado.

> Sem um método de recuperação validado, não espere chegar na primeira reinicialização para decidir como recuperar a VM.
{: .prompt-warning }

---

#### 12 - Restaurei o snapshot, mas a VM continua sem acesso

Dando sequência ao caso anterior, apesar de voltarmos o snapshot e termos a VM em execução, inicialmente não conseguimos conectar via SSH. Também ocorreram falhas no acesso privilegiado em outras máquinas.

Quando falamos em rollback no Azure, podemos criar um disco a partir do snapshot anterior e substituir o OS Disk da VM conforme o procedimento do item 11. Se a aplicação utiliza discos de dados, o ponto de recuperação deles precisa ser compatível com o S.O. e com os dados persistentes. Combine o plano de recuperação com o responsável pela aplicação. Voltar apenas o disco do S.O. pode deixar uma aplicação ou banco inconsistente.

**O que precisamos validar após o rollback?**

```bash
cat /etc/os-release
uname -r
lsblk -f
findmnt
ip addr
ip route
systemctl --failed
sudo ss -lntp
sudo -l
```

Se ainda não houver SSH, comece pelo Boot Diagnostics, use o console ou a alternativa de recuperação descrita anteriormente. Valide as regras de rede, o serviço SSH e se a autenticação funciona pelo mesmo caminho autorizado usado antes da intervenção. Não atribua o bloqueio ao agente de segurança sem evidência.

Confirme também os dados montados, o backup, os agentes e o estado real das aplicações. Verifique alterações realizadas depois do snapshot que poderiam ser perdidas; não execute um downgrade de pacotes como se fosse um rollback.

**Resultado:** no caso Debian 10, restabelecemos o acesso posteriormente ao rollback. Não temos a confirmação de qual ajuste específico recuperou o SSH nem evidência de homologação de todas as aplicações. Por isso, diferencio VM ligada de ambiente recuperado.

---

### Compatibilidade com aplicações e com o Azure

#### 13 - PostgreSQL 12 x Ubuntu 24.04

Em uma VM que utilizava PostgreSQL 12, conseguimos avançar até Ubuntu 22.04.5 LTS. O próximo salto foi interrompido pois o procedimento pretendido poderia remover componentes da instalação atual do PostgreSQL.

O PostgreSQL 12 já encerrou seu ciclo de suporte pela comunidade em novembro de 2024. Isso exige ainda mais cuidado, não quer dizer que toda instalação funcione da mesma forma nem que reinstalar uma versão nova resolva o problema.

**Diagnóstico**

```bash
psql --version
pg_lsclusters
apt-cache policy postgresql postgresql-12
dpkg -l 'postgresql*'
systemctl status postgresql
```

O `psql --version` informa a versão do cliente. Para conferir o servidor, consulte `SHOW server_version;` em uma sessão autorizada do banco. O `pg_lsclusters` está disponível quando são utilizados os componentes de gerenciamento de clusters do Debian/Ubuntu. Valide também extensões, tablespaces, bibliotecas, drivers, replicação e a versão de cada cluster.

**Como seguir?** Confira [os pacotes disponíveis para Ubuntu no PGDG](https://www.postgresql.org/download/linux/ubuntu/) e o [ciclo de suporte do PostgreSQL](https://www.postgresql.org/support/versioning/). A equipe que administra o banco precisa definir uma versão de destino suportada pela aplicação, planejar backup lógico e/ou físico consistente, testar a restauração e escolher entre migração lógica ou [pg_upgrade](https://www.postgresql.org/docs/current/pgupgrade.html). O pg_upgrade possui pré-requisitos próprios, como binários de origem e destino e extensões compatíveis. O `pg_upgrade --check` só deve ser executado no ambiente preparado para a migração.

Não permita que a remoção de um pacote DB seja aceita no upgrade do S.O. apenas para avançar. Homologue conexão da aplicação, consultas, integridade dos dados e operações de leitura/escrita antes de mudar o S.O. novamente. O rollback precisa incluir o estado consistente do banco.

**Resultado:** permanecemos no Ubuntu 22.04.5 LTS, aguardando avaliação do banco e da aplicação. Não houve upgrade do PostgreSQL confirmado nesse caso.

---

#### 14 - RabbitMQ: cuidado com as feature flags!

Em outra VM permanecemos no Ubuntu 22.04.5 LTS devido à versão do RabbitMQ. Havia risco de que o caminho pretendido não atendesse aos requisitos das feature flags e o serviço não inicializasse na nova versão.

O RabbitMQ depende do Erlang/OTP e utiliza feature flags para controlar funcionalidades e mudanças em dados internos. Habilitar uma flag pode impedir o retorno a versões antigas. Antes de mexer nos pacotes, levante o estado:

```bash
sudo rabbitmqctl status
sudo rabbitmqctl list_feature_flags
sudo rabbitmq-plugins list
sudo rabbitmqctl cluster_status
systemctl status rabbitmq-server
```

Os comandos e as opções disponíveis variam conforme a versão. Confira a [documentação de feature flags](https://www.rabbitmq.com/docs/feature-flags), a [compatibilidade com Erlang](https://www.rabbitmq.com/docs/which-erlang) e o [caminho de upgrade](https://www.rabbitmq.com/docs/upgrade) para as versões instaladas e pretendidas.

**Como seguir?** Com a equipe da aplicação, identifique plugins, tipos de filas, cluster, mensagens persistentes e clientes. Planeje backup de definições e dos dados (exportar definições não preserva mensagens), teste a recuperação e defina se o broker será atualizado sequencialmente ou migrado para um ambiente novo. Habilite apenas as flags estáveis exigidas pela etapa de upgrade documentada e homologada, não todas indiscriminadamente.

Para validar, confirme a saúde do cluster, filas, persistência e a capacidade de publicar e consumir mensagens usando uma fila de teste autorizada.

**Resultado:** o salto para Ubuntu 24.04 foi bloqueado antes de avançar. Não temos evidência de que o RabbitMQ tenha sido atualizado ou que as flags tenham sido alteradas.

---

#### 15 - Docker não inicializa após o upgrade para Ubuntu 24.04

Lembra daquela VM de Ubuntu legado que mencionamos no item 1? Conseguimos concluir o upgrade do S.O. para Ubuntu 24.04.5 LTS, porém o Docker apresentou falha ao inicializar.

**Diagnóstico**

```bash
docker version
docker info
systemctl status docker
sudo journalctl -u docker -b --no-pager
systemctl status containerd
sudo journalctl -u containerd -b --no-pager
docker ps -a
dpkg -l 'docker*' 'containerd*' 'runc*'
```

Os comandos que consultam o daemon podem falhar se ele estiver parado; execute-os com uma conta autorizada. Verifique as versões do Docker Engine, containerd e runc e suas fontes APT, além da compatibilidade com o kernel, cgroups, OverlayFS e driver de armazenamento. Investigue a rede dos containers e eventuais configurações em `/etc/docker/daemon.json`. Não sabemos qual deles provocou a falha nessa máquina.

**Como seguir?** Primeiro preserve os volumes, bind mounts, configurações, imagens necessárias e o diretório de dados real do Docker. A equipe responsável precisa avaliar a compatibilidade, corrigir o componente que os logs apontarem e validar o serviço. Consulte o [procedimento oficial de instalação para Ubuntu](https://docs.docker.com/engine/install/ubuntu/) e as orientações de diagnóstico do fabricante.

> Não saia removendo o Docker, o containerd ou o conteúdo de /var/lib/docker! Uma reinstalação não garante a recuperação das aplicações. Uma remoção indiscriminada pode comprometer seus dados.
{: .prompt-danger }

Após a correção, valide `docker info`, `docker ps -a`, health checks, redes e volumes de cada aplicação. Se o prazo da janela acabar sem recuperação, avalie o retorno aos discos anteriores com os dados consistentes.

**Resultado:** o upgrade do S.O. foi concluído, mas a recuperação do Docker ficou pendente de validação pela equipe de aplicação. O snapshot anterior foi preservado. Não temos confirmação de que os containers voltaram a operar.

---

#### 16 - Nexus Repository e Debian 13

Em uma VM legada que executava Nexus, chegamos ao Debian 12. O próximo salto foi interrompido devido à compatibilidade da versão do Nexus existente com o destino pretendido.

**O que precisamos validar?**

```bash
cat /etc/os-release
java -version
systemctl list-units --type=service --all | grep -i nexus
```

O Nexus pode não estar instalado como um serviço chamado nexus, e algumas versões utilizam uma JVM fornecida com a aplicação. Por isso valide a versão do produto, o Java efetivamente utilizado pelo processo, as bibliotecas, plugins e o estado dos repositórios pela administração do Nexus. Confira os [requisitos da Sonatype](https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html) para a versão que será utilizada, inclusive a matriz Java.

A partir daí temos quatro possibilidades:

1. Permanecer temporariamente no Debian 12, com prazo para adequação, se o suporte e a segurança permitirem;
2. Atualizar o Nexus e suas dependências antes do S.O.;
3. Subir uma nova VM e realizar a migração do Nexus;
4. Revisar a arquitetura do serviço, caso a instalação atual não atenda mais aos requisitos.

Independentemente da escolha, preserve o banco/configuração e os blob stores, diretórios de dados e componentes associados com um backup consistente conforme a versão do produto. Teste o acesso aos repositórios, download/publicação de artefatos autorizados e integridade antes de desativar o ambiente anterior.

**Resultado:** paramos no Debian 12 para evitar avançar com uma aplicação não homologada. Não significa que o Nexus seja incompatível com Debian 13 em todas as versões.

---

#### 17 - ActiveMQ e dependências legadas

Houve também um cenário identificado já no planejamento: a versão antiga do ActiveMQ estava amarrada ao ambiente Linux utilizado. O upgrade do S.O. foi interrompido até que a equipe de aplicação revisasse a atualização do broker.

**Diagnóstico sugerido**

```bash
java -version
systemctl list-units --type=service --all | grep -Ei 'activemq|artemis'
```

Identifique se é ActiveMQ Classic ou Artemis, a versão instalada e a JVM usada pelo serviço. Confira os arquivos de configuração do broker, bibliotecas, plugins, conectores, protocolos, integrações, autenticação e armazenamento de mensagens (sem expor credenciais). Uma versão nova de Java pode não ser compatível com a instalação antiga e vice-versa.

**Como seguir?** Utilize os requisitos e releases da [documentação do ActiveMQ](https://activemq.apache.org/components/classic/download/) para Classic (ou a documentação específica do Artemis quando aplicável). Avalie com a equipe se o caminho será uma atualização sequencial do broker ou migração para instalação nova. Preserve configurações, armazenamento de mensagens e dependências com backup consistente, teste a recuperação e valide consumidores, produtores e persistência.

**Resultado:** o avanço ficou bloqueado até avaliação da aplicação. Não tivemos registro de um upgrade concluído do ActiveMQ. É uma situação em que tentar resolver somente na infraestrutura não é a melhor estratégia.

---

#### 18 - Meu Linux está atualizado, mas e o Azure Update Manager?

Durante testes com imagens Debian 12 observamos VMs que não reportavam corretamente o estado do agente ao Azure, mesmo após revisar pacotes relacionados ao waagent. Também encontramos máquinas Linux sem dados de assessment.

Aqui precisamos diferenciar o estado do S.O. dentro da VM, o status do Azure Linux Agent (Guest Agent), as extensões e o que é exibido no Portal. A imagem de origem cadastrada no Azure não necessariamente muda com um upgrade feito dentro do guest.

**Diagnóstico**

```bash
cat /etc/os-release
uname -r
waagent -version
systemctl status walinuxagent
sudo journalctl -u walinuxagent -b --no-pager
python3 --version
sudo tail -n 100 /var/log/waagent.log
sudo ls -la /var/log/azure/
sudo ls -la /var/log/azure/Microsoft.CPlat.Core.LinuxPatchExtension/
```

Confirme o nome do serviço na imagem (por exemplo `walinuxagent` ou `waagent`). Nem toda imagem possui a mesma instalação ou dependências; a ausência de Python em uma imagem específica não significa que todas as imagens Debian 12 venham sem Python. Revise a dependência exigida pela versão do agente. Confira também a comunicação com a plataforma Azure, incluindo o [IP virtual público do WireServer (168.63.129.16)](https://learn.microsoft.com/en-us/azure/virtual-network/what-is-ip-address-168-63-129-16) (TCP 80 e 32526 para o agente) e os demais requisitos do agente, sem alterar as regras de segurança indiscriminadamente.

No Azure Update Manager, a extensão `Microsoft.CPlat.Core.LinuxPatchExtension` utiliza o gerenciador de pacotes da VM. Veja os logs descritos na [documentação de troubleshooting](https://learn.microsoft.com/en-us/azure/update-manager/troubleshoot), inclusive os arquivos `*.core.log` e `*.ext.log` dentro de `/var/log/azure/Microsoft.CPlat.Core.LinuxPatchExtension/` (se a extensão já tiver sido acionada). Compare o erro com `apt update` e veja se todos os repositórios necessários funcionam.

**E qual versão do Debian devo utilizar?**

Em determinados ambientes não produtivos utilizamos Debian 13; em algumas máquinas de produção definimos Debian 12 como destino por restrições operacionais e compatibilidade. Não tome essa decisão apenas pelo número da versão.

Consultei a [matriz de suporte do Azure Update Manager](https://learn.microsoft.com/en-us/azure/update-manager/support-matrix-updates) em 30/12/2026. Ela lista imagens específicas de Debian 12 do Marketplace, mas não encontrei Debian 13 nas listas de suporte consultadas. Atenção: a lista de distribuições Linux para **custom images** é diferente (nela o Debian aparece nas versões 10 e 11). E o Debian 13 consta entre as [distribuições reconhecidas no Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/endorsed-distros). Uma coisa não é sinônimo da outra!

A matriz distingue imagens Marketplace por Publisher/Offer/SKU, arquiteturas, imagens personalizadas e servidores Azure Arc, e também separa as modalidades de patching. A elegibilidade da imagem original não comprova que a versão instalada após um upgrade in-place tenha suporte para todas as operações. Não estou afirmando que o Debian 13 jamais funcione no Update Manager; valide a documentação vigente e a configuração real da VM antes de decidir.

**Como validar no Portal do Azure:**

1 - Abra a VM e verifique o status do agente em **Overview** e das extensões em **Extensions + applications**.

2 - Acesse **Azure Update Manager > Machines**, selecione a VM e acione **Check for updates** após conferir a elegibilidade e a situação do APT. É uma operação de assessment, que pode atualizar os índices e instalar/acionar a extensão de patch, não um upgrade do S.O.

3 - Acompanhe o resultado, o horário do assessment e os patches encontrados. Se for necessário patching agendado, valide também as configurações e o tipo de operação suportado pela imagem/VM. Não considere falta de dados equivalente a zero updates.

4 - Se o agente ou a extensão estiver com falha, trate primeiro o erro dos logs e siga a [documentação do Azure Linux Agent](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux). Não reinstale ou exclua o agente/extensão automaticamente, pois outras funcionalidades poderão ser impactadas. Teste o assessment novamente após a correção aprovada.

**Resultado:** observamos falta de reporte e de dados de atualização. Não há confirmação de resolução definitiva para todos os casos Debian 12. O upgrade do S.O. só deve ser considerado concluído quando as integrações necessárias, incluindo o Update Manager quando exigido, forem homologadas.

---

## Checklist antes e depois de cada salto

Se eu estivesse realizando essa atividade em dezenas de VMs, eu não acompanharia apenas a versão que aparece no `/etc/os-release`. O inventário precisa informar a versão real (não somente as tags do Azure), o kernel, serviços, aplicações e respectivas dependências, agentes, repositórios, estado, discos, ambiente, criticidade e responsável pela validação.

### Antes de iniciar

- [ ] Registrar a distro atual e a de destino, caminho suportado e compatibilidade da aplicação e dos agentes de segurança/backup/monitoramento;
- [ ] Validar SSH, sudo e alternativa de recuperação pelo Serial Console ou disco auxiliar;
- [ ] Validar interfaces, rota, DNS, proxy, TLS e acesso a todas as fontes APT, NSG, firewall e UDR;
- [ ] Revisar APT, DPKG, GPG, pacotes em hold, serviços e fontes de terceiros;
- [ ] Conferir disco, partições, espaço em /boot, /var e inodes;
- [ ] Validar o backup da aplicação e sua recuperação; criar os snapshots consistentes necessários e identificar o ponto de rollback;
- [ ] Alinhar janela de manutenção, eventuais paradas de serviços e equipe responsável pela homologação;
- [ ] Conferir suporte de OS/imagem no Azure e no Azure Update Manager; evitar concorrência de jobs de patch e outras automações durante a janela.

### Após cada upgrade/reboot

```bash
cat /etc/os-release
uname -r
df -h
df -i
lsblk -f
findmnt
ip addr
ip route
systemctl --failed
sudo -l
sudo dpkg --audit
sudo apt check
```

- [ ] Confirmar a versão esperada e o kernel em uso após reinicialização controlada;
- [ ] Validar sistemas de arquivos, rede, DNS, SSH e sudo pelo caminho habitual;
- [ ] Validar serviços críticos e realizar testes funcionais da aplicação com seu responsável;
- [ ] Revisar repositórios, atualização dos índices, logs e integridade dos pacotes;
- [ ] Validar Guest Agent, extensões, assessment do Azure Update Manager (se aplicável), agentes de segurança e monitoramento;
- [ ] Verificar se o backup está operacional e se foi gerado um novo ponto de recuperação conforme a política;
- [ ] Registrar o resultado, atualizar o inventário e as tags aprovadas, manter o snapshot conforme o prazo de rollback e só então liberar o próximo salto.

> Se qualquer validação crítica falhar, não prossiga para o próximo upgrade! Primeiro precisamos corrigir e testar ou tomar a decisão de retornar ao último ponto de recuperação válido.
{: .prompt-danger }

---

### Matriz de Troubleshooting

Separei também um resumo para ajudar a localizar os cenários acima durante uma janela. Os itens numerados contêm o diagnóstico e o procedimento com mais detalhes.

| Sintoma / bloqueio | S.O. | Investigar | Ação sugerida / risco | Validação |
| :--- | :--- | :--- | :--- | :--- |
| 1 - Origem legada | Ubuntu 16.04 / Debian 8-9 | Ciclo de vida e caminho | Salto validado ou migração; alto | Nova release e serviços |
| 2 - Falta de espaço | Ubuntu/Debian | df, inodes, /boot | Limpeza revisada ou expansão; médio/alto | Capacidade suficiente |
| 3 - Timeout do atualizador | Ubuntu 20.04 | Rota, proxy, fontes APT | Ajustar saída aprovada; médio | apt update sem erros |
| 4 - DNS OK, HTTPS falha | Debian 11 | TCP, TLS, CDN, firewall | Revisar liberação específica; médio | Acesso às fontes |
| 5 - Fonte incompatível | Debian 13 | Codename e pacotes | Corrigir fonte conforme fabricante; médio | APT e assessment |
| 6 - Chave GPG inválida | Ubuntu/Debian | Chave e fingerprint | Keyring oficial; médio | Assinatura válida |
| 7 - DPKG inconsistente | Ubuntu/Debian | Audit e logs | Reparar sem concorrência; alto | Audit e apt check OK |
| 8 - Sem sudo | Ubuntu/Debian | Identidade e sudoers | Recuperar regras autorizadas; alto | Nova sessão com sudo |
| 9 - Sem acesso administrativo | Ubuntu/Debian | SSH, credenciais, agente | Recuperação autorizada; alto | Login e elevação |
| 10 - Console indisponível | Debian 11 | Boot diagnostics e serial | Preparar console/recuperação; alto | Acesso de emergência |
| 11 - Falha de boot | Debian 10 | GRUB, kernel, mounts, logs | Disco auxiliar ou rollback; alto | Boot, acesso e aplicação |
| 12 - SSH falha pós-rollback | Debian 10 / Linux | Estado do disco e serviço SSH | Validar recuperação completa; alto | Acesso, serviços, dados |
| 13 - PostgreSQL 12 | Ubuntu 22.04 | Banco, extensões, pacote | Planejar migração; alto | Banco e aplicação |
| 14 - RabbitMQ | Ubuntu 22.04 | Flags e Erlang | Upgrade/migração da aplicação; alto | Health, filas, mensagens |
| 15 - Docker parado | Ubuntu 24.04 | Daemon, runtime, kernel | Corrigir causa com dados preservados; alto | Containers e aplicação |
| 16 - Nexus legado | Debian 12 | Nexus, JVM e dados | Atualizar ou migrar; alto | Repositórios e artefatos |
| 17 - ActiveMQ legado | Linux legado | Versão, Java e clientes | Avaliar broker antes do S.O.; alto | Produtores/consumidores |
| 18 - Sem dados de updates | Debian 12 / Linux | waagent, APT e extensão | Corrigir causa e avaliar suporte; médio/alto | Assessment recente |

Os níveis de risco acima são indicativos das ações corretivas, não dos comandos de diagnóstico. Cada mudança em produção precisa considerar impacto, janela, aprovação e capacidade de recuperação.

---

### Quando continuar, parar ou criar uma nova VM?

| Situação | Minha recomendação |
| :--- | :--- |
| S.O. de origem íntegro, compatibilidade e recuperação validadas | Prosseguir com o próximo salto |
| Disco cheio, sem sudo, repositórios inacessíveis, console/backup não preparados ou DPKG inconsistente | Não iniciar ou interromper antes de avançar; corrigir a pendência |
| S.O. chegou ao destino intermediário, mas há bloqueio no próximo salto | Permanecer temporariamente, com suporte, aprovação e prazo para adequar |
| Aplicação ou banco incompatível | Planejar atualização/migração da aplicação antes de voltar ao upgrade |
| Falha crítica, sem recuperação dentro da janela | Executar rollback aprovado para um ponto consistente, atento à perda de alterações posteriores |
| Distribuição arquivada, dependências desconhecidas ou seguidas falhas de boot | Avaliar uma nova VM com instalação limpa e migração homologada |

E como eu registraria os resultados? Da seguinte maneira:

- **Concluído:** versão planejada atingida e todas as validações necessárias aprovadas;
- **Concluído com ressalva:** versão intermediária validada e formalmente aceita, destino final pendente;
- **Bloqueado:** impedimento técnico ou operacional que precisa de tratamento;
- **Pendente:** atividade ainda não executada;
- **Rollback realizado:** atualização revertida; registre separadamente se a recuperação funcional foi validada;
- **S.O. atualizado, aplicação pendente:** a versão foi atingida, mas a aplicação ainda necessita de recuperação ou homologação (como no caso do Docker).

O upgrade in-place preserva a instalação existente e pode reduzir o trabalho de migração, mas também carrega dependências e configurações históricas. Em uma nova VM temos a possibilidade de homologar uma base limpa e planejar o cutover da aplicação com o ambiente anterior preservado. Em compensação será necessário migrar dados, configurações, acessos e integrações. Avalie a estratégia antes de iniciar, não somente quando aparecer o primeiro erro.

---

## Artigos

| Nome | Link |
| :---: | :---: |
| Criando snapshots de várias VMs rapidamente | <https://blog.ruizsolutions.online/posts/criando-snapshot-de-vms-atraves-de-tags/> |
| Ubuntu Server - How to upgrade your Ubuntu release | <https://ubuntu.com/server/docs/how-to/software/upgrade-your-release> |
| Ubuntu 24.04 LTS release notes | <https://documentation.ubuntu.com/release-notes/24.04> |
| Ubuntu release cycle | <https://ubuntu.com/about/release-cycle> |
| Debian Releases | <https://www.debian.org/releases> |
| Debian 13 release information | <https://www.debian.org/releases/trixie/> |
| Debian Archive | <https://www.debian.org/distrib/archive> |
| Upgrade Debian 11 para 12 | <https://www.debian.org/releases/bookworm/amd64/release-notes/ch-upgrading.en.html> |
| Upgrade Debian 12 para 13 | <https://www.debian.org/releases/trixie/release-notes/upgrading.en.html> |
| APT: sources.list | <https://manpages.debian.org/bookworm/apt/sources.list.5.en.html> |
| Azure: criação de snapshot | <https://learn.microsoft.com/en-us/azure/virtual-machines/snapshot-copy-managed-disk?tabs=portal> |
| Azure: recuperação de disco Linux | <https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/troubleshoot-recovery-disks-portal-linux> |
| Azure Serial Console para Linux | <https://learn.microsoft.com/en-us/troubleshoot/azure/virtual-machines/linux/serial-console-linux> |
| Azure: recuperação de acesso Linux | <https://learn.microsoft.com/pt-br/troubleshoot/azure/virtual-machines/linux/reset-password> |
| Azure Network Watcher | <https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-connectivity-portal> |
| Azure Linux Agent | <https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/agent-linux> |
| Azure Update Manager: matriz de suporte | <https://learn.microsoft.com/en-us/azure/update-manager/support-matrix-updates> |
| Azure Update Manager: troubleshooting | <https://learn.microsoft.com/en-us/azure/update-manager/troubleshoot> |
| Distribuições Linux reconhecidas no Azure | <https://learn.microsoft.com/en-us/azure/virtual-machines/linux/endorsed-distros> |
| PostgreSQL: versionamento e suporte | <https://www.postgresql.org/support/versioning/> |
| PostgreSQL: pg_upgrade | <https://www.postgresql.org/docs/current/pgupgrade.html> |
| RabbitMQ: upgrade | <https://www.rabbitmq.com/docs/upgrade> |
| RabbitMQ: feature flags | <https://www.rabbitmq.com/docs/feature-flags> |
| Docker Engine: Ubuntu | <https://docs.docker.com/engine/install/ubuntu/> |
| Nexus Repository: requisitos | <https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html> |
| Apache ActiveMQ Classic: versões e Java | <https://activemq.apache.org/components/classic/download/> |

---

## The End!

É isso ai pessoal, finalmente chegamos ao fim de mais um artigo com bastante detalhe técnico.

O que eu queria destacar é que é possível sim realizar o upgrade in-place também para as distribuições de VMs Linux Ubuntu e Debian. Mas eu adiantei que o melhor a se fazer é ir versão a versão.

No laboratório, o caminho que seguimos no Ubuntu foi:

- **18.04 → 20.04 → 22.04 → 24.04** (para quem parte de 16.04, passe primeiro pelo 18.04).

---

E no Debian:

- **10 → 11 → 12 → 13** (ou permaneça no 12 se o próximo salto estiver bloqueado; para origens 8 e 9, valide todos os saltos anteriores).

---

Seguir essa linha de raciocínio torna o upgrade mais previsível. Mas por tudo que vimos nos troubleshootings, a versão do S.O. não conta a história inteira. Valide as aplicações, o acesso administrativo e a integração da VM com o Azure. Se for necessário permanecer em uma versão intermediária ou migrar a aplicação para uma nova VM, não há problema em mudar a estratégia, desde que ela esteja alinhada com os requisitos do ambiente.

Espero que vocês tenham curtido tanto quanto eu curti de produzi-lo. Deixem seus comentários no meu Linkedin sobre o que você achou e se fez sentido! 

Obrigado mais uma vez por me acompanharem até aqui! Nos vemos na próxima!
