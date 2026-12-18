# Balanceamento de carga

**Status:** Planejado

## Objetivos de estudo
- Round robin, least connections, roteamento com pesos e health checks.
- Balanceamento L4 vs. L7, sticky sessions e serviços stateless.
- Readiness vs. liveness, draining e desligamento gracioso.
- Retries, timeouts e por que retries podem piorar uma sobrecarga.

## Prática
Rodar duas instâncias de uma API Java pequena atrás de um load balancer, observar a distribuição das requisições, derrubar uma instância e registrar os resultados.

## Fontes
- [Documentação do NGINX](https://nginx.org/en/docs/)
- [AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/)
