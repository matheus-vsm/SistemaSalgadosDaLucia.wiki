## Backend
| Tecnologia | Descrição |
|------------|-----------|
| Java | Linguagem de programação |
| Spring Boot | Framework principal do backend |
| Spring Data JPA | Persistência e acesso ao banco de dados |
| Spring Security | Autenticação e controle de acesso |
| Spring Validation | Validação de dados |
| Flyway | Versionamento e migração do banco de dados |
| Lombok | Redução de código boilerplate |
| Swagger/OpenAPI | Documentação da API REST |

## Banco de Dados
| Tecnologia | Descrição |
|------------|-----------|
| MySQL | Banco de dados relacional |

## Frontend
| Tecnologia | Descrição |
|------------|-----------|
| HTML | Estrutura das páginas |
| CSS | Estilização das páginas |
| JavaScript | Linguagem de programação do frontend |
| Angular | Framework para construção da interface |

## Ferramentas
| Tecnologia | Descrição |
|------------|-----------|
| Maven | Gerenciamento de dependências |
| Git/GitHub | Versionamento de código |
| Jira | Gerenciamento do projeto |
| IntelliJ IDEA | IDE principal para desenvolvimento backend |
| Cursor | IDE auxiliar com suporte a IA |
| Docker | Em avaliação para disponibilização do sistema |

## Arquitetura

O projeto segue a **Arquitetura de Pacotes por Funcionalidade (Package by Feature)**, padrão amplamente utilizado no mercado para APIs REST com Spring Boot:

| Camada | Responsabilidade |
|--------|-----------------|
| Controller | Recebe as requisições HTTP e devolve as respostas |
| Service | Contém as regras de negócio da aplicação |
| Repository | Responsável pelo acesso ao banco de dados via JPA |
| Model | Entidades que representam as tabelas do banco de dados |

O frontend React consome a API REST do backend via requisições HTTP (JSON).
```
[React] → HTTP/REST → [Controller] → [Service] → [Repository] → [MySQL]
```

## Estratégia de Deploy

| Componente | Plataforma | Status |
|------------|------------|--------|
| Backend (Spring Boot) | Railway | Em avaliação |
| Frontend (Angular) | Railway | Em avaliação |
| Banco de Dados (MySQL) | Railway | Em avaliação |
| Containerização | Docker | Em avaliação |

> A estratégia de deploy será definida ao final do desenvolvimento, priorizando simplicidade e baixo custo para a fase inicial.