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

* [Overview Asset Management](#)
* [Overview Asset Management](#)
* [IT Asset Management no Mobile](#)
* [Gerenciamento das informações do ativo](#)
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

#### [Overview do modulo Asset Management](https://github.com/raphaelcrv/servicenow-snippets/wiki/Asset-Management#overview-do-modulo-asset-management-1)

O modulo de Gerenciamento de ativos possui widgets mostrando informações sobre itens de configuração por fabricante, computadores por fabricantes, tipo do Configuration Item, e informações sobre o ativo de um fornecedor em especifico, também inclui um widget com relatório mostrando os ativos a serem aposentados na semana, mês e ano.

#### IT Asset Management no Mobile
Com os aplicativos Now Mobile e Agent Mobile é possível visualizar ativos, reportar um incidente sobre um ativo, e descobrir a origem de compra do seu ativo lendo um QR Code.

#### Gerenciamento das informações do ativo
Asset management começa descobrindo informações sobre os ativos que sua organização possui.

#### Asset e CI management 
Asset e CI estão conectados entre si, possibilitando desde que configurado a criação de assets automaticamente uma vez que um configuration item é adicionado no cmdb, gerenciamento de consumables e aposentar ativos.

#### Assets Classes
As classes padrões para asset são Hardware, Software e consumíveis. Classes genéricas podem ser utilizadas para gerenciar uma variedade de ativos de acordo com a necessidade do negócio

#### Ciclo de vida dos Consumables
Consumables são assets que não são rastreados individualmente, mas existe um grupo para o mesmo modelo

#### Criando fixed assets
Fixed assets são containers com mutiplos ativos, geralmente são rastreados no nível corporativo pelo financeiro ou departamento de contas, mas pode conter ativos de ti como por exemplo hardware e software

#### Criar ativos pré alocados 
Um ativo pré alocado existe fisicamente porém não é um passivo financeiro

#### Exemplo do processo para gerenciamento de ativos
A melhor formar de gerenciar ativos depende da necessidade do negócio da empresa e como está organizado.

#### Transferir pedidos para o gerenciamento de ativos
Pedidos de transferência são para mover ativos entre depósitos da companhia

#### Criar ordem de transferência no gerenciamento de ativos
Criar uma ordem de transferencia em uma ordem para transferir de uma localização para outra

#### Linha de rastreamento do pedido
Uma linha de ordem de transferencia aciona triggers, os status e informações de estoque são afetas e os ativos são atualizados. Consumables e non-consumables são rastreados de formas diferentes.

#### Stockrooms
Stockrooms são lugares que os ativos são atribuidos 

#### Stock rules
As regras de estoque são definidas quando um ativo em particular chega em um armazém especifico ou atinge um limite especificado, um determinado numero deve ser transferido para outro armazém ou deve ser solicitado uma ordem de compra ao fornecedor.

#### ITSM Software Asset Management 
As funcionalidades e recursos do gerenciamento de ativos do conjunto de ITSM podem ser ativados usando um dos plug-ins na tabela de recursos.

#### Organization Management 
A aplicação Organization management possibilita de uma maneira simples executar tarefas para gerenciar ativos como atualizar usuários e adicionar fornecedores

#### Installed With Model Management
Uma série de tipos de componentes são instalados no Model Management (Gerenciamento de Modelos), uma série de tabelas, roles, UI Polices, scripts includes, client scripts, e business rule são instaladas junto com o Asset Management.

#### Separação por domínio e asset management 
Overview sobre separação por dominio e Asset Management. Separação por dominio possibilita você separar os dados, processos e tarefas administrativos em grupos logicos chamados dominios. Você pode controlar diversos aspectos na separação, incluindo quais usuários podem visualizar os dados e acessar.


## Overview do modulo Asset Management
## IT Asset Management no Mobile
## Gerenciamento das informações do ativo
## Asset e CI management 
## Assets Classes
## Ciclo de vida dos Consumables
## Criando fixed assets
## Criar ativos pré alocados 
## Exemplo do processo para gerenciamento de ativos
## Transferir pedidos para o gerenciamento de ativos
## Criar ordem de transferência no gerenciamento de ativos
## Linha de rastreamento do pedido
## Stockrooms
## Stock rules
## ITSM Software Asset Management 
## Organization Management 
## Installed With Model Management
## Separação por domínio e asset management 


Guide:
* Asset - Ativo
* Asset Management - Gerenciamento de ativos
* Configuration Item - Item de configuração
