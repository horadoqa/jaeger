# Jaeger

[Jaeger](https://www.jaegertracing.io/) é uma plataforma open source de rastreamento distribuído (*Distributed Tracing*), utilizada para monitorar, analisar e diagnosticar aplicações baseadas em microsserviços.

Criado pela Uber em 2016, o projeto integra a **Cloud Native Computing Foundation (CNCF)** e ajuda equipes de engenharia a identificar gargalos de desempenho, latência e falhas em sistemas distribuídos.

## Como funciona?

O Jaeger acompanha uma requisição enquanto ela atravessa diferentes serviços de uma aplicação.

Cada operação é registrada como um **Span**, contendo informações como:

- Duração da operação;
- Horário de execução;
- Atributos e metadados;
- Informações sobre erros.

O conjunto desses spans forma um **Trace**, que permite visualizar o caminho completo da requisição e identificar onde ocorreram atrasos ou erros.

### Exemplo prático

Em uma aplicação de comércio eletrônico, uma requisição pode percorrer o seguinte fluxo:

```mermaid
flowchart TD
    A[API Gateway] --> B[Serviço de Pedidos]
    B --> C[Serviço de Pagamentos]
    C --> D[(Banco de Dados)]
```

O Jaeger permite analisar quanto tempo cada etapa consumiu, facilitando a identificação do componente responsável pela lentidão.

## Principais funcionalidades

A plataforma oferece recursos para investigação de problemas e observabilidade em arquiteturas distribuídas.

Entre eles estão:

- **Visualização de Traces:** permite acompanhar o caminho completo de uma requisição por meio de uma interface web.
- **Análise de dependências:** identifica como os serviços se comunicam.
- **Identificação de operações lentas:** facilita a localização de gargalos de desempenho.
- **Sampling:** permite controlar o volume de dados coletados.
- **Escalabilidade:** possibilita escalar os componentes de ingestão e consulta separadamente.

## Arquitetura e integração com OpenTelemetry

O Jaeger v2, lançado em novembro de 2024, utiliza o framework **OpenTelemetry Collector** como base arquitetural.

As aplicações podem enviar traces pelo protocolo **OTLP (OpenTelemetry Protocol)**, enquanto os componentes do Jaeger recebem, processam, armazenam e disponibilizam esses dados para consulta.

A integração funciona da seguinte maneira:

- **OpenTelemetry:** fornece os mecanismos de instrumentação e coleta dos dados.
- **Jaeger:** funciona como backend de rastreamento e visualização dos traces.

## Quando utilizar?

O Jaeger é especialmente útil em:

- Arquiteturas de microsserviços;
- Aplicações cloud-native;
- Ambientes Kubernetes;
- Sistemas distribuídos;
- Investigação de problemas de latência;
- Análise de gargalos de desempenho.

É uma alternativa relevante para equipes que procuram uma solução aberta de rastreamento, com controle sobre a infraestrutura e integração com OpenTelemetry.

**Importante:** o foco principal do Jaeger são os traces, não o armazenamento completo de métricas e logs.

## Documentação e projeto

O Jaeger possui documentação oficial, exemplos de implantação e código-fonte disponível publicamente.

Para novas aplicações, o projeto recomenda utilizar os SDKs do OpenTelemetry, pois os antigos clientes nativos do Jaeger foram descontinuados em 2022.

### Recursos oficiais

- [Documentação oficial do Jaeger](https://www.jaegertracing.io/docs/latest/)
- [Site oficial do Jaeger](https://www.jaegertracing.io/)
- [Repositório no GitHub](https://github.com/jaegertracing/jaeger)
- [Documentação do OpenTelemetry](https://opentelemetry.io/docs/)

---

**Hora do QA** – Compartilhando conhecimento sobre Qualidade de Software, automação de testes e performance.
