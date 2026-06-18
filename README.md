# Agendador de Tarefas

![Java](https://img.shields.io/badge/Java-17-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-brightgreen) ![MongoDB](https://img.shields.io/badge/MongoDB-NoSQL-green) ![JWT](https://img.shields.io/badge/Auth-JWT-blue) ![Gradle](https://img.shields.io/badge/Gradle-8.14-blue) ![Docker](https://img.shields.io/badge/Docker-ready-informational)

Microsserviço responsável pelo cadastro, consulta, atualização e controle de status de tarefas agendadas pelos usuários do sistema. Persiste os dados em **MongoDB** e expõe uma API REST protegida por **autenticação JWT**, sendo consumido diretamente pelo serviço **bff-agendador-tarefas**.

## Sumário

- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Endpoints](#endpoints--tarefas)
- [Modelo de Dados](#modelo-de-dados)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Como Executar](#como-executar)
- [Testes](#testes)
- [Relacionamento com outros serviços](#relacionamento-com-outros-serviços)
- [Autor](#autor)

## Funcionalidades

- Cadastro de novas tarefas vinculadas ao usuário autenticado
- Busca de tarefas pelo e-mail do usuário (extraído do token JWT)
- Busca de tarefas agendadas dentro de um período (`dataInicial` / `dataFinal`)
- Atualização completa dos dados de uma tarefa
- Alteração do status de notificação de uma tarefa
- Remoção de tarefas por ID
- Autenticação stateless via token JWT em todas as rotas

## Tecnologias

- **Java 17**
- **Spring Boot 4.0.6**
- **Spring Security** + **JWT** ([jjwt](https://github.com/jwtk/jjwt))
- **Spring Data MongoDB**
- **Spring Cloud OpenFeign**
- **MapStruct**
- **Lombok**
- **Gradle**
- **Docker**

## Arquitetura

```
src/
└── main/
    └── java/
        └── com.morcineck.agendadortarefas/
            ├── business/          # Service, DTOs e mappers
            ├── controller/        # Endpoints REST
            └── infrastructure/    # Entity, Enum, Exception, Repository e Security
```

## Endpoints — Tarefas

| Método | Endpoint | Descrição | Autenticação |
|--------|----------|-----------|----------------|
| `POST` | `/tarefas` | Cadastra uma nova tarefa | Token JWT |
| `GET` | `/tarefas` | Lista tarefas do usuário autenticado | Token JWT |
| `GET` | `/tarefas/eventos?dataInicial=&dataFinal=` | Busca tarefas por período | Token JWT |
| `PUT` | `/tarefas?id=` | Atualiza dados de uma tarefa | Token JWT |
| `PATCH` | `/tarefas?status=&id=` | Altera status de uma tarefa | Token JWT |
| `DELETE` | `/tarefas?id=` | Remove uma tarefa por ID | Token JWT |

### Status de notificação

| Valor | Descrição |
|-------|-----------|
| `pendente` | Tarefa ainda não notificada |
| `notificado` | Notificação já enviada |
| `cancelado` | Tarefa cancelada |

## Modelo de Dados

```json
{
  "id": "string",
  "nomeTarefa": "string",
  "descricao": "string",
  "dataCriacao": "dd-MM-yyyy HH:mm:ss",
  "dataEvento": "dd-MM-yyyy HH:mm:ss",
  "emailUsuario": "string",
  "dataAlteracao": "dd-MM-yyyy HH:mm:ss",
  "statusNotificacaoEnum": "pendente | notificado | cancelado"
}
```

## Variáveis de Ambiente

| Variável | Descrição |
|----------|-----------|
| `SPRING_DATA_MONGODB_HOST` | Host da instância MongoDB |
| `SPRING_DATA_MONGODB_PORT` | Porta da instância MongoDB |
| `SPRING_DATA_MONGODB_DATABASE` | Nome do banco utilizado pelo serviço |

## Como Executar

Este repositório faz parte do sistema de Agendador de Tarefas, orquestrado via Docker Compose junto aos demais microsserviços:

```bash
docker-compose up --build
```

A aplicação ficará disponível em `http://localhost:8081`.

## Testes

```bash
./gradlew test
```

## Relacionamento com outros serviços

Este serviço faz parte de uma arquitetura de microsserviços e é consumido pelo **bff-agendador-tarefas**, que centraliza o acesso de usuários, tarefas e notificações.

```
        ┌──────────────────────────┐
        │  bff-agendador-tarefas   │
        └────────────┬─────────────┘
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
   usuario     agendador-     notificacao
               tarefas
```
 
