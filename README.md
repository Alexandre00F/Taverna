# Taverna API

API REST para gerenciamento de uma taverna, desenvolvida como evolucao de um projeto academico em Java.

## Objetivo

Praticar desenvolvimento backend com Java e Spring Boot, organizacao em camadas, persistencia com JPA, validacao de regras de negocio e testes automatizados.

## Tecnologias utilizadas no projeto

- Java 21
- Spring Boot
- Spring Web
- Spring Data JPA
- PostgreSQL
- OpenAPI / Swagger
- JUnit 5 e Mockito
- Docker Compose

## Estrutura

- `controller`: endpoints HTTP
- `dto`: objetos de entrada das requisicoes
- `service`: regras de aplicacao
- `persistence` e `repository`: persistencia
- `core`: dominio e padroes de projeto do trabalho academico

## Status

Projeto em desenvolvimento e estudo. A compilacao, a configuracao do banco e a execucao dos testes ainda precisam ser verificadas no ambiente local antes de considerar a API validada.

## Como executar

Consulte o `docker-compose.yml`, o `.env.example` e o `pom.xml`. As instrucoes completas de execucao serao atualizadas apos a validacao local.

## Observacao

Este repositorio deve refletir apenas funcionalidades implementadas e verificadas. Tecnologias e recursos ainda em estudo nao devem ser considerados experiencia profissional consolidada.