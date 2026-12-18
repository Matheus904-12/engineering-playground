# Autenticação e JWT

**Status:** Planejado

## Objetivos de estudo
- Autenticação vs. autorização; sessões vs. tokens.
- Estrutura do JWT, assinatura, expiração, issuer, audience e validação.
- Hash de senhas, gestão de segredos, trade-offs do refresh token e revogação.
- Filter chain do Spring Security, roles, authorities e segurança em métodos.
- Riscos comuns: confiar em claims decodificadas sem verificação, vazar tokens e usar segredos fracos.

## Prática
Proteger uma API Java Spring Boot com Spring Security. Adicionar testes para acesso anônimo, token válido, token expirado e permissão insuficiente. Nunca commitar segredos reais.

## Fontes
- [Spring Security](https://docs.spring.io/spring-security/reference/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
