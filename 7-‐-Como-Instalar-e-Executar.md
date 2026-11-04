> Revisão de 04/11/2026, baseada no código [d839002](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/commit/d83900216befc41039b6525fe7bcd46f623bec1d). Status descrevem o código revisado; itens futuros continuam previstos.

# Como Instalar e Executar

## Pré-requisitos

Git, JDK 21 e MySQL local (perfil padrão). Maven pode ser baixado pelo wrapper; esse primeiro uso requer rede. Frontend exige apenas navegador e servidor HTTP estático; Python 3 é uma opção para servi-lo. Não exige instalação npm.

## 1. Obter o projeto e configurar o banco

```powershell
git clone https://github.com/matheus-vsm/SistemaSalgadosDaLucia.git
cd SistemaSalgadosDaLucia
$env:DB_NAME_SALGADOS_MYSQL="salgados_lucia"
$env:DB_USER_MYSQL="seu_usuario_mysql"
$env:DB_PASSWORD_MYSQL="sua_senha_mysql"
$env:JWT_HMAC256_SECRET="substitua-por-um-segredo-local"
$env:JWT_ISSUER_SALGADOS_DA_LUCIA="salgados-da-lucia-kojima"
```

Variáveis são exemplos locais; não versionar valores reais. A configuração conecta ao MySQL em localhost:3306 com createDatabaseIfNotExist=true. O usuário deve poder criar o banco (ou ele deve existir) e aplicar DDL das migrações. Flyway é responsável pelo esquema; ddl-auto=none no perfil padrão.

**Limitação atual:** JWT_HMAC256_SECRET é injetada por configuração, mas o algoritmo do TokenService usa uma chave literal. Alterar só a variável não troca a assinatura efetiva. Veja [API e segurança](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/wiki/8-%E2%80%90-API-e-Seguran%C3%A7a).

## 2. Rodar o backend

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Em Linux/macOS, usar ./mvnw; com Maven já instalado, mvn spring-boot:run. As variáveis devem estar no terminal/processo que inicia a API.

Base: `http://localhost:8080/api/salgados-da-lucia-kojima`.

- [Swagger UI](http://localhost:8080/api/salgados-da-lucia-kojima/swagger-ui/index.html)
- [OpenAPI](http://localhost:8080/api/salgados-da-lucia-kojima/v3/api-docs)

O Flyway aplica V1–V14 na inicialização. Não copiar SQL da wiki para substituir esse processo. Banco existente com versões anteriores deve ter backup e associações de perfis conferidas: V13 remove a coluna antiga e V14 não converte seus valores em associações.

## 3. Provisionar o primeiro administrador

Não existe usuário/senha padrão ou endpoint público de cadastro. Após as migrações, provisionar um usuário ativo com senha codificada em BCrypt e associação ao perfil ADMIN. O cadastro normal exige ADMIN autenticado.

Gere o hash localmente usando BCryptPasswordEncoder da aplicação (por exemplo, Evaluate Expression no depurador: `new org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder().encode("SUA_SENHA_LOCAL")`). Não inserir senha em texto puro nem usar serviços externos para gerar hash de senha real.

Modelo SQL para banco MySQL recém-migrado; substituir username e hash pelos valores locais antes de executar:

```sql
START TRANSACTION;
INSERT INTO usuarios (nome, username, senha, ativo)
VALUES ('Administrador', 'admin_local', '<HASH_BCRYPT_GERADO_LOCALMENTE>', TRUE);
SET @novo_admin_id = LAST_INSERT_ID();
INSERT INTO usuarios_perfis (usuario_id, perfil_id)
SELECT @novo_admin_id, id FROM perfis WHERE nome = 'ADMIN';
COMMIT;
```

V14 já insere ADMIN e FUNCIONARIO no MySQL. Confirmar a associação criada antes do login; não repetir o INSERT de usuário em banco já provisionado.

## 4. Rodar o frontend

Em outro terminal, na raiz do projeto:

```powershell
python -m http.server 5500 --bind 127.0.0.1 --directory frontend
```

Abrir [painel local](http://127.0.0.1:5500). Alternativamente, servir frontend com Live Server. Não abrir diretamente via file://, pois os templates usam fetch.

O endereço da API fica em **API_BASE_URL** em frontend/js/api.js. Atualize-o se mudar host, porta ou contexto. Os controllers usam @CrossOrigin e SecurityConfig habilita CORS. O front guarda tokens no localStorage; o usuário entra novamente se necessário, pois renovação automática e restauração de tela não foram implementadas.

## Alternativa: perfil fora com H2

Com variáveis JWT definidas, dentro de backend:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=fora"
```

Usa `jdbc:h2:mem:salgados_lucia;DB_CLOSE_DELAY=-1;MODE=MySQL`, usuário sa e senha vazia. Hibernate cria/remove as tabelas; dados são temporários e Flyway desabilitado. É necessário criar os perfis ADMIN/FUNCIONARIO e provisionar o administrador **na mesma instância H2 da aplicação**, via conexão interna/depurador; uma conexão de outro processo não acessa automaticamente esse banco em memória.

O console está habilitado em /api/salgados-da-lucia-kojima/h2-console na configuração H2, mas SecurityConfig não libera a rota nem os frames; não é um caminho de bootstrap garantido na versão atual. Para um primeiro acesso reproduzível sem ajustes de código, usar o perfil MySQL acima.

## Testes e solução de problemas

```powershell
cd backend
.\mvnw.cmd test
```

Ver [resultado da suíte e limites da verificação](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/wiki/9-%E2%80%90-Testes-e-Rastreabilidade). Falha de conexão MySQL: conferir serviço, porta, credenciais e privilégios. Placeholder JWT não resolvido: definir as duas variáveis no processo da API. 403 em operação administrativa: conferir ADMIN em usuarios_perfis. Erro de templates: servir frontend por HTTP. Token expirado: fazer login novamente; o front não renova automaticamente.


**Evidências:** [application.yaml](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/resources/application.yaml), [application-fora.yaml](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/resources/application-fora.yaml), [TokenService.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/autenticacao/TokenService.java), [api.js](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/frontend/js/api.js), [SecurityConfig.java](https://github.com/matheus-vsm/SistemaSalgadosDaLucia/blob/d83900216befc41039b6525fe7bcd46f623bec1d/backend/src/main/java/br/com/salgadosdalucia/api/security/SecurityConfig.java).
