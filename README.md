# Fórum Hub

API REST de um fórum, com tópicos, respostas e cursos. Projeto de estudo feito com base em um desafio da Alura.

## Tecnologias

Java 21, Spring Boot 3.3, Spring Security, JWT, JPA, Flyway e MySQL.

## Funcionalidades

- Cadastro com verificação de conta por e-mail
- Login com e-mail e senha, Google ou GitHub
- Autenticação de dois fatores e renovação de token
- Tópicos, respostas, cursos e perfis de usuário

## Como rodar

1. Copie o `.env.example` para `.env` e preencha os valores.
2. Suba o banco: `docker compose up -d`
3. Defina as mesmas variáveis no terminal ou na IDE.
4. Inicie a API: `./mvnw spring-boot:run`
