# TaskFlow API

API REST de gerenciamento de tarefas e projetos.

## Tecnologias
- Java 21
- Spring Boot 4.x
- Spring Security
- PostgreSQL
- Docker

## Como rodar localmente

### Pré-requisitos
- Docker instalado

### Subir o banco
```bash
docker run --name taskflow-db -e POSTGRES_USER=ivison -e POSTGRES_PASSWORD=taskflow123 -e POSTGRES_DB=taskflow -p 5432:5432 -d postgres
```

### Rodar a aplicação
```bash
./mvnw spring-boot:run
```

## Status
🚧 Em desenvolvimento