# Engineering Playground

Laboratório de engenharia de software com foco em Java: desenvolvimento backend, design de sistemas, sistemas distribuídos, segurança, infraestrutura em nuvem e engenharia de produção.

**Stack principal:** Java · Spring Boot · JUnit · SQL · Docker  
**Forma de estudo:** conceito → experimento pequeno → teste automatizado → trade-offs documentados.

> Este é um portfólio de aprendizado, não uma lista de tecnologias que eu afirmo dominar. Um tópico só passa para **Verificado** depois que os exemplos foram executados e conferidos.

## Roadmap de estudos

| Área | Tópico | O que praticar |
|---|---|---|
| Java | [Fundamentos de Java](topics/java/core/README.md) | POO, coleções, generics, streams, exceções, JVM |
| Backend | [APIs REST com Spring Boot](topics/java/spring-boot-rest/README.md) | Camadas, DTOs, validação, HTTP, tratamento de erros |
| Qualidade | [Testes em aplicações Java](topics/java/testing/README.md) | JUnit 5, Mockito, testes de integração, Testcontainers |
| Dados | [SQL, transações e JPA](topics/database/sql-jpa/README.md) | SQL, índices, transações, JDBC, Hibernate, migrations |
| Segurança | [Autenticação e JWT](topics/security/jwt/README.md) | Spring Security, tokens, autorização, padrões seguros |
| Mensageria | [Apache Kafka](topics/messaging/kafka/README.md) | Eventos, partições, consumer groups, retries, idempotência |
| Cache | [Redis](topics/cache/redis/README.md) | Cache-aside, TTL, invalidação, comportamento em falhas |
| Arquitetura | [Design de sistemas](topics/architecture/system-design/README.md) | Requisitos, capacidade, trade-offs, domínios de falha |
| Redes | [HTTP, DNS e TLS](topics/networking/http-dns-tls/README.md) | Ciclo de vida da requisição, status codes, certificados |
| Redes | [Proxy reverso](topics/networking/reverse-proxy/README.md) | Roteamento, terminação TLS, timeouts |
| Redes | [Balanceamento de carga](topics/networking/load-balancing/README.md) | Algoritmos, health checks, L4 vs. L7 |
| Nuvem | [AWS Application Load Balancer](topics/cloud/aws-alb/README.md) | Listeners, target groups, roteamento, health checks |
| Containers | [Docker](topics/containers/docker/README.md) | Imagens, Compose, multi-stage builds, dependências locais |
| Confiabilidade | [Padrões de resiliência](topics/resilience/README.md) | Timeouts, retries, circuit breakers, bulkheads |
| Observabilidade | [Observabilidade](topics/observability/README.md) | Logs, métricas, traces, Actuator, Micrometer |
| Entrega | [CI/CD com GitHub Actions](topics/ci-cd/github-actions/README.md) | Build, testes, checks em pull requests, artefatos |
| Performance | [Performance da JVM](topics/performance/jvm-performance/README.md) | Profiling, garbage collection, latência, throughput |
| Legado | [COBOL e integração com Java](topics/legacy/cobol/README.md) | Batch com GnuCOBOL, registros de tamanho fixo, API Java sobre o legado |

## Estrutura do repositório

```text
engineering-playground/
├── README.md
├── CONTRIBUTING.md
├── docs/
│   └── study-template.md
└── topics/
    ├── architecture/system-design/
    ├── cache/redis/
    ├── ci-cd/github-actions/
    ├── cloud/aws-alb/
    ├── containers/docker/
    ├── database/sql-jpa/
    ├── java/
    │   ├── core/
    │   ├── spring-boot-rest/
    │   └── testing/
    ├── legacy/cobol/
    ├── messaging/kafka/
    ├── networking/
    ├── observability/
    ├── performance/jvm-performance/
    ├── resilience/
    └── security/jwt/
```

Os nomes das pastas ficam em inglês, como identificadores técnicos; o conteúdo é em português.

## Como estudar cada tópico

Todo tópico deve responder:

1. **Problema:** que problema isso resolve e quais alternativas existem?
2. **Conceitos:** como funciona? Use diagramas quando deixarem o fluxo mais claro.
3. **Implementação em Java:** monte um exemplo pequeno e fácil de entender; use Spring Boot quando fizer sentido.
4. **Testes:** cubra o comportamento esperado, casos de borda e falhas.
5. **Reprodutibilidade:** inclua pré-requisitos, comandos e a saída esperada.
6. **Trade-offs:** explique complexidade, segurança, custo e modos de falha na operação.
7. **Reflexão:** registre o que aprendeu e o que ainda está incerto.

## Legenda de status

- **Planejado:** ainda não estudado.
- **Em andamento:** aprendendo ou experimentando no momento.
- **Verificado:** exemplo executado e resultados documentados.
- **Precisa de revisão:** rever o conteúdo ou o exemplo.

## Ordem de estudo sugerida

1. Fundamentos de Java, HTTP e SQL.
2. APIs REST com Spring Boot, validação e testes automatizados.
3. PostgreSQL, JPA, transações e Docker.
4. Autenticação, autorização e testes de segurança.
5. Redes, proxies reversos e balanceamento de carga.
6. Cache, Kafka, idempotência e resiliência.
7. Observabilidade, CI/CD, performance da JVM e deploy em nuvem.
8. Design de sistemas: juntar os conceitos em exercícios de arquitetura realistas.

O tópico de [COBOL](topics/legacy/cobol/README.md) corre em paralelo a partir da etapa 1 e vai ganhando peças a cada etapa (veja o README dele).

## Princípios do portfólio

- Java é a linguagem padrão para código executável neste repositório. A exceção é o tópico de COBOL, que existe justamente para estudar integração com sistemas legados.
- Preferir documentação oficial e explicar os conceitos com minhas próprias palavras.
- Não commitar credenciais, tokens, dados privados nem segredos reais.
- Não adicionar ferramentas só para aumentar a lista de tecnologias; explicar por que cada uma é útil.
- Quando um estudo virar uma aplicação completa, considerar dar a ela um repositório próprio e linkar aqui.

## Referências principais

- [Dev.java](https://dev.java/learn/)
- [Spring Boot](https://docs.spring.io/spring-boot/index.html)
- [Spring Security](https://docs.spring.io/spring-security/reference/)
- [JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
- [PostgreSQL](https://www.postgresql.org/docs/)
- [Apache Kafka](https://kafka.apache.org/documentation/)
- [Docker](https://docs.docker.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [GnuCOBOL](https://gnucobol.sourceforge.io/)

---
Laboratório pessoal de estudos de engenharia, com foco em Java.
