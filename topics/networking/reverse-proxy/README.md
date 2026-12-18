# Proxy reverso e roteamento HTTP

**Status:** Planejado

## Objetivos de estudo
- Proxy reverso vs. proxy direto (forward); roteamento L4 vs. L7.
- Terminação TLS, headers, timeouts e limites de tamanho de requisição.
- Headers de encaminhamento e tratamento seguro do IP do cliente.
- Como aplicações Java se comportam atrás de um proxy.

## Prática
Rodar um serviço Java Spring Boot atrás do Nginx, configurar roteamento e timeouts e documentar o fluxo das requisições e o comportamento em falhas.

## Fontes
- [Documentação do NGINX](https://nginx.org/en/docs/)
- [Configuração de proxy no Spring Boot](https://docs.spring.io/spring-boot/reference/)
