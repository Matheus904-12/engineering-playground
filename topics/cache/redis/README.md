# Cache com Redis em serviços Java

**Status:** Planejado

## Objetivos de estudo
- Cache-aside, TTL, invalidação e cache stampede.
- O que deve e o que não deve ir para o cache.
- Consistência do cache, serialização e comportamento em falhas.
- Abstração Spring Cache vs. operações diretas no Redis.

## Prática
Adicionar cache com Redis a um endpoint Spring Boot, medir o comportamento das respostas, testar a expiração e descrever o que acontece quando o Redis fica indisponível.

## Fontes
- [Documentação do Redis](https://redis.io/docs/latest/)
- [Spring Data Redis](https://docs.spring.io/spring-data/redis/reference/)
