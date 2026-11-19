> Revisão de 04/11/2026, baseada no código [d839002](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/d83900216befc41039b6525fe7bcd46f623bec1d).

# Testes e Rastreabilidade

## Suíte executada

Comando, dentro de backend:

```powershell
.\mvnw.cmd test
```

Resultado em 04/11/2026: **BUILD SUCCESS — 167 testes, zero falhas, zero erros e zero ignorados**, em seis classes de serviços. JUnit Jupiter, Mockito e AssertJ verificam regras com repositórios e outras dependências simuladas.

| Classe | Testes | Principais cenários verificados |
|---|---:|---|
| [ClienteServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/cliente/ClienteServiceTest.java) | 23 | Cadastro, paginação, consulta, atualização, status repetido e entidade ausente |
| [SalgadoServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/salgado/SalgadoServiceTest.java) | 32 | Cadastro com estoque zero, consulta agregada de estoque, atualização e situação |
| [EstoqueServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/estoque/EstoqueServiceTest.java) | 17 | Variação positiva/negativa/zero, saldo negativo, consulta e salgado inativo |
| [PedidoServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/pedido/PedidoServiceTest.java) | 46 | Entidades existentes/ativas, cálculos, entrega/retirada, edição, filtros e status |
| [CompraServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/compra/CompraServiceTest.java) | 21 | Criação/edição de itens, subtotais, totais, datas, filtros e entidade ausente |
| [UsuarioServiceTest](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java/br/com/salgadosdalucia/api/usuario/UsuarioServiceTest.java) | 28 | Busca, cadastro/perfil, BCrypt, senha atual e confirmação, desativação e ausência |

As classes usam @Nested: o relatório da classe externa pode exibir zero, enquanto os testes executados estão nos grupos internos. A contagem acima considera os testcases dos relatórios XML.

A primeira execução nesta revisão encontrou acesso negado no pipe de instrumentação do Mockito/JVM dentro do sandbox; foi interrompida. A execução fora do sandbox concluiu com o resultado acima. O aviso de carregamento dinâmico de agente Mockito não foi tratado como falha de teste.

### Limites do resultado

- Não há suíte de controllers/integração ou de frontend configurada nos arquivos atuais. Não foram testados login real, autorização HTTP, serialização em execução ou uso ponta a ponta no navegador.
- Mocks não comprovam consultas JPA, restrições MySQL, migrações V1–V14, bootstrap de administrador ou efeito real da desativação sobre autenticação.
- Não foi iniciada uma instância com banco real nem realizada homologação Chrome/Edge, celular/tablet/desktop ou produção.
- Cenário verificado em teste unitário não garante correção de todos os fluxos correlatos. Não houve mudança funcional nesta revisão.

## Matriz de rastreabilidade

Os identificadores originais RF001–RF016, RNF001–RNF006 e CSU001–CSU012 foram preservados. Foram acrescentados RF017–RF025 e CSU013–CSU019. Consulte o status e as pendências nas páginas de requisitos e modelagens.

| Capacidades | Requisitos e casos de uso | Evidência principal |
|---|---|---|
| Clientes | RF001, RF017, RF025; CSU001, CSU013 | [ClienteController.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/cliente/ClienteController.java), [ClienteService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/cliente/ClienteService.java), [cliente.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/cliente/js/cliente.js), [viacep.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/js/viacep.js) |
| Salgados e imagens | RF002, RF018, RF023; CSU002, CSU014 | [SalgadoService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/salgado/SalgadoService.java), [salgado.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/salgado/js/salgado.js) |
| Compras e histórico | RF003, RF009, RF010, RF020; CSU003, CSU008, CSU016 | [CompraController.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/compra/CompraController.java), [CompraService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/compra/CompraService.java), [CompraRepository.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/compra/CompraRepository.java), [compras.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/compras/js/compras.js) |
| Pedidos e histórico | RF004, RF007, RF008, RF014, RF015, RF019; CSU004, CSU007, CSU011, CSU015 | [PedidoController.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/pedido/PedidoController.java), [PedidoService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/pedido/PedidoService.java), [PedidoRepository.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/pedido/PedidoRepository.java), [pedidos.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/pedidos/js/pedidos.js) |
| Estoque manual | RF011; CSU009 | [EstoqueService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/estoque/EstoqueService.java), [salgado.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/salgado/js/salgado.js) |
| Usuários, perfis e senha | RF005, RF016, RF021, RF022; CSU005, CSU012, CSU017, CSU018; RNF001 | [UsuarioService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/usuario/UsuarioService.java), [Usuario.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/usuario/Usuario.java), [Perfil.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/perfil/Perfil.java), [SecurityConfig.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/security/SecurityConfig.java), [usuarios.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/usuarios/js/usuarios.js) |
| Login, sessão e tokens | RF006, RF024; CSU006, CSU019; RNF002 | [AutenticacaoService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/autenticacao/AutenticacaoService.java), [TokenService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/autenticacao/TokenService.java), [FiltroTokenAcesso.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/security/FiltroTokenAcesso.java), [app.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/app.js), [api.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/js/api.js) |
| Relatórios e exportações | RF012, RF013; CSU010; RNF004 | [inicio.html](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/inicio/html/inicio.html), [app.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/app.js) |
| Portabilidade e responsividade | RNF003, RNF005 | [style.css](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/style.css), [cliente.css](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/cliente/css/cliente.css), [pedidos.css](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/pedidos/css/pedidos.css) |
| Manutenibilidade, esquema e arquitetura | RNF006 | [pom.xml](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/pom.xml), [migration](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/resources/db/migration), [api](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/), [java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/test/java), [app.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/app.js) |

A conclusão de que algo continua planejado resulta da comparação da intenção original com os módulos, rotas, serviços e interface atuais; o link de Início, por exemplo, mostra a estrutura básica existente, não um relatório implementado.

## Verificação documental

- Revisadas todas as nove páginas originais e a navegação; acrescentadas páginas de API/segurança e testes/rastreabilidade.
- Requisitos e casos de uso antigos mantidos. Fluxos originais ficam em blocos expansíveis de referência de intenção; fluxos atuais e limites aparecem antes deles.
- Modelo físico copiado literalmente dos 14 scripts de migração, em ordem. Diagrama de classes reflete entidades; DER reflete o esquema SQL, explicitando diferenças de obrigatoriedade entre banco e aplicação.
- Links internos e âncoras, caminhos de evidências, identificadores, cercas de código e tabelas conferidos por validação local. Os seis diagramas Mermaid foram renderizados em SVG/PNG com Mermaid CLI 12.2.0 (Mermaid 12.3.0) e Chrome headless e inspecionados visualmente, sem erros de sintaxe ou cortes observados. O renderizador do GitHub pode produzir pequenas diferenças de layout.
- Planejamento iniciado no Jira e trabalho já realizado migrado para o [GitHub Projects](https://github.com/users/matheus-vsm/projects/3), conforme informado pelo responsável pelo projeto. Jira preservado como histórico, sem alteração de cards nesta revisão. Propostas Railway/Docker mantidas como referências, sem confirmação de infraestrutura.

## Pendências que continuam preservadas

Relatórios de produto mais vendido, CMV e faturamento; exportação Excel/PDF; baixa automática e disponibilidade de estoque nos pedidos; logout/continuidade de sessão; persistência de imagens; alteração de perfis existentes e proteção do último ADMIN; fluxos originais de e-mail/duplicidade. Demais limitações observadas estão nas regras de negócio e em API e segurança, sem correção de código nesta entrega.


## Revisão localizada de endereço de pedidos — 19/11/2026

Referência da implementação: [a556a82](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/a556a8282863aeb9b17b0fd3375df03a69430d5a), em revisão no [PR #122](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/pull/122). O responsável confirmou a retirada do fallback para o endereço do cliente.

`PedidoServiceTest` foi ajustado localmente sobre esse commit, ainda sem commit/publicação dos testes nesta revisão. A expectativa de cadastro agora confere todos os campos do endereço informado. Os cenários cobrem rejeição de ENTREGA sem endereço (mesmo com endereço disponível no cliente ou no pedido anterior), RETIRADA com endereço nulo, descarte do endereço informado em retirada e mudanças entre ENTREGA e RETIRADA.

Executado em 19/11/2026: `./backend/mvnw.cmd -f backend/pom.xml -Dtest=PedidoServiceTest test` — 50 testes aprovados, sem falhas ou erros. Esses testes unitários não validam a cascata Bean Validation, o rollback transacional nem respostas HTTP. Suíte completa, integração HTTP e conferência no navegador não executadas nesta revisão. Os registros históricos acima não são resultados de uma nova execução.
