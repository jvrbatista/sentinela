# Sentinela

Projeto de estudo e portfólio: monitoramento de transações financeiras e geração de alertas de fraude.

> **Status: em construção.** Por enquanto existe só a estrutura do módulo `sentinela-core`. Ainda não há regras de detecção, API nem integração com outros sistemas.

> **Aviso:** este projeto usa apenas **dados sintéticos**. Nenhum dado real de clientes, transações ou empresas é utilizado.

## Requisitos

- JDK 25
- Maven 3.9 ou superior

## Como compilar

```bash
cd sentinela-core
mvn -B verify
```

## Roadmap

| Etapa | Descrição | Status |
|---|---|---|
| Core | Domínio e regras de detecção em Java puro (`sentinela-core`) | em andamento |
| API | Exposição das funcionalidades via HTTP | planejado |
| Eventos | Processamento de transações por eventos | planejado |
| IA | Apoio à análise de alertas com IA | planejado |

As decisões de arquitetura ficam registradas em [`docs/adr`](docs/adr/README.md).
