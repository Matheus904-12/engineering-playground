# Testes em aplicações Java

**Status:** Planejado

## Objetivos de estudo
- Testes unitários vs. de integração e a pirâmide de testes.
- Assertions, ciclo de vida, testes parametrizados e nomenclatura no JUnit 5.
- Mockito nas fronteiras entre componentes; evitar mockar tudo.
- Testes de integração com Spring Boot e Testcontainers quando fizer sentido.
- Testar casos de borda, caminhos de falha e regras de negócio.

## Prática
Testar um service com casos de sucesso, validação, recurso não encontrado e falha de dependência. Adicionar pelo menos um teste de integração com um banco de dados real em container quando estiver pronto.

## Fontes
- [Guia do usuário do JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
- [Documentação do Mockito](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
