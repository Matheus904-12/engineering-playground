# Fundamentos de performance da JVM e do Java

**Status:** Planejado

## Objetivos de estudo
- Heap vs. stack, garbage collection e pressão de alocação.
- Fazer profiling antes de otimizar; CPU, memória e latência.
- Thread pools, chamadas bloqueantes e dimensionamento de pools de conexão.
- Throughput vs. latência e noções de teste de carga.

## Prática
Fazer benchmark de um endpoint Java pequeno, registrar uma linha de base, mudar uma variável e comparar os resultados. Não fazer afirmações sobre performance sem medições.

## Fontes
- [Java Flight Recorder](https://docs.oracle.com/javacomponents/jmc-8/jfr-runtime-guide/)
- [OpenJDK](https://openjdk.org/)
