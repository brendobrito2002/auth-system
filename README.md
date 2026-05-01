# Auth System

Sistema de autenticação genérico desenvolvido como projeto de prática, com o objetivo de servir como base inicial para outros projetos que necessitem de um sistema de login simples.

## Tecnologias

- Java 21
- Spring Boot 3.4.4
- Spring Security
- Spring Data JPA
- PostgreSQL
- JWT (jjwt 0.12.6)
- Flyway
- Lombok
- JUnit 5 + Mockito

## Funcionalidades

- Cadastro de usuário
- Login com geração de token JWT
- Proteção de rotas via token
- Perfil de administrador criado automaticamente na primeira execução
- Versionamento do schema do banco com Flyway
- Tratamento de erros padronizado

## Perfis de execução

O projeto pode ser executado em dois modos:

- **Docker**: utilizando containers para banco e aplicação
- **Local**: utilizando PostgreSQL instalado na máquina

---

## Configuração

### Com Docker

Renomeie o arquivo `.env.example` para `.env` e preencha com os valores desejados:

```env
DB_NAME=authsystem_db
DB_USER=authsystem
DB_PASSWORD=authsystem
JWT_SECRET=seu_secret_aqui_com_no_minimo_32_caracteres_e_muito_seguro
JWT_EXPIRATION=3600000
````

---

### Sem Docker

Crie o arquivo `src/main/resources/application.properties` com o seguinte conteúdo:

```properties
spring.application.name=auth-system
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/authsystem_db
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=true

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration

jwt.secret=seu_secret_aqui_com_no_minimo_32_caracteres_e_muito_seguro
jwt.access-token-expiration=3600000
```

> **Atenção:** o valor de `jwt.secret` deve ter no mínimo 32 caracteres para o algoritmo HMAC funcionar corretamente.
> Certifique-se também de que o PostgreSQL local esteja rodando na porta `5432`.

---

## Como executar

### Com Docker

**Pré-requisitos:** Docker e Docker Compose instalados.

```bash
git clone https://github.com/brendobrito2002/auth-system.git
cd auth-system
```

Renomeie o arquivo `.env.example` para `.env` e preencha os valores, depois execute:

```bash
docker compose up --build
```

---

### Acessando o banco via pgAdmin  (Docker)

Para conectar no banco que está rodando no Docker:

* **Host:** localhost
* **Port:** 5433
* **Database:** authsystem_db
* **User:** authsystem
* **Password:** (definido no `.env`)

---

A aplicação sobe em `http://localhost:8080`.

Na primeira execução:

* O Flyway cria automaticamente a tabela `users`
* Um usuário administrador é criado automaticamente com as seguintes credenciais:

```
Email: admin@authsystem.com
Senha: admin123
```

---

Para encerrar:

```bash
docker compose down
```

Para encerrar e remover os dados do banco:

```bash
docker compose down -v
```

---

### Sem Docker

**Pré-requisitos:** Java 21, Maven e PostgreSQL instalados.

Crie o banco de dados:

```sql
CREATE DATABASE authsystem_db;
```

Configure o `application.properties` conforme a seção acima, ajustando usuário e senha, e execute:

```bash
git clone https://github.com/brendobrito2002/auth-system.git
cd auth-system
./mvnw spring-boot:run
```

A aplicação sobe em `http://localhost:8080`.

---

## Observação importante sobre banco de dados

Ao utilizar Docker e PostgreSQL local ao mesmo tempo, você terá **dois bancos diferentes**:

- Docker → roda na porta **5433**
- PostgreSQL local → normalmente roda na porta **5432**

Eles **não compartilham dados automaticamente**.

Ou seja:
- Dados criados no Docker **não aparecem no banco local**
- Dados do banco local **não aparecem no Docker**

---

## Endpoints

### Cadastro

```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "João Silva",
  "email": "joao@email.com",
  "password": "senha123"
}
```

### Login

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "joao@email.com",
  "password": "senha123"
}
```

### Endpoint protegido (requer token)

```http
GET /api/test/protected
Authorization: Bearer {token}
```

---

## Estrutura do projeto

```
src/main/java/com/myapp/authsystem/
├── config/security/   # Filtro JWT, configuração do Spring Security
├── controller/        # Endpoints da API
├── dto/               # Objetos de entrada e saída
├── exception/         # Exceções customizadas e handler global
├── model/             # Entidade User e enum Role
├── repository/        # Acesso ao banco de dados
└── service/           # Regras de negócio
```

---

## Testes

```bash
./mvnw test
```