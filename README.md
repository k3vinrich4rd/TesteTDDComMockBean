# Projeto-base para TDD com @MockBean
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Esqueleto Spring Boot criado para praticar TDD com `@MockBean`
- Teste de contexto (`contextLoads` em `TddApplicationTests`) com `@SpringBootTest`

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Web · JPA · H2 · Maven

## Como rodar
```bash
./mvnw test
```

## Por onde começar a ler
- [`src/test/java/com/example/tdd/TddApplicationTests.java`](src/test/java/com/example/tdd/TddApplicationTests.java) — teste de contexto
- [`src/main/java/com/example/tdd/TddApplication.java`](src/main/java/com/example/tdd/TddApplication.java) — classe principal

## O que eu faria diferente hoje
- Preferir `@WebMvcTest` + `@MockBean` para testar só o controller.
- Escrever o teste antes do código (red-green-refactor) com um caso de negócio de verdade.
