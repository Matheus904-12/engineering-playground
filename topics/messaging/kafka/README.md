# Apache Kafka e serviços Java orientados a eventos

**Status:** Planejado

## Objetivos de estudo
- Tópicos, partições, offsets, producers, consumers e consumer groups.
- Chaves, ordenação, semânticas de entrega, retries e dead-letter topics.
- Processamento idempotente, eventos duplicados e evolução de schema.
- Arquitetura orientada a eventos vs. chamadas REST síncronas.

## Prática
Criar um producer em Java e um consumer com Spring Kafka, rodar o Kafka localmente com Docker Compose e testar retries e processamento duplicado. Documentar o que acontece quando o consumer falha depois de processar, mas antes de fazer commit do offset.

## Fontes
- [Documentação do Apache Kafka](https://kafka.apache.org/documentation/)
- [Spring for Apache Kafka](https://docs.spring.io/spring-kafka/reference/)
