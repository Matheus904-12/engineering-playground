# CI/CD com GitHub Actions para Java

**Status:** Planejado

## Objetivos de estudo
- Build, testes, empacotamento e publicação de artefatos.
- Cache de dependências do Maven/Gradle e matrizes de versões do Java.
- Proteção de branch, pull requests, secrets e privilégio mínimo.
- Manter os workflows reproduzíveis e não expor credenciais nos logs.

## Prática
Criar um workflow que faça checkout do repositório, configure o Java, rode os testes unitários e gere o artefato Spring Boot a cada pull request.

## Fontes
- [Documentação do GitHub Actions](https://docs.github.com/actions)
- [Maven](https://maven.apache.org/guides/)
