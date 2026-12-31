# Auth System

Sistema de autenticação genérico desenvolvido como projeto de prática, com o objetivo de servir como base inicial para outros projetos que necessitem de um sistema de login simples.

## Tecnologias

- Java 25
- Spring Boot 4.2.1
- Spring Security
- Spring Data JPA
- PostgreSQL 16
- JWT 0.13.0
- Flyway
- Lombok
- Maven
- Docker e Docker Compose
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

## Configuração

Renomeie o arquivo `.env.example` para `.env` (na raiz do projeto) e preencha com os valores desejados:

```env
DB_NAME=authsystem_db
DB_USER=authsystem
DB_PASSWORD=authsystem
JWT_SECRET=seu_secret_aqui_com_no_minimo_32_caracteres_e_muito_seguro
JWT_EXPIRATION=3600000
```

> Os valores acima são apenas exemplos, use os que preferir. O `JWT_SECRET` deve ter no mínimo 32 caracteres.

Crie os arquivos abaixo em `src/main/resources/`. São apenas exemplos: configure como preferir.

**`application.properties`** (comum aos dois modos)

```properties
spring.application.name=auth-system
server.port=8080

spring.config.import=optional:file:.env[.properties]
spring.profiles.active=${SPRING_PROFILES_ACTIVE:local}

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
spring.jpa.show-sql=false

spring.flyway.enabled=true
spring.flyway.locations=classpath:db/migration

jwt.access-token-expiration=${JWT_EXPIRATION:3600000}
```

**`application-local.properties`** (sem Docker)

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/${DB_NAME}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}

jwt.secret=${JWT_SECRET}
spring.jpa.show-sql=true
```

**`application-docker.properties`** (com Docker)

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST:db}:5432/${DB_NAME}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}

jwt.secret=${JWT_SECRET}
```

## Como executar

```bash
git clone https://github.com/brendobrito2002/auth-system.git
cd auth-system
```

### Com Docker

```bash
docker compose up --build
```

Para encerrar:

```bash
docker compose down
```

Para encerrar e remover os dados do banco:

```bash
docker compose down -v
```

### Sem Docker

Crie o usuário e o banco:

```sql
CREATE USER authsystem WITH PASSWORD 'authsystem';
CREATE DATABASE authsystem_db OWNER authsystem;
```

Execute:

```bash
./mvnw spring-boot:run
```

---

A aplicação sobe em `http://localhost:8080`.

Na primeira execução:

- O Flyway cria automaticamente a tabela `users`
- Um usuário administrador é criado automaticamente:

```
Email: admin@authsystem.com
Senha: admin123
```
> Credenciais de exemplo: altere como preferir.

## Endpoints (exemplos)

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

Resposta esperada:

```json
{
  "success": true,
  "message": "Usuário registrado com sucesso!",
  "data": null,
  "timestamp": "2026-11-30T00:12:31.2889132"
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

Resposta esperada:

```json
{
  "success": true,
  "message": "Login realizado com sucesso",
  "data": {
    "accessToken": "eyJhbGciOiJIUzM4NCJ9...",
    "tokenType": "Bearer"
  },
  "timestamp": "2026-11-30T00:12:53.2164489"
}
```

### Usuário autenticado

```http
GET /api/auth/me
Authorization: Bearer {accessToken}
```

O `accessToken` é o retornado pelo login.

Resposta esperada:

```json
{
  "success": true,
  "message": null,
  "data": {
    "email": "joao@email.com",
    "authorities": [
      {
        "authority": "ROLE_USER"
      }
    ]
  },
  "timestamp": "2026-11-30T00:13:55.0262373"
}
```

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

## Testes

```bash
./mvnw test
```
