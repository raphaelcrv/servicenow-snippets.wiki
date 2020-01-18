#### Sumário

* [O que é Asset Management](https://github.com/raphaelcrv/servicenow-snippets/wiki/Asset-Management#oque-%C3%A9-asset-management)
* [Overview Asset Management](https://github.com/raphaelcrv/servicenow-snippets/wiki/Asset-Management#overview-asset-management)
* [IT Asset Management no Mobile](https://github.com/raphaelcrv/servicenow-snippets/wiki/Asset-Management#it-asset-management-no-mobile)
* [Gerenciamento das informações do ativo](https://github.com/raphaelcrv/servicenow-snippets/wiki/Asset-Management#gerenciamento-das-informa%C3%A7%C3%B5es-do-ativo)
* [Asset e CI management ](#)
* [Assets Classes](#)
* [Ciclo de vida dos Consumables](#)
* [Criando fixed assets](#)
* [Criar ativos pré alocados ](#)
* [Exemplo do processo para gerenciamento de ativos](#)
* [Transferir pedidos para o gerenciamento de ativos](#)
* [Criar ordem de transferência no gerenciamento de ativos](#)
* [Linha de rastreamento do pedido](#)
* [Stockrooms](#)
* [Stock rules](#)
* [ITSM Software Asset Management ](#)
* [Organization Management ](#)
* [Installed With Model Management](#)
* [Separação por domínio e asset management ](#)

# Oque é Asset Management

A aplicação Asset Management (gerenciamento de ativos) integra os aspectos físico, tecnológico, contratual e financeiro das informações dos ativos.

O objetivo do Asset Management:
* Controle do inventário que é comprado e utilizado
* Redução de custos na compra e gerenciamento de ativos
* Selecionar as ferramentas adequadas para gerenciar dos ativos
* Gerenciar o ciclo de vida do planejamento até a entrega
* Estar de acordo com o compliance, normas e regulações
* Melhorar a experiência dos usuários finais com os serviços de ti
* Criar processos para gerenciar os ativos

As implementações ITAM mais bem sucessididas envolveram uma variedade de pessoas e departamentos, incluindo TI, financeiro, serviços e o usuário final.

Asset management e Configuration Management Database (CMDB) estão relacionados, mas possuem diferentes objetivos. Asset Management foca em rastrear os aspectos financeiros dos ativos da empresa. 
Configuration Management foca em construir e manter um repositório de informações relacionadas a todos os dispositivos da empresa na infraestrutura da ti

#  Asset Management Modulo Overview

O modulo de Gerenciamento de ativos possui widgets mostrando informações sobre itens de configuração por fabricante, computadores por fabricantes, tipo do Configuration Item, e informações sobre o ativo de um fornecedor em especifico, também inclui um widget com relatório mostrando os ativos a serem aposentados na semana, mês e ano.

O modulo overview é um dashboard contendo diversas informações sobre os ativos.

### Roles
Apenas usuários com as roles abaixo possuem acesso ao modulo Overview. Usuários com essas roles podem visualizar a pagina de overview e atualizar, adicionar, deletar e mudar a disposição dos widgets.

* [#admin](#)
* [#asset](#)
* [#sam](#)

### Usando o modulo de Overview do Asset Management

O Modulo de Overview do Asset management mostra diversos widgets de gerenciamentos de ativos.

#### Antes de você começar
Role necessária: asset, sam, ou admin

#### Procedimentos
1. Navegue até **Asset** > **Overview**.
2. Click nos elementos dos relatórios para obter mais informações

**Modulo de overview do Asset Management**
![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/product/asset-management/image/asset-management-overview.png?_LANG=enus)

*Last updated: July 25, 2019*
*Tags: New York, IT Service Management, Asset Management*

# IT Asset Management no Mobile
Com os aplicativos Now Mobile e Agent Mobile é possível visualizar ativos, reportar um incidente sobre um ativo, e descobrir a origem de compra do seu ativo lendo um QR Code.

Usando o Now mobile App possibilita, visualizar asset que são designados para você e [#reportar um incident](#) com seu dispositivo que se encontra com problema. O departamento pode diagnosticar e resolver esses incidentes

Pressione o icone (![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/requests-icon.png?_LANG=enus)) para visualizar os assets que estão atribuídos ao seu usuário.

![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/asset-request.png?_LANG=enus)

Ao pressionar **My Assets**, você pode selecionar qualquer um dos seus assets e criar um incidente.

Com o Agent Mobile App, é possível abrir uma [#ordem de compra](#) e marcar o ativo como recebido.

![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/receive-asset.png?_LANG=enus)

*Last updated: July 25, 2019
Tags: New York, IT Service Management, Asset Management*

# Gerenciamento das informações do ativo
Asset management começa descobrindo informações sobre os ativos que sua organização possui.

Por exemplo:
* Quais ativos a empresa possui?
* Quais dos ativos a empresa aluga ou arrenda?
* Quem é o responsável pelo ativo
* Onde todos os ativos estão localizados
* Quais assets estão sendo utilizados? Qual frequência eles são utilizados?

Na Now Plataform, existem diversos metodos de obter informações sobre os assets. Uma vez que você usou o discovery para identificar os assets, você pode usar ferramentas na aplicação Asset Management. Por exemplo, use o [overview dashboard](#) para visualizar relatórios com o resumo de todos os seus ativos. 

Para visualizar a lista dos ativos em estoque navegue **Inventory Management** > **Stock** > **In Stock**

Ativando a solução [ITSM Software Asset Management](#) você pode fazer o gerenciamento das licenças de software. Por exemplo, você pode [visualizar licenças de softwares que não estão alocadas](#).

Last updated: July 25, 2019
Tags: New York, IT Service Management, Asset Management

# Asset e CI management 
Asset e CI estão conectados entre si, possibilitando desde que configurado a criação de assets automaticamente uma vez que um configuration item é adicionado no cmdb, gerenciamento de consumables e aposentar ativos.

### Relacionamento entre assets e CI
É importante gerenciar o relacionamento entre os ativos e CIs associados. Ativos são rastreados com a aplicação Asset Management, que tem como foco nos aspectos financeiros e propriedade. Configuration Items são armazenados no CMDB, que por sua vez é utilizado para rastrear os itens e tornar os mesmos disponíveis para os usuários.

Quando um asset corresponde a um configuration item, o registro do asset e o registro do configuration item  
se mantem sincronizado através de duas business rules.

* Update CI fields on change (na tabela [alm_asset])
* Update Asset fields on change (na tabela [cmdb_ci])

> Assets e CIs serão mapeados apenas se estiverem mapeados logicamente.

### Asset-CI mapeamento e sincronização

O campo de status de um asset e o campo status de um CI são sincronizados quando as atualizações são feitas através de uma trigger garantindo a mesma informação no formulário correspondente, garantindo consistência nos relatórios.

> **Note:** A Now Platform sincroniza atualizações entre assets e configuration items apenas se o asset e o CI estiverem amarrados através de um product model.

O digrama ilustra o conceito Asset-CI de mapeamento e sincronização.

**Asset-CI mapeamento e sincronização: Overview**

![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/product/asset-management/image/AssetCImapsync.png?_LANG=enus)


A sincronização e o mapeamento é baseado nos seguintes fatores:

* O status do asset e do CI não são mapeados de um para um; são mapeados de uma forma lógica contrapartida de acordo com a outra tabela. Por exemplo, para um hardware asset que tem o campo state alterado no gerenciamento de ativos para In-Stock - Pending disposal, o CI correspondente vai ser alterado para In Disposition com nenhum Sub State

* A sincronização acontece através do campo state do asset e dos seguintes campos do CI:
  * campo Install status: install status não possui um substatus e deve ser usado para non-hardware Cis.
  * campos Hardware Status e Sub status: Hardware status é visível apenas para o Hardware CI
* Realize mudanças atualizando o state no formulário de Asset. A sincronização Asset-CI pode ocorrer das seguintes formas:
  * Sincronização do Asset para o CI: Altera para o status do asset atualizando logicamente os CI's mapeados install Status ou Hardware Status e sub status
  * CI -> Asset : Altera para os CI's Install Status ou Hardware Status atualizando logicamente os asset's states e sub states mapeados
* Para um Hardware CI do CMDB, se o Hardware status e Install Status de ambos forem atualizados, o Hardware Status alterado é considerado para mapear o state do asset correspondente.
* CI's install Status e Hardware Status trabalham independente. Não existe correlação entre eles. A mudança do CI's Hardware Status não altera CI's Install Status e vice e versa. Para evitar confusão, mantenha ambos os status para o CMDB Ci Hardware não é recomendado.

# Lista de campos sincronizados entre Asset e CI
Quando modificados qualquer um dos campos abaixo no asset or CI, o mesmo campo no registro correspondente da outra tabela é atualizado automaticamente ( Com excessão do campo custo, que é uma informação do tipo read-only na tabela de CI

Segue a lista com todos os campos que são sincronizados:
* Asset tag
* Assigned
* Assigned to
* Checked in
* Checked out
* Company
* cost (Sincroniza apenas em uma direção: asset -> CI)
* Cost center
* Delivery date
* Departament
* Due in
* Due
* GL account
* install date
* Invoice number
* Justification
* Leased id
* Location
* Managed By
* Model
* Order date
* Order Received
* Ordered
* Owned by
* PO number
* Purchase date
* Purchased
* Serial number
* Support group
* Supported by
* Vendor
* Warranty expiration

# Criar Assets
Você pode criar hardware, licença de software, consumable, licença, e facility assets.

#### Antes de começar
Role necessária: asset

#### Procedimento
1. Navegue para Asset > Portfolios > All Assets.
2. Click New.
3. Preencha os campos.

#### Campos do registro Asset

| Campo        | Descrição    |       
| ------------- |:-------------:| 
| Display Name |  Nome do asset que vai aparecer na listagem de registros é automaticamente definido quando o Asset é criado, baseado na tag do asset e nos campos do modelo     | 
| Model Category | Grupo de modelo do asset. Baseado no modelo da categoria selecionada, o Asset pode ser vinculado a um configuration item |
| Model | Especifique o modelo do produto do asset |
| Configuration Item | CI é criado automaticamente. Quando o asset é criado. O nome que aparece nesse campo é baseado no **Model Category**, **Category** e **Model**. Clique no icone de referência para visualizar o item de configuração e os detalhes herdados do asset record. |
| Quantity | Representa a quantidade de ativos. Um ativo sempre tem uma quantidade de um ou mais. Quando tiver mais de uma unidade. * Se for um consumable. A Quantidade irrestrita porque consumables são rastreados em grupos * Se for um pre-allocated. Quantidade é irrestrita quando o **Model Category** e **Model** São definidos e Substate é definido para Pre-allocated * Quando não tem model e não possui model category |

| General       | |
| ------------- |:-------------:| 
| Asset tag | Numero alfa numerico para ajudar a empresa a indentificar os ativos |
| State | Status atual do Asset  |
| Stockroom | Estoque atual que o asset se encontra fisicamente |
| Reserved for | Pessoa a qual solicitou o asset. Este campo é visível quando o state do asset é **On Order** |
| Assigned to | Pessoa usando ou responsavel pelo item. Este campo é visivel quando o state do asset é **In Use** |
| Managed By | Pessoa que gerencia o asset. Pode ser diferente do campo **Owned by** |
| Owned by | Pessoa que possui a propriedade do asset. Este campo pode ser diferente do **Managed By** |
| Parent | asset pai do asset. Exemplo, um monitor ou um periférico pode ter uma estação de trabalho como seu pai. Quando uma herança é definida, os campos related to assignment e state do filho são definidos como read-only e populados apenas baseando nos campos do pai, para mais informações, veja [Criando Bundle Models](https://docs.servicenow.com/bundle/newyork-it-service-management/page/product/product-catalog/concept/c_CreatingBundledModels.html) |
| Class | Grupo de ativos, por exemplo, base, hardware, license, ou consumable |
| Serial number | Numero de série do ativo |
| Substate | substate atual do asset. O substate depende do state selecionado. Por exemplo, o state **Retired** contem o **Substate** : **Disposed**, **Sold**,**Donated** e **Vendor Credit**. |
| Location | Localização atual física do asset |
| Departament | Localização atual fisica do asset |
| Company | Companhia ou organização que o ativo pertence |
| Assigned | Date que o ativo vou atribuido ao usuário |
| Installed | Date que o Asset foi instalado |
| Comments | Informações sobre o asset que pode ser util para outros saberem |

# Assets Classes 
As classes padrões para asset são Hardware, Software e consumíveis. Classes genéricas podem ser utilizadas para gerenciar uma variedade de ativos de acordo com a necessidade do negócio

# Ciclo de vida dos Consumables
Consumables são ativos que não são rastreados individualmente, mas existe um grupo para o mesmo modelo

# Criando fixed assets 
Fixed assets são containers com mutiplos ativos, geralmente são rastreados no nível corporativo pelo financeiro ou departamento de contas, mas pode conter ativos de ti como por exemplo hardware e software

# Criar ativos pré alocados 
Um ativo pré alocado existe fisicamente porém não é um passivo financeiro

# Exemplo do processo para gerenciamento de ativos
A melhor formar de gerenciar ativos depende da necessidade do negócio da empresa e como está organizado.

# Transferir pedidos para o gerenciamento de ativos
Pedidos de transferência são para mover ativos entre depósitos da companhia

# Criar ordem de transferência no gerenciamento de ativos
Criar uma ordem de transferência em uma ordem para transferir de uma localização para outra

# Linha de rastreamento do pedido
Uma linha de ordem de transferencia aciona triggers, os status e informações de estoque são afetas e os ativos são atualizados. Consumables e non-consumables são rastreados de formas diferentes.

# Stockrooms
Stockrooms são lugares que os ativos são atribuidos 

# Stock rules
As regras de estoque são definidas quando um ativo em particular chega em um armazém especifico ou atinge um limite especificado, um determinado numero deve ser transferido para outro armazém ou deve ser solicitado uma ordem de compra ao fornecedor.

# ITSM Software Asset Management 
As funcionalidades e recursos do gerenciamento de ativos do conjunto de ITSM podem ser ativados usando um dos plug-ins na tabela de recursos.

# Organization Management 
A aplicação Organization management possibilita de uma maneira simples executar tarefas para gerenciar ativos como atualizar usuários e adicionar fornecedores

# Installed With Model Management
Uma série de tipos de componentes são instalados no Model Management (Gerenciamento de Modelos), uma série de tabelas, roles, UI Polices, scripts includes, client scripts, e business rule são instaladas junto com o Asset Management.

# Separação por domínio e asset management 
Overview sobre separação por dominio e Asset Management. Separação por dominio possibilita você separar os dados, processos e tarefas administrativos em grupos logicos chamados dominios. Você pode controlar diversos aspectos na separação, incluindo quais usuários podem visualizar os dados e acessar.

Guide:
* Asset - Ativo
* Asset Management - Gerenciamento de ativos
* Configuration Item - Item de configuração
onfiguration Management Database (CMDB) estão relacionados, mas possuem diferentes objetivos. Asset Management foca em rastrear os aspectos financeiros dos ativos da empresa. 
Configuration Management foca em construir e manter um repositório de informações relacionadas a todos os dispositivos da empresa na infraestrutura da ti

##  Asset Management Modulo Overview

O modulo de Gerenciamento de ativos possui widgets mostrando informações sobre itens de configuração por fabricante, computadores por fabricantes, tipo do Configuration Item, e informações sobre o ativo de um fornecedor em especifico, também inclui um widget com relatório mostrando os ativos a serem aposentados na semana, mês e ano.

O modulo overview é um dashboard contendo diversas informações sobre os ativos.

### Roles
Apenas usuários com as roles abaixo possuem acesso ao modulo Overview. Usuários com essas roles podem visualizar a pagina de overview e atualizar, adicionar, deletar e mudar a disposição dos widgets.

* [#admin](#)
* [#asset](#)
* [#sam](#)

### Usando o modulo de Overview do Asset Management

O Modulo de Overview do Asset management mostra diversos widgets de gerenciamentos de ativos.

#### Antes de você começar
Role necessária: asset, sam, ou admin

#### Procedimentos
1. Navegue até **Asset** > **Overview**.
2. Click nos elementos dos relatórios para obter mais informações

**Modulo de overview do Asset Management**
![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/product/asset-management/image/asset-management-overview.png?_LANG=enus)

*Last updated: July 25, 2019*
*Tags: New York, IT Service Management, Asset Management*

## IT Asset Management no Mobile
Com os aplicativos Now Mobile e Agent Mobile é possível visualizar ativos, reportar um incidente sobre um ativo, e descobrir a origem de compra do seu ativo lendo um QR Code.

Usando o Now mobile App possibilita, visualizar asset que são designados para você e [#reportar um incident](#) com seu dispositivo que se encontra com problema. O departamento pode diagnosticar e resolver esses incidentes

Pressione o icone (![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/requests-icon.png?_LANG=enus)) para visualizar os assets que estão atribuídos ao seu usuário.

![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/asset-request.png?_LANG=enus)

Ao pressionar **My Assets**, você pode selecionar qualquer um dos seus assets e criar um incidente.

Com o Agent Mobile App, é possível abrir uma [#ordem de compra](#) e marcar o ativo como recebido.

![](https://docs.servicenow.com/bundle/newyork-it-service-management/page/administer/mobile-my-asset/image/receive-asset.png?_LANG=enus)

*Last updated: July 25, 2019
Tags: New York, IT Service Management, Asset Management*

## Gerenciamento das informações do ativo
Asset management começa descobrindo informações sobre os ativos que sua organização possui.

## Asset e CI management 
Asset e CI estão conectados entre si, possibilitando desde que configurado a criação de assets automaticamente uma vez que um configuration item é adicionado no cmdb, gerenciamento de consumables e aposentar ativos.

## Assets Classes 
As classes padrões para asset são Hardware, Software e consumíveis. Classes genéricas podem ser utilizadas para gerenciar uma variedade de ativos de acordo com a necessidade do negócio

## Ciclo de vida dos Consumables
Consumables são ativos que não são rastreados individualmente, mas existe um grupo para o mesmo modelo

## Criando fixed assets 
Fixed assets são containers com mutiplos ativos, geralmente são rastreados no nível corporativo pelo financeiro ou departamento de contas, mas pode conter ativos de ti como por exemplo hardware e software

## Criar ativos pré alocados 
Um ativo pré alocado existe fisicamente porém não é um passivo financeiro

## Exemplo do processo para gerenciamento de ativos
A melhor formar de gerenciar ativos depende da necessidade do negócio da empresa e como está organizado.

## Transferir pedidos para o gerenciamento de ativos
Pedidos de transferência são para mover ativos entre depósitos da companhia

## Criar ordem de transferência no gerenciamento de ativos
Criar uma ordem de transferência em uma ordem para transferir de uma localização para outra

## Linha de rastreamento do pedido
Uma linha de ordem de transferencia aciona triggers, os status e informações de estoque são afetas e os ativos são atualizados. Consumables e non-consumables são rastreados de formas diferentes.

## Stockrooms
Stockrooms são lugares que os ativos são atribuidos 

## Stock rules
As regras de estoque são definidas quando um ativo em particular chega em um armazém especifico ou atinge um limite especificado, um determinado numero deve ser transferido para outro armazém ou deve ser solicitado uma ordem de compra ao fornecedor.

## ITSM Software Asset Management 
As funcionalidades e recursos do gerenciamento de ativos do conjunto de ITSM podem ser ativados usando um dos plug-ins na tabela de recursos.

## Organization Management 
A aplicação Organization management possibilita de uma maneira simples executar tarefas para gerenciar ativos como atualizar usuários e adicionar fornecedores

## Installed With Model Management
Uma série de tipos de componentes são instalados no Model Management (Gerenciamento de Modelos), uma série de tabelas, roles, UI Polices, scripts includes, client scripts, e business rule são instaladas junto com o Asset Management.

## Separação por domínio e asset management 
Overview sobre separação por dominio e Asset Management. Separação por dominio possibilita você separar os dados, processos e tarefas administrativos em grupos logicos chamados dominios. Você pode controlar diversos aspectos na separação, incluindo quais usuários podem visualizar os dados e acessar.

Guide:
* Asset - Ativo
* Asset Management - Gerenciamento de ativos
* Configuration Item - Item de configuração
