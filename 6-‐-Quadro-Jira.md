> Revisão de 04/11/2026, baseada no código [d839002](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/d83900216befc41039b6525fe7bcd46f623bec1d). Status descrevem o código revisado; itens futuros continuam previstos.

# Planejamento e acompanhamento das tarefas

As tarefas começaram a ser planejadas no **Jira**. Posteriormente, todo o trabalho que já havia sido realizado foi migrado para o **GitHub Projects**, que passou a centralizar o acompanhamento do projeto. O quadro público facilita a consulta do histórico e da evolução do sistema, inclusive por recrutadores.

## Acesso ao quadro atual

[Acessar o quadro público no GitHub Projects](https://github.com/users/matheus-vsm/projects/3)

## Histórico do planejamento no Jira

A metodologia, as convenções e as imagens abaixo registram a organização inicial no Jira. São mantidas como histórico e não descrevem necessariamente os campos ou as colunas atuais do GitHub Projects.

### Metodologia
O projeto foi desenvolvido utilizando **Kanban** com conceitos do **Scrum**, sem sprints definidas. O desenvolvimento é organizado em Epics, Stories e Tasks, permitindo flexibilidade no ritmo de desenvolvimento sem perder a organização.

### Quadro original

[Quadro original no Jira — referência histórica](https://matheusvsm.atlassian.net/jira/software/projects/SCRUM/boards/1)

## Convenção dos Cards

### Tipos de Cards
- **Epic** — Agrupa funcionalidades relacionadas (ex: Epic de Pedidos, Epic de Clientes)
- **Story** — Descreve uma funcionalidade com valor direto para o usuário (ex: "Como Admin, quero cadastrar um cliente")
- **Task** — Trabalho técnico sem valor direto para o usuário (ex: "Configurar Flyway")
- **Improvement** — Melhoria em algo que já existe e já funciona (ex: adicionar regras de negócio a uma funcionalidade existente)
- **Bug** — Correção de erro

### Escala de Story Points
| Pontos | Complexidade | Estimativa |
|--------|-------------|------------|
| 1 | Trivial | Menos de 1h |
| 2 | Simples | Poucas horas |
| 3 | Médio | Meio dia |
| 5 | Complexo | 1 dia |
| 8 | Muito complexo | 2-3 dias |
| 13 | Enorme | Avaliar quebra do card |

### Colunas do Board
- **To Do** — Tarefas a Fazer
- **Development** — Em Desenvolvimento
- **Review** — Revisando/testando
- **Done** — Concluído

<img width="1613" height="598" alt="image" src="https://github.com/user-attachments/assets/b94e4c19-787b-4bbd-b219-12610d5f6a69" />

<img width="1186" height="660" alt="image" src="https://github.com/user-attachments/assets/2919528c-f651-413d-9066-545384b3c4a3" />

## Limite desta revisão

A migração para o GitHub Projects foi informada pelo responsável pelo projeto. Esta atualização documental não altera os cards dos quadros. As imagens do Jira são históricas; para implementação comprovada no código, consulte [requisitos e status](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/wiki/2-%E2%80%90-Requisitos).
