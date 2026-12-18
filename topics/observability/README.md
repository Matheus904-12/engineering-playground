# Observabilidade para serviços Java

**Status:** Planejado

## Objetivos de estudo
- Logs estruturados, métricas, traces, correlation IDs e dashboards úteis.
- Golden signals: latência, tráfego, erros e saturação.
- Spring Boot Actuator e Micrometer.
- Qualidade dos alertas, cardinalidade, dados sensíveis e amostragem.

## Prática
Adicionar Actuator e Micrometer a um serviço Java, expor health e métricas de forma adequada e rastrear uma requisição num cenário de falha. Nunca expor os endpoints de gerenciamento publicamente sem controles de segurança pensados para isso.

## Fontes
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/)
- [OpenTelemetry](https://opentelemetry.io/docs/)
