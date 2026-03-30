# Diagrama de Casos de Uso

<img width="1680" height="1000" alt="Salgados da Lúcia" src="https://github.com/user-attachments/assets/0518b3fb-83e3-44de-b748-db9e2b0184a6" />

## Especificação dos Casos de Uso

### CSU001 - Cadastrar Cliente

| Identificação | CSU001 - Cadastrar Cliente |
|-------------|-------------|
| Função: | Permitir o cadastro de novos clientes no sistema |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema |
| Pós-Condição: | Cliente cadastrado e disponível no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de cadastro de clientes
    2 - O sistema exibe o formulário de cadastro
    3 - O Ator preenche os dados do cliente (nome, telefone, endereço, e-mail)
    4 - O Ator confirma o cadastro
    5 - O sistema valida os dados e salva o cliente
    6 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator preenche algum campo obrigatório incorretamente ou deixa em branco
    2 - O sistema exibe mensagem de erro indicando o campo inválido
    3 - O Ator corrige os dados e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 3
    1 - O Ator tenta cadastrar um cliente com telefone já existente no sistema
    2 - O sistema exibe mensagem informando que o cliente já está cadastrado
    3 - O Ator cancela ou corrige o telefone e retorna ao passo 4 do fluxo principal

***

### CSU002 - Cadastrar Produto

| Identificação | CSU002 - Cadastrar Produto |
|-------------|-------------|
| Função: | Permitir o cadastro de novos produtos no sistema |
| Atores: | Admin |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema como Admin |
| Pós-Condição: | Produto cadastrado e disponível no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de cadastro de produtos
    2 - O sistema exibe o formulário de cadastro
    3 - O Ator preenche os dados do produto (nome, descrição, preço, quantidade em estoque)
    4 - O Ator confirma o cadastro
    5 - O sistema valida os dados e salva o produto
    6 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator preenche algum campo obrigatório incorretamente ou deixa em branco
    2 - O sistema exibe mensagem de erro indicando o campo inválido
    3 - O Ator corrige os dados e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 3
    1 - O Ator tenta cadastrar um produto com nome já existente no sistema
    2 - O sistema exibe mensagem informando que o produto já está cadastrado
    3 - O Ator cancela ou corrige o nome e retorna ao passo 4 do fluxo principal

***

### CSU003 - Registrar Compras

| Identificação | CSU003 - Registrar Compras |
|-------------|-------------|
| Função: | Permitir o registro de compras de insumos no sistema |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema |
| Pós-Condição: | Compra registrada e disponível no histórico de compras |

#### Fluxo Principal
    1 - O Ator acessa a seção de registro de compras
    2 - O sistema exibe o formulário de registro
    3 - O Ator preenche os dados da compra (insumo, quantidade, valor e data)
    4 - O Ator confirma o registro
    5 - O sistema valida os dados e salva a compra
    6 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator preenche algum campo obrigatório incorretamente ou deixa em branco
    2 - O sistema exibe mensagem de erro indicando o campo inválido
    3 - O Ator corrige os dados e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 4
    1 - O Ator cancela o registro antes de confirmar
    2 - O sistema descarta os dados preenchidos
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

### CSU004 - Registrar Pedidos

| Identificação | CSU004 - Registrar Pedidos |
|-------------|-------------|
| Função: | Permitir o registro de novos pedidos no sistema |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema e cliente cadastrado |
| Pós-Condição: | Pedido registrado com status pendente e disponível no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de registro de pedidos
    2 - O sistema exibe o formulário de registro
    3 - O Ator seleciona o cliente vinculado ao pedido
    4 - O Ator seleciona os produtos e suas respectivas quantidades
    5 - O Ator preenche a data de entrega/retirada e a forma de entrega (entrega ou retirada)
    6 - O Ator seleciona a forma de pagamento (débito, crédito, pix, dinheiro ou transferência)
    7 - O Ator confirma o registro
    8 - O sistema valida os dados, salva o pedido com status pendente e atualiza o estoque
    9 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator não encontra o cliente na lista
    2 - O sistema oferece a opção de cadastrar um novo cliente
    3 - O Ator cadastra o cliente e retorna ao passo 3 do fluxo principal

#### Fluxo Alternativo 2 - Passo 4
    1 - O Ator seleciona uma quantidade maior do que a disponível em estoque
    2 - O sistema exibe mensagem informando que o estoque é insuficiente
    3 - O Ator ajusta a quantidade e retorna ao passo 5 do fluxo principal

#### Fluxo Alternativo 3 - Passo 7
    1 - O Ator cancela o registro antes de confirmar
    2 - O sistema descarta os dados preenchidos
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

### CSU005 - Cadastrar Usuários

| Identificação | CSU005 - Cadastrar Usuários |
|-------------|-------------|
| Função: | Permitir o cadastro de novos usuários no sistema |
| Atores: | Admin |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema como Admin |
| Pós-Condição: | Usuário cadastrado e disponível no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de cadastro de usuários
    2 - O sistema exibe o formulário de cadastro
    3 - O Ator preenche os dados do usuário (nome, e-mail, senha e perfil de acesso)
    4 - O Ator confirma o cadastro
    5 - O sistema valida os dados e salva o usuário
    6 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator preenche algum campo obrigatório incorretamente ou deixa em branco
    2 - O sistema exibe mensagem de erro indicando o campo inválido
    3 - O Ator corrige os dados e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 3
    1 - O Ator tenta cadastrar um usuário com e-mail já existente no sistema
    2 - O sistema exibe mensagem informando que o e-mail já está em uso
    3 - O Ator cancela ou corrige o e-mail e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 3 - Passo 4
    1 - O Ator cancela o cadastro antes de confirmar
    2 - O sistema descarta os dados preenchidos
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

### CSU006 - Fazer Login e Logout

| Identificação | CSU006 - Fazer Login e Logout |
|-------------|-------------|
| Função: | Permitir que o usuário acesse e saia do sistema |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Usuário cadastrado no sistema |
| Pós-Condição: | Usuário autenticado e com acesso ao sistema ou sessão encerrada |

#### Fluxo Principal - Login
    1 - O Ator acessa a tela de login
    2 - O sistema exibe o formulário de login
    3 - O Ator preenche e-mail e senha
    4 - O Ator confirma o login
    5 - O sistema valida as credenciais e inicia a sessão
    6 - O sistema redireciona o Ator para a tela inicial

#### Fluxo Principal - Logout
    1 - O Ator acessa a opção de logout
    2 - O sistema encerra a sessão do Ator
    3 - O sistema redireciona o Ator para a tela de login

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator preenche e-mail ou senha incorretamente
    2 - O sistema exibe mensagem de erro informando credenciais inválidas
    3 - O Ator corrige os dados e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 3
    1 - O Ator deixa e-mail ou senha em branco
    2 - O sistema exibe mensagem de erro indicando o campo obrigatório
    3 - O Ator preenche os dados e retorna ao passo 4 do fluxo principal

***

### CSU007 - Visualizar Histórico de Pedidos

| Identificação | CSU007 - Visualizar Histórico de Pedidos |
|-------------|-------------|
| Função: | Permitir a visualização do histórico de pedidos com filtros |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema |
| Pós-Condição: | Histórico de pedidos exibido conforme filtros aplicados |

#### Fluxo Principal
    1 - O Ator acessa a seção de histórico de pedidos
    2 - O sistema exibe a lista de todos os pedidos
    3 - O Ator aplica filtros desejados (cliente, data fixa ou intervalo, status)
    4 - O sistema exibe os pedidos conforme os filtros aplicados

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator não aplica nenhum filtro
    2 - O sistema exibe todos os pedidos cadastrados sem filtro

#### Fluxo Alternativo 2 - Passo 4
    1 - Nenhum pedido é encontrado com os filtros aplicados
    2 - O sistema exibe mensagem informando que nenhum pedido foi encontrado
    3 - O Ator ajusta os filtros e retorna ao passo 4 do fluxo principal

***

### CSU008 - Visualizar Histórico de Compras

| Identificação | CSU008 - Visualizar Histórico de Compras |
|-------------|-------------|
| Função: | Permitir a visualização do histórico de compras com filtros |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema |
| Pós-Condição: | Histórico de compras exibido conforme filtros aplicados |

#### Fluxo Principal
    1 - O Ator acessa a seção de histórico de compras
    2 - O sistema exibe a lista de todas as compras
    3 - O Ator aplica filtros desejados (data fixa ou intervalo)
    4 - O sistema exibe as compras conforme os filtros aplicados

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator não aplica nenhum filtro
    2 - O sistema exibe todas as compras cadastradas sem filtro

#### Fluxo Alternativo 2 - Passo 4
    1 - Nenhuma compra é encontrada com os filtros aplicados
    2 - O sistema exibe mensagem informando que nenhuma compra foi encontrada
    3 - O Ator ajusta os filtros e retorna ao passo 4 do fluxo principal

***

### CSU009 - Controlar Estoque

| Identificação | CSU009 - Controlar Estoque |
|-------------|-------------|
| Função: | Permitir o controle do estoque de salgados congelados |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema |
| Pós-Condição: | Estoque atualizado e disponível no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de controle de estoque
    2 - O sistema exibe a lista de produtos e suas respectivas quantidades em estoque
    3 - O Ator seleciona o produto que deseja atualizar
    4 - O Ator informa a quantidade a ser adicionada ou removida
    5 - O Ator confirma a atualização
    6 - O sistema valida os dados e atualiza o estoque
    7 - O sistema exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 4
    1 - O Ator informa uma quantidade inválida (negativa ou zero)
    2 - O sistema exibe mensagem de erro indicando o valor inválido
    3 - O Ator corrige a quantidade e retorna ao passo 5 do fluxo principal

#### Fluxo Alternativo 2 - Passo 4
    1 - O Ator tenta remover uma quantidade maior do que a disponível em estoque
    2 - O sistema exibe mensagem informando que o estoque é insuficiente
    3 - O Ator ajusta a quantidade e retorna ao passo 5 do fluxo principal

#### Fluxo Alternativo 3 - Passo 5
    1 - O Ator cancela a atualização antes de confirmar
    2 - O sistema descarta os dados preenchidos
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

### CSU010 - Visualizar/Gerar Relatórios

| Identificação | CSU010 - Visualizar/Gerar Relatórios |
|-------------|-------------|
| Função: | Permitir a visualização e exportação de relatórios do sistema |
| Atores: | Admin |
| Prioridade:| Média |
| Pré-Condição: | Ator estar autenticado no sistema como Admin |
| Pós-Condição: | Relatório exibido na tela ou exportado em Excel ou PDF |

#### Fluxo Principal
    1 - O Ator acessa a seção de relatórios
    2 - O sistema exibe as opções de relatórios disponíveis (produto mais vendido e faturamento)
    3 - O Ator seleciona o relatório desejado
    4 - O Ator aplica os filtros desejados (data fixa ou intervalo)
    5 - O sistema processa e exibe o relatório na tela

#### Fluxo Alternativo 1 - Passo 4
    1 - O Ator não aplica nenhum filtro
    2 - O sistema exibe o relatório com todos os dados disponíveis sem filtro

#### Fluxo Alternativo 2 - Passo 5
    1 - O Ator opta por exportar o relatório
    2 - O sistema exibe as opções de exportação (Excel ou PDF)
    3 - O Ator seleciona o formato desejado
    4 - O sistema gera e realiza o download do arquivo

#### Fluxo Alternativo 3 - Passo 5
    1 - Nenhum dado é encontrado com os filtros aplicados
    2 - O sistema exibe mensagem informando que não há dados para o período selecionado
    3 - O Ator ajusta os filtros e retorna ao passo 5 do fluxo principal

***

### CSU011 - Controlar Pedidos

| Identificação | CSU011 - Controlar Pedidos |
|-------------|-------------|
| Função: | Permitir o controle e atualização do status dos pedidos |
| Atores: | Admin, Funcionário |
| Prioridade:| Alta |
| Pré-Condição: | Ator estar autenticado no sistema e pedido cadastrado |
| Pós-Condição: | Status do pedido atualizado no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de controle de pedidos
    2 - O sistema exibe a lista de pedidos com o status "Em Andamento"
    3 - O Ator seleciona o pedido que deseja atualizar
    4 - O sistema exibe os detalhes do pedido
    5 - O Ator atualiza o status do pedido (em andamento → concluído ou em andamento → cancelado)
    6 - O Ator confirma a atualização
    7 - O sistema salva o novo status e exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 2
    1 - O Ator aplica filtros para localizar o pedido (cliente ou data)
    2 - O sistema exibe os pedidos conforme os filtros aplicados
    3 - O Ator seleciona o pedido e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 5
    1 - O Ator tenta retroceder o status do pedido para um status anterior
    2 - O sistema exibe mensagem informando que o status não pode ser revertido
    3 - O Ator cancela ou confirma o status atual e retorna ao passo 6 do fluxo principal

#### Fluxo Alternativo 3 - Passo 6
    1 - O Ator cancela a atualização antes de confirmar
    2 - O sistema descarta a alteração
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

### CSU012 - Controlar Perfis de Acesso de Usuários

| Identificação | CSU012 - Controlar Perfis de Acesso de Usuários |
|-------------|-------------|
| Função: | Permitir o gerenciamento dos perfis de acesso dos usuários no sistema |
| Atores: | Admin |
| Prioridade:| Média |
| Pré-Condição: | Ator estar autenticado no sistema como Admin |
| Pós-Condição: | Perfil de acesso do usuário atualizado no sistema |

#### Fluxo Principal
    1 - O Ator acessa a seção de controle de perfis de acesso
    2 - O sistema exibe a lista de usuários cadastrados e seus respectivos perfis
    3 - O Ator seleciona o usuário que deseja atualizar
    4 - O sistema exibe os detalhes do usuário e seu perfil atual
    5 - O Ator altera o perfil de acesso do usuário (Admin ou Funcionário)
    6 - O Ator confirma a alteração
    7 - O sistema salva o novo perfil e exibe mensagem de sucesso

#### Fluxo Alternativo 1 - Passo 3
    1 - O Ator não encontra o usuário na lista
    2 - O Ator aplica filtros para localizar o usuário (nome ou e-mail)
    3 - O sistema exibe os usuários conforme os filtros aplicados
    4 - O Ator seleciona o usuário e retorna ao passo 4 do fluxo principal

#### Fluxo Alternativo 2 - Passo 5
    1 - O Ator tenta alterar o perfil do único usuário Admin do sistema
    2 - O sistema exibe mensagem informando que deve haver ao menos um Admin no sistema
    3 - O Ator cancela a alteração e retorna ao passo 2 do fluxo principal

#### Fluxo Alternativo 3 - Passo 6
    1 - O Ator cancela a alteração antes de confirmar
    2 - O sistema descarta a alteração
    3 - O sistema retorna para a tela anterior sem salvar nenhuma informação

***

# Diagrama de Classes

```mermaid
classDiagram

    class Cliente {
        -Long id
        -String nome
        -String telefone
        -Endereco endereco
    }

    class Endereco {
        -String logradouro
        -String numero
        -String complemento
        -String bairro
        -String cep
        -String cidade
        -String uf
    }

    class Salgado {
        -Long id
        -String nome
        -String descricao
        -BigDecimal precoCentoCongelado
        -BigDecimal precoCentoProcessado
        -Categoria categoria
        -StatusSalgado status
        +verificarDisponibilidade() boolean
    }

    class ItemPedido {
        -Long id
        -Integer quantidade
        -BigDecimal precoUnitario
        -BigDecimal subTotal
        -TipoPreco tipoPreco
        +calcularPrecos() void
    }

    class Pedido {
        -Long id
        -LocalDate dataPedido
        -LocalDateTime dataEntrega
        -String enderecoEntrega
        -Endereco endereco
        -StatusPedido status
        -TipoEntrega tipoEntrega
        -FormaPagamento formaPagamento
        -BigDecimal valorTotal
        -Usuario usuario
        +gerarData() void
        +resolverEnderecoEntrega() void
        +calcularValorTotal() void
    }

    class Compra {
        -Long id
        -LocalDate dataCompra
        -BigDecimal valorTotal
        -String observacao
        +calcularValorTotal() void
    }

    class ItemCompra {
        -Long id
        -String nome
        -Integer quantidade
        -BigDecimal valorUnitario
        -BigDecimal subTotal
        +calcularSubTotal() void
    }

    class Estoque {
        -Long id
        -Integer quantidade
        +atualizarEstoque(quantidade: Integer) void
        +verificarEstoque() boolean
    }

    class Usuario {
        -Long id
        -String nome
        -String login
        -String senha
        -PerfilUsuario perfil
    }

    class Categoria {
        <<enumeration>>
        FRITO
        ASSADO
    }

    class StatusPedido {
        <<enumeration>>
        EM_ANDAMENTO
        CONCLUIDO
        CANCELADO
    }

    class StatusSalgado {
        <<enumeration>>
        DISPONIVEL
        INDISPONIVEL
    }

    class TipoPreco {
        <<enumeration>>
        CONGELADO
        PROCESSADO
    }

    class TipoEntrega {
        <<enumeration>>
        ENTREGA
        RETIRADA
    }

    class PerfilUsuario {
        <<enumeration>>
        ADMIN
        FUNCIONARIO
    }

    class FormaPagamento {
        <<enumeration>>
        DEBITO
        CREDITO
        PIX
        DINHEIRO
        TRANSFERENCIA
    }

    Cliente "1" --> "0..*" Pedido
    Cliente *-- Endereco
    Pedido "1" --> "1..*" ItemPedido
    Pedido *-- Endereco
    ItemPedido "0..*" --> "1" Salgado
    Salgado "1" --> "1" Estoque
    Compra "1" --> "1..*" ItemCompra
    Usuario "1" --> "0..*" Pedido

    Salgado --> Categoria
    Salgado --> StatusSalgado
    ItemPedido --> TipoPreco
    Pedido --> StatusPedido
    Pedido --> TipoEntrega
    Pedido --> FormaPagamento
    Usuario --> PerfilUsuario
```

# Diagramas de Sequência

-

# Modelos de Banco de Dados

## Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    CLIENTE {
        BIGINT id PK
        VARCHAR nome
        VARCHAR telefone
        BOOLEAN ativo
        VARCHAR logradouro
        VARCHAR numero
        VARCHAR complemento
        VARCHAR bairro
        VARCHAR cep
        VARCHAR cidade
        CHAR uf
    }

    SALGADO {
        BIGINT id PK
        VARCHAR nome
        VARCHAR descricao
        DECIMAL preco_cento_congelado
        DECIMAL preco_cento_processado
        ENUM categoria
        BOOLEAN ativo
    }

    ESTOQUE {
        BIGINT id PK
        BIGINT salgado_id FK
        INT quantidade
    }

    ITEM_PEDIDO {
        BIGINT id PK
        BIGINT pedido_id FK
        BIGINT salgado_id FK
        INT quantidade
        DECIMAL preco_unitario
        DECIMAL sub_total
        ENUM tipo_preco
    }

    PEDIDO {
        BIGINT id PK
        BIGINT cliente_id FK
        BIGINT usuario_id FK
        DATE data_pedido
        DATETIME data_entrega
        VARCHAR endereco_entrega
        VARCHAR logradouro
        VARCHAR numero
        VARCHAR complemento
        VARCHAR bairro
        VARCHAR cep
        VARCHAR cidade
        CHAR uf
        ENUM status
        ENUM tipo_entrega
        ENUM forma_pagamento
        DECIMAL valor_total
    }

    COMPRA {
        BIGINT id PK
        DATE data_compra
        DECIMAL valor_total
        VARCHAR observacao
    }

    ITEM_COMPRA {
        BIGINT id PK
        BIGINT compra_id FK
        VARCHAR nome
        INT quantidade
        DECIMAL valor_unitario
        DECIMAL sub_total
    }

    USUARIO {
        BIGINT id PK
        VARCHAR nome
        VARCHAR login
        VARCHAR senha
        ENUM perfil
        BOOLEAN ativo
    }

    CLIENTE ||--o{ PEDIDO : "realiza"
    USUARIO ||--o{ PEDIDO : "registra"
    PEDIDO ||--|{ ITEM_PEDIDO : "contem"
    SALGADO ||--|{ ITEM_PEDIDO : "compoe"
    SALGADO ||--|| ESTOQUE : "possui"
    COMPRA ||--|{ ITEM_COMPRA : "contem"
```

## Modelo lógico

```mermaid
erDiagram
    CLIENTE {
        BIGINT id PK
        VARCHAR(100) nome
        VARCHAR(20) telefone
        TINYINT(1) ativo
        VARCHAR(150) logradouro
        VARCHAR(10) numero
        VARCHAR(100) complemento
        VARCHAR(100) bairro
        VARCHAR(10) cep
        VARCHAR(100) cidade
        CHAR(2) uf
    }

    SALGADO {
        BIGINT id PK
        VARCHAR(100) nome
        VARCHAR(255) descricao
        DECIMAL(10,2) preco_cento_congelado
        DECIMAL(10,2) preco_cento_processado
        VARCHAR(10) categoria
        TINYINT(1) ativo
    }

    ESTOQUE {
        BIGINT id PK
        BIGINT salgado_id FK
        INT quantidade
    }

    ITEM_PEDIDO {
        BIGINT id PK
        BIGINT pedido_id FK
        BIGINT salgado_id FK
        INT quantidade
        DECIMAL(10,2) preco_unitario
        DECIMAL(10,2) sub_total
        VARCHAR(20) tipo_preco
    }

    PEDIDO {
        BIGINT id PK
        BIGINT cliente_id FK
        BIGINT usuario_id FK
        DATE data_pedido
        DATETIME data_entrega
        VARCHAR(150) logradouro
        VARCHAR(10) numero
        VARCHAR(100) complemento
        VARCHAR(100) bairro
        VARCHAR(10) cep
        VARCHAR(100) cidade
        CHAR(2) uf
        VARCHAR(20) status
        VARCHAR(20) tipo_entrega
        VARCHAR(20) forma_pagamento
        DECIMAL(10,2) valor_total
    }

    COMPRA {
        BIGINT id PK
        DATE data_compra
        DECIMAL(10,2) valor_total
        VARCHAR(255) observacao
    }

    ITEM_COMPRA {
        BIGINT id PK
        BIGINT compra_id FK
        VARCHAR(100) nome
        INT quantidade
        DECIMAL(10,2) valor_unitario
        DECIMAL(10,2) sub_total
    }

    USUARIO {
        BIGINT id PK
        VARCHAR(100) nome
        VARCHAR(50) login
        VARCHAR(255) senha
        VARCHAR(20) perfil
        TINYINT(1) ativo
    }

    CLIENTE ||--o{ PEDIDO : "realiza"
    USUARIO ||--o{ PEDIDO : "registra"
    PEDIDO ||--|{ ITEM_PEDIDO : "contem"
    SALGADO ||--|{ ITEM_PEDIDO : "compoe"
    SALGADO ||--|| ESTOQUE : "possui"
    COMPRA ||--|{ ITEM_COMPRA : "contem"
```

## Modelo Físico

### V1 - Criação da Tabela Usuarios
```sql
CREATE TABLE usuarios (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    login VARCHAR(50) NOT NULL UNIQUE,
    senha VARCHAR(255) NOT NULL,
    perfil VARCHAR(20) NOT NULL
);
```

### V2 - Criação da Tabela Clientes
```sql
CREATE TABLE clientes (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    telefone VARCHAR(20) NOT NULL,
    logradouro VARCHAR(150),
    numero VARCHAR(10),
    complemento VARCHAR(100),
    bairro VARCHAR(100),
    cep VARCHAR(10),
    cidade VARCHAR(100),
    uf CHAR(2)
);
```

### V3 - Criação da Tabela Salgados
```sql
CREATE TABLE salgados (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE,
    descricao VARCHAR(255),
    preco_cento_congelado DECIMAL(10,2),
    preco_cento_processado DECIMAL(10,2),
    categoria VARCHAR(10) NOT NULL,
    ativo TINYINT(1) NOT NULL DEFAULT 1
);
```

### V4 - Criação da Tabela Estoque
```sql
CREATE TABLE estoque (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    salgado_id BIGINT NOT NULL UNIQUE,
    quantidade INT NOT NULL DEFAULT 0,
    CONSTRAINT fk_estoque_salgado FOREIGN KEY (salgado_id) REFERENCES salgados(id)
);
```

### V5 - Criação da Tabela Pedidos
```sql
CREATE TABLE pedidos (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    cliente_id BIGINT NOT NULL,
    usuario_id BIGINT NOT NULL,
    data_pedido DATE NOT NULL,
    data_entrega DATETIME NOT NULL,
    logradouro VARCHAR(150),
    numero VARCHAR(10),
    complemento VARCHAR(100),
    bairro VARCHAR(100),
    cep VARCHAR(10),
    cidade VARCHAR(100),
    uf CHAR(2),
    status VARCHAR(20) NOT NULL,
    tipo_entrega VARCHAR(20) NOT NULL,
    forma_pagamento VARCHAR(20) NOT NULL,
    valor_total DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_pedido_cliente FOREIGN KEY (cliente_id) REFERENCES clientes(id),
    CONSTRAINT fk_pedido_usuario FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);
```

### V6 - Criação da Tabela Itens Pedido
```sql
CREATE TABLE itens_pedido (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    pedido_id BIGINT NOT NULL,
    salgado_id BIGINT NOT NULL,
    quantidade INT NOT NULL,
    preco_unitario DECIMAL(10,2) NOT NULL,
    sub_total DECIMAL(10,2) NOT NULL,
    tipo_preco VARCHAR(20) NOT NULL,
    CONSTRAINT fk_item_pedido_pedido FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
    CONSTRAINT fk_item_pedido_salgado FOREIGN KEY (salgado_id) REFERENCES salgados(id)
);
```

### V7 - Criação da Tabela Compras
```sql
CREATE TABLE compras (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    data_compra DATE NOT NULL,
    valor_total DECIMAL(10,2) NOT NULL,
    observacao VARCHAR(255)
);
```

### V8 - Criação da Tabela Itens Compra
```sql
CREATE TABLE itens_compra (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    compra_id BIGINT NOT NULL,
    nome VARCHAR(100) NOT NULL,
    quantidade INT NOT NULL,
    valor_unitario DECIMAL(10,2) NOT NULL,
    sub_total DECIMAL(10,2) NOT NULL,
    CONSTRAINT fk_item_compra_compra FOREIGN KEY (compra_id) REFERENCES compras(id)
);
```