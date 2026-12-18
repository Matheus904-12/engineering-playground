# Tópico: COBOL e integração com Java

**Status:** Planejado  
**Última revisão:** 2026-12-18  
**Stack principal:** GnuCOBOL + Java / Spring Boot

> Exceção à regra de "Java por padrão" do repositório: este tópico existe para estudar como sistemas legados em COBOL convivem com serviços Java modernos, cenário comum em bancos.

## Problema que resolve

Bancos e seguradoras ainda rodam regras de negócio críticas em COBOL. Reescrever tudo é caro e arriscado, então o caminho mais comum é manter o núcleo legado e expor esse processamento por APIs modernas. Este tópico estuda os dois lados dessa fronteira.

## Conceitos principais

- As 4 divisões: `IDENTIFICATION`, `ENVIRONMENT`, `DATA` e `PROCEDURE`.
- Definição de dados com `PIC`, incluindo numéricos com decimal implícito (`PIC 9(7)V99`).
- Arquivos sequenciais: `SELECT`, `FD`, `OPEN`, `READ`, `WRITE`, `CLOSE`.
- Controle de fluxo com `PERFORM` e `EVALUATE`.
- Registros de tamanho fixo e formatação de relatórios.
- Processamento batch: entrada → validação → saída + arquivo de rejeições.

## Projeto guia: Conta Corrente Legacy + API

```text
[Cliente / Postman / front]
        ↓ HTTP (JSON)
[API Java - Spring Boot]
        ↓ grava o arquivo de entrada e chama o binário
[Programa COBOL - GnuCOBOL]
        ↓ processa e grava a saída
[API Java lê o resultado e devolve JSON]
```

**COBOL:** lê o arquivo de contas (número, titular, saldo) e o de transações (conta, tipo D/C, valor, data), valida (conta inexistente, saldo insuficiente, valor inválido), grava as contas com o saldo atualizado, gera o relatório e grava as rejeições com o motivo.

**Java (Spring Boot):**
- `POST /transacoes`: recebe um lote em JSON e converte para o layout de registro fixo
- `POST /processar`: executa o binário COBOL via `ProcessBuilder`
- `GET /contas/{numero}`: lê o arquivo de saída e devolve o saldo em JSON

O ponto central de estudo é a conversão entre JSON e registro de tamanho fixo, como `PIC 9(7)V99` ↔ `BigDecimal`, zeros à esquerda e decimal implícito.

## Como os outros tópicos alimentam o projeto

| Tópico | Peça no projeto |
|---|---|
| [Fundamentos de Java](../../java/core/README.md) | `BigDecimal`, `ProcessBuilder`, exceções, I/O de arquivos |
| [APIs REST com Spring Boot](../../java/spring-boot-rest/README.md) | Endpoints, DTOs, validação, respostas de erro |
| [Testes](../../java/testing/README.md) | JUnit da conversão de registros; teste de integração chamando o binário |
| [Docker](../../containers/docker/README.md) | Multi-stage: um estágio compila com GnuCOBOL, outro roda a API com a JRE |
| [CI/CD](../../ci-cd/github-actions/README.md) | Compilar COBOL e Java e rodar os testes a cada push |
| [Resiliência](../../resilience/README.md) (opcional) | Timeout e tratamento de falha na chamada ao binário |
| [Observabilidade](../../observability/README.md) (opcional) | Métricas por execução do batch (processadas e rejeitadas) |
| [SQL e JPA](../../database/sql-jpa/README.md) (opcional) | Histórico das execuções no PostgreSQL |
| [Kafka](../../messaging/kafka/README.md) (opcional) | Disparar o batch por evento em vez de HTTP |

## Etapas

- [ ] 1. Hello World em GnuCOBOL e um programa que lê e imprime o arquivo de contas
- [ ] 2. Aplicar as transações e gravar o arquivo de contas atualizado
- [ ] 3. Validações e arquivo de rejeições
- [ ] 4. Relatório formatado
- [ ] 5. Conversão JSON ↔ registro fixo em Java, com testes
- [ ] 6. API Spring Boot chamando o binário
- [ ] 7. Docker Compose e GitHub Actions
- [ ] 8. Mover a aplicação completa para um repositório próprio e linkar aqui

## Testes e verificação

- [ ] Arquivos de entrada de teste com a saída esperada para o programa COBOL
- [ ] Testes unitários da conversão de registros em Java
- [ ] Teste de integração da API executando o binário
- [ ] Saída esperada documentada

## Trade-offs e modos de falha

- Chamar o binário via processo é simples, mas cada execução custa a criação de um processo e a troca de dados por arquivo não escala para alto volume.
- Arquivos compartilhados exigem cuidado com execuções concorrentes.
- Erros no layout do registro (um campo deslocado) corrompem dados em silêncio; os testes de conversão são a principal proteção.
- GnuCOBOL não é o ambiente de mainframe (sem CICS, DB2, JCL); o projeto simula o padrão de integração, não o ambiente real.

## Questões de segurança

- Nunca montar o comando do processo com dados vindos da requisição.
- Validar tamanho e formato dos campos antes de gravar o registro fixo.
- Não usar dados reais de clientes nos arquivos de teste.

## O que aprendi

## Fontes
- [GnuCOBOL](https://gnucobol.sourceforge.io/)
- [Open Mainframe Project: COBOL Programming Course](https://github.com/openmainframeproject/cobol-programming-course)
- [Alura: Primeiros passos em COBOL](https://www.alura.com.br/conteudo/primeiros-passos-cobol)
- [Alura: COBOL: desenvolvendo aplicações](https://www.alura.com.br/conteudo/cobol-desenvolvendo-aplicacoes)
- Livro: *Beginning COBOL for Programmers*, Michael Coughlan (Apress)
- Livro: *Modern Mainframe Development*, Tom Taulli (O'Reilly)
