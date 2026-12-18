# Resiliência e tratamento de falhas

**Status:** Planejado

## Objetivos de estudo
- Timeouts, retries limitados, backoff exponencial e jitter.
- Circuit breakers, bulkheads, rate limits e degradação graciosa.
- Idempotência e tratamento seguro de requisições repetidas.
- Por que um fallback pode esconder falhas quando a observabilidade é fraca.

## Prática
Usar um serviço Java Spring Boot para simular uma dependência lenta ou indisponível. Comparar o comportamento com timeouts e retries limitados e documentar os resultados.

## Fontes
- [Resilience4j](https://resilience4j.readme.io/)
- [Livros de SRE do Google](https://sre.google/books/)
