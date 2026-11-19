> Revisão localizada de 19/11/2026: regra de endereço baseada no commit [a556a82](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/a556a8282863aeb9b17b0fd3375df03a69430d5a), em revisão no [PR #122](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/pull/122). A exigência de endereço explícito para entrega foi confirmada pelo responsável nesta data; substitui o fallback histórico da #57. Não implica integração à main ou validação HTTP.

> Revisão de 04/11/2026, baseada no código [d839002](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/d83900216befc41039b6525fe7bcd46f623bec1d). Status descrevem o código revisado; itens futuros continuam previstos.

# API e Segurança

Base local: `http://localhost:8080/api/salgados-da-lucia-kojima`. Rotas abaixo são relativas a essa base, com JSON e Bearer token nas chamadas protegidas. Não há endpoints DELETE.

## Autenticação e permissões

POST /autenticacao/login recebe `{"username":"seu_usuario","senha":"sua_senha"}`; POST /autenticacao/atualizar-token recebe `{"refreshToken":"seu_refresh_token"}`. Ambos retornam TokenResponse com tokenAcesso e refreshToken (200).

O acesso expira em 60 minutos e tem subject=username; refresh expira em 120 minutos e tem subject=ID do usuário. O código calcula expiração assumindo UTC-3. São assinados com HMAC256 e issuer configurado; a chave efetiva permanece literal no TokenService, apesar da propriedade jwt.secret injetada.

Enviar `Authorization: Bearer <tokenAcesso>`. As rotas /autenticacao/**, /swagger-ui.html, /swagger-ui/** e /v3/api-docs/** são públicas; demais rotas exigem autenticação. Sessão stateless e CSRF desabilitado. ADMIN herda FUNCIONARIO.

| Operação | Permissão mínima |
|---|---|
| Clientes, compras, pedidos, consulta/ajuste de estoque | FUNCIONARIO |
| Consultar salgados e usuários | FUNCIONARIO |
| Cadastrar/editar/ativar/inativar salgados | ADMIN |
| Cadastrar/desativar usuários | ADMIN |
| Alterar própria senha | Autenticado; usa principal autenticado |
| Consultar enums | Autenticado |

Menu e ações do front são compartilhados; a autorização efetiva fica no backend.

### Limitações atuais

- Login usa username sem distinguir maiúsculas/minúsculas. Usuário inativo não é bloqueado por isEnabled(), pois o método não consulta ativo; filtro Bearer e renovação também não verificam essa flag.
- Tokens não são revogados ao trocar senha ou desativar usuário; não há logout/revogação, rotação com invalidação do refresh antigo nem proteção do último ADMIN.
- Não há marcação explícita distinta de tipo de token; ambos usam o mesmo verificador, diferenciados pelo uso do subject nos fluxos.
- Front salva ambos no localStorage, não renova automaticamente nem restaura painel ao recarregar. Em 401 limpa tokens e lança erro; não redireciona automaticamente. O tratamento depende do HTTP retornado, e falhas no filtro não têm o mesmo contrato garantido do handler MVC.
- DTO de pedido permite informar responsável por ID; a API valida ativo/existência, sem vincular obrigatoriamente ao principal. Payload JWT decodificado no front auxilia a interface, sem substituir a validação do backend.

## Rotas

| Recurso | Rotas e sucesso |
|---|---|
| Clientes | POST /clientes → 201 ClienteResponse; GET /clientes, GET /clientes/nome → 200 Page; GET /clientes/{id} → 200 ClienteResponse; PUT /clientes/{id} → 200 ClienteResponse; PATCH /clientes/{id} → 204 |
| Salgados | POST /salgados → 201 SalgadoResponse; GET /salgados, GET /salgados/nome → 200 Page; GET /salgados/{id} → 200 SalgadoResponse; PUT /salgados/{id} → 200 SalgadoResponse; PATCH /salgados/{id} → 204 |
| Estoque | GET /estoque → 200 Page; GET /estoque/{salgadoId} → 200 EstoqueListagemDto; PATCH /estoque/{salgadoId} → 204 |
| Pedidos | POST /pedidos → 201 CriacaoPedidoResponse; GET /pedidos → 200 Page; GET /pedidos/{id} → 200 PedidoListagemDto; PUT /pedidos/{id} → 200 CriacaoPedidoResponse; PATCH /pedidos/{id} → 204 |
| Compras | POST /compras → 201 CompraResponse; GET /compras → 200 Page; GET /compras/{id} → 200 CompraResponse; PUT /compras/{id} → 200 CompraResponse |
| Usuários | POST /usuarios/cadastrar → 201 UsuarioResponse; GET /usuarios, GET /usuarios/nome → 200 Page; GET /usuarios/{id} → 200 UsuarioResponse; PATCH /usuarios → 204 (senha própria); PATCH /usuarios/{id} → 204 (desativar, sem corpo) |
| Enums | GET /enums/pedido, /enums/salgado, /enums/usuario → 200 mapa de listas valor/descricao |

## Contratos de entrada

| Corpo | Campos |
|---|---|
| ClienteDto | nome, telefone, endereco: EnderecoDto |
| EnderecoDto | logradouro, numero, complemento opcional, cep, bairro, cidade, uf |
| SalgadoRequest | nome, descricao, categoria, precoCentoCongelado, precoCentoProcessado |
| AlterarStatusDto (cliente/salgado) | status: boolean obrigatório |
| AtualizarQuantidadeRequest | quantidade: inteiro obrigatório, variação com sinal |
| CriacaoPedidoRequest (POST/PUT) | clienteId, itens, enderecoEntrega obrigatório para ENTREGA e nulo para RETIRADA, dataPedido opcional, dataEntrega, tipoEntrega, formaPagamento, usuarioResponsavelId, frete opcional |
| ItemPedidoDto | salgadoId, quantidade, tipoPreco |
| AlterarStatusPedidoDto | status: EM_ANDAMENTO, CONCLUIDO ou CANCELADO |
| CriacaoCompraRequest (POST/PUT) | itens, dataCompra opcional, observacao opcional |
| ItemCompraRequest | nome, quantidade, valorUnitario |
| UsuarioRequest | nome, username, senha, perfilUsuarioNome: ADMIN ou FUNCIONARIO |
| AlterarSenhaUsuarioDto | senhaAtual, novaSenha, novaSenhaConfirmacao |

Datas JSON seguem os tipos LocalDate/LocalDateTime: por exemplo, dataPedido `2026-11-04` e dataEntrega `2027-01-10T15:30:00` (deve ser futura no momento do uso). Valores monetários são números JSON; o backend calcula totais. Validações efetivas e divergências descritas em [regras de negócio](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/wiki/3-%E2%80%90-Regras-de-Neg%C3%B3cio).

Para POST e PUT de pedidos: `enderecoEntrega: null` (ou campo omitido) é aceito em RETIRADA; em ENTREGA retorna HTTP 400 com a mensagem “Endereço de entrega é obrigatório para pedidos com entrega.”. Um objeto vazio ou com campos obrigatórios em branco retorna HTTP 400 pela validação de EnderecoDto. O endereço do cliente não é usado automaticamente pela API.

## Contratos de saída

| DTO | Campos |
|---|---|
| ClienteResponse | id, nome, telefone, ativo, endereco |
| SalgadoResponse | id, nome, descricao, categoria, precoCentoCongelado, precoCentoProcessado, ativo, estoque (id, quantidade) |
| EstoqueListagemDto | id, salgadoId, nomeSalgado, quantidade |
| CriacaoPedidoResponse / PedidoListagemDto | id, cliente (id/nome), itens, enderecoEntrega, frete, valorTotal, dataPedido, dataEntrega, status, tipoEntrega, formaPagamento, usuarioResponsavel (id/nome) |
| ItemPedidoResponse | id, pedidoId, nomeSalgado, quantidade, tipoPreco, precoUnitario, subTotal |
| CompraResponse | id, itens, valorTotal, dataCompra, observacao |
| ItemCompraResponse | id, nome, quantidade, valorUnitario, subTotal |
| UsuarioResponse | id, nome, username, perfis, ativo (sem senha) |

PedidoListagemDto omite enderecoEntrega quando nulo; CriacaoPedidoResponse usa a entidade embutida Endereco. ItemPedidoResponse não inclui salgadoId. perfis em UsuarioResponse são entidades Perfil, cujo getter público expõe authority (ROLE_ADMIN/ROLE_FUNCIONARIO); não presumir um DTO de perfil com id/nome.

## Paginação e filtros

Listagens recebem page (base zero), size e sort (ex.: dataCompra,desc). Controllers retornam Page do Spring Data, não o record PageResponse existente no código. Swagger e configuração de serialização descrevem a forma efetiva; veja observação abaixo.

- Clientes/salgados/usuários: GET geral exige ativo=true/false; padrão size=10 e ordenação nome. GET /nome exige nome e faz busca parcial sem diferenciar caixa, **sem filtrar ativo no servidor**. Parâmetro ativo adicional enviado pelo front nessa busca não altera a consulta. Clientes filtram ativos após paginação; salgados filtram a situação localmente; usuários exibem a página retornada. Assim, totais podem divergir dos cards ou a busca de usuários ignorar a situação escolhida.
- Estoque: padrão size=10; somente salgados ativos na listagem.
- Pedidos: padrão size=10, dataEntrega asc. Filtros statusPedido, clienteId, nomeCliente, dataPedido, dataInicioEntrega, dataFimEntrega, tipoEntrega, formaPagamento, usuarioResponsavelId, nomeUsuarioResponsavel. Nomes usam busca parcial sem caixa. Interface expõe somente status e data/período de entrega, usando size=4.
- Filtros de entrega usam query `dd-MM-yyyy HH:mm:ss` (URL-encode o espaço). O serviço normaliza início para 00:00:00 e fim para 23:59:59. Somente início representa aquele dia; somente fim não aplica período. dataPedido usa LocalDate (AAAA-MM-DD).
- Compras: padrão do PageableDefault size=10 e sort=dataCompra; front usa size=4 e dataCompra,desc. Filtros dataInicioCompra/dataFimCompra usam `dd-MM-yyyy`, nomeItem e observacao usam busca parcial sem caixa. Somente início equivale ao mesmo dia; somente fim não filtra. Interface expõe apenas datas.

As telas leem metadados em page.number/page.totalPages, com fallback para formato plano em alguns módulos. A configuração da aplicação usa serialização VIA_DTO; a página é um objeto com content e page (size, number, totalElements, totalPages). Não confundir com o record PageResponse não utilizado pelos controllers.

## Enums

- pedido: formasPagamento (DEBITO/CREDITO/PIX/DINHEIRO/TRANSFERENCIA), tiposEntrega (ENTREGA/RETIRADA), statusPedido (EM_ANDAMENTO/CONCLUIDO/CANCELADO), tiposPrecos (CONGELADO/PROCESSADO).
- salgado: categorias (FRITO/ASSADO).
- usuario: perfis (ADMIN/FUNCIONARIO).
- Cada lista contém objetos valor e descricao. Entidade desconhecida retorna 404.

## Erros

GlobalHandlerException gera ErroResponse com **message**, status (número), httpStatus (nome), path e dateTime. Validação do DTO/JSON e BusinessException/BadRequestException → 400; NotFoundException → 404; autenticação/credenciais → 401; acesso negado → 403; exceção genérica → 500.

Esse contrato é do handler MVC e não garante uniformidade para falhas antes do controller. Duplicidades SQL não têm handler específico e podem cair no erro genérico. Parte do front procura mensagem em vez de message, exibindo mensagem genérica em alguns erros.

## OpenAPI

[Swagger UI](http://localhost:8080/api/salgados-da-lucia-kojima/swagger-ui/index.html) e [JSON OpenAPI](http://localhost:8080/api/salgados-da-lucia-kojima/v3/api-docs), com backend iniciado. Informar token de acesso em Authorize. Descrições de anotações podem divergir do serviço (ex.: busca de usuário por situação); nesta revisão, o comportamento de implementação foi a referência.


**Evidências:** [SecurityConfig.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/security/SecurityConfig.java), [FiltroTokenAcesso.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/security/FiltroTokenAcesso.java), [TokenService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/autenticacao/TokenService.java), [UsuarioController.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/usuario/UsuarioController.java), [GlobalHandlerException.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/handler/GlobalHandlerException.java), [EnumService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/enums/EnumService.java), [ApiSalgadosdaluciaApplication.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/ApiSalgadosdaluciaApplication.java), [api.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/js/api.js).
