# SQL, transações e persistência com Java

**Status:** Planejado

## Objetivos de estudo
- SELECT, INSERT, UPDATE, DELETE, joins, índices e planos de execução.
- Constraints, normalização e modelagem relacional.
- ACID, limites de transação, isolamento e locks.
- Fundamentos de JDBC e como JPA/Hibernate se diferencia de SQL.
- Consultas N+1, paginação, migrations e pools de conexão.

## Prática
Implementar um repositório Spring Data JPA com PostgreSQL, escrever migrations, inspecionar o SQL gerado e testar o comportamento das transações. Não depender de abstrações do ORM sem entender o SQL por trás.

## Fontes
- [Documentação do PostgreSQL](https://www.postgresql.org/docs/)
- [Spring Data JPA](https://docs.spring.io/spring-data/jpa/reference/)
