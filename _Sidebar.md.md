## 1 ‐ Entendimento do Problema

## 2 - Requisitos

- [1.1 Requisitos Funcionais](#11-requisitos-funcionais)
- [1.2 Requisitos Não Funcionais](#12-requisitos-não-funcionais)

### 1.1 Requisitos Funcionais
#### Definem as funcionalidades do sistema — especificam o que o sistema deve fazer.
- [RF001 - Cadastro de clientes](#rf001---cadastro-de-clientes)
- [RF002 - Cadastro de produtos](#rf002---cadastro-de-produtos)
- [RF003 - Registro de compras](#rf003---registro-de-compras)
- [RF004 - Registro de pedidos](#rf004---registro-de-pedidos)
- [RF005 - Cadastro de usuários](#rf005---cadastro-de-usuários)
- [RF006 - Login e Logout](#rf006---login-e-logout)
- [RF007 - Histórico de pedidos](#rf007---histórico-de-pedidos)
- [RF008 - Filtro de pedidos por cliente, data fixa ou intervalo e status](#rf008---filtro-de-pedidos-por-cliente-data-fixa-ou-intervalo-e-status)
- [RF009 - Histórico de compra](#rf009---histórico-de-compra)
- [RF010 - Filtro de compras por data fixa ou intervalo](#rf010---filtro-de-compras-por-data-fixa-ou-intervalo)
- [RF011 - Controle de estoque](#rf011---controle-de-estoque)
- [RF012 - Relatórios (produto mais vendido, CMV e faturamento)](#rf012---relatórios-produto-mais-vendido-cmv-e-faturamento)
- [RF013 - Exportação de relatórios (Excel e PDF)](#rf013---exportação-de-relatórios-excel-e-pdf)
- [RF014 - Controle de pedidos (status pendente)](#rf014---controle-de-pedidos-status-pendente)
- [RF015 - Registro de formas de pagamento do pedido](#rf015---registro-de-formas-de-pagamento-do-pedido-débito-crédito-pix-transferência-bancária-e-dinheiro)
- [RF016 - Controle de perfis de acesso](#rf016---controle-de-perfis-de-acesso-admin-e-usuário-com-permissões-diferenciadas)

### 1.2 Requisitos Não Funcionais
#### Indicam características de qualidade que o sistema deve possuir e que estão relacionadas às funcionalidades previstas.
- [RNF001 - Segurança](#rnf001---segurança)
- [RNF002 - Autenticação](#rnf002---autenticação)
- [RNF003 - Portabilidade](#rnf003---portabilidade)
- [RNF004 - Exportação](#rnf004---exportação)
- [RNF005 - Usabilidade](#rnf005---usabilidade)
- [RNF006 - Manutenibilidade](#rnf006---manutenibilidade)

## 3 - Modelagens do Sistema (UML)

**[Diagrama de Casos de Uso](#diagrama-de-casos-de-uso)**
- [Especificação dos Casos de Uso](#especificação-dos-casos-de-uso)
  - [CSU001 - Cadastrar Cliente](#csu001---cadastrar-cliente)
  - [CSU002 - Cadastrar Produto](#csu002---cadastrar-produto)
  - [CSU003 - Registrar Compras](#csu003---registrar-compras)
  - [CSU004 - Registrar Pedidos](#csu004---registrar-pedidos)
  - [CSU005 - Cadastrar Usuários](#csu005---cadastrar-usuários)
  - [CSU006 - Fazer Login e Logout](#csu006---fazer-login-e-logout)
  - [CSU007 - Visualizar Histórico de Pedidos](#csu007---visualizar-histórico-de-pedidos)
  - [CSU008 - Visualizar Histórico de Compras](#csu008---visualizar-histórico-de-compras)
  - [CSU009 - Controlar Estoque](#csu009---controlar-estoque)
  - [CSU010 - Visualizar/Gerar Relatórios](#csu010---visualizargerar-relatórios)
  - [CSU011 - Controlar Pedidos](#csu011---controlar-pedidos)
  - [CSU012 - Controlar Perfis de Acesso de Usuários](#csu012---controlar-perfis-de-acesso-de-usuários)

**[Diagrama de Classes](#diagrama-de-classes)**

**[Diagramas de Sequência](#diagramas-de-sequência)**

## 4 - Modelo de Banco de Dados
- [DER](#der)
- [Modelo Lógico](#modelo-lógico)
- [Modelo Físico](#modelo-físico)