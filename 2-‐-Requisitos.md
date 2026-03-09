# 1.1 Requisitos Funcionais

## Definem as funcionalidades do sistema — especificam o que o sistema deve fazer.

- RF001 - Cadastro de clientes
- RF002 - Cadastro de produtos
- RF003 - Registro de compras
- RF004 - Registro de pedidos
- RF005 - Cadastro de usuários
- RF006 - Login e Logout
- RF007 - Histórico de pedidos
- RF008 - Filtro de pedidos por cliente, data fixa ou intervalo e status
- RF009 - Histórico de compra
- RF010 - Filtro de compras por data fixa ou intervalo
- RF011 - Controle de estoque
- RF012 - Relatórios (produto mais vendido, CMV e faturamento)
- RF013 - Exportação de relatórios (Excel e PDF)
- RF014 - Controle de pedidos (status pendente)
- RF015 - Registro de formas de pagamento do pedido (débito, crédito, pix, transferência bancária e dinheiro)
- RF016 - Controle de perfis de acesso (admin e usuário, com permissões diferenciadas)

# 1.2 Requisitos Não Funcionais

## Indicam características de qualidade que o sistema deve possuir e que estão relacionadas às funcionalidades previstas.

- RNF001 - Segurança - Usuários terão suas senhas armazenadas com criptografia (ex: BCrypt)
- RNF002 - Autenticação - Apenas usuários autenticados podem acessar o sistema
- RNF003 - Portabilidade - Sistema deve funcionar corretamente nos navegadores Chrome e Edge
- RNF004 - Exportação - Relatórios terão opções de exportação em arquivo Excel ou PDF
- RNF005 - Usabilidade - A interface deve ser responsiva, adaptando-se a diferentes tamanhos de tela (celular, tablet e desktop)
- RNF006 - Manutenibilidade - O código deve ser organizado e documentado para facilitar futuras manutenções e evoluções