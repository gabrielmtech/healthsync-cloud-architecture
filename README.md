# HealthSync - Arquitetura Cloud Native

## Visão Executiva

O HealthSync é uma plataforma de saúde pública voltada para o combate a endemias por meio de Inteligência Artificial. O sistema auxilia agentes de saúde na identificação de áreas de risco, otimização de rotas e tomada de decisões em campo.

A solução foi concebida para apoiar equipes de vigilância epidemiológica, permitindo maior eficiência operacional, redução de custos com deslocamentos e melhor direcionamento das ações preventivas.

## Problema Resolvido

- Otimização de deslocamentos dos agentes de saúde;
- Previsão de áreas com maior risco de infestação;
- Suporte à operação offline em regiões com conectividade limitada;
- Melhor gestão das equipes e atividades de campo;
- Apoio à tomada de decisão através de análises preditivas.

---

## Estado Atual da Fase 4

O HealthSync evoluiu de uma arquitetura baseada em camadas para uma arquitetura orientada a Microsserviços preparada para implantação em ambiente de nuvem.

A nova arquitetura incorpora mecanismos de escalabilidade horizontal, comunicação híbrida (síncrona e assíncrona), padrões de resiliência e suporte a operação offline.

---

## Diagrama C4 – Nível 2 (Containers)

```mermaid
flowchart LR

Agent[Agente de Saúde]
Manager[Gestor de Saúde]

Mobile[Mobile App]
Web[Web Admin]

Gateway[API Gateway]

Users[MS Usuários]
Inspections[MS Vistorias]
AI[MS Predição IA]
Notify[MS Notificações]

Rabbit[(RabbitMQ)]

DB1[(PostgreSQL Usuários)]
DB2[(PostgreSQL Vistorias)]
DB3[(PostgreSQL IA)]

Agent --> Mobile
Manager --> Web

Mobile --> Gateway
Web --> Gateway

Gateway --> Users
Gateway --> Inspections
Gateway --> AI

Users --> DB1
Inspections --> DB2
AI --> DB3

Inspections --> Rabbit
Rabbit --> Notify
Rabbit --> AI
```

## Architecture Decision Records (ADRs)

- [ADR 0001 – Estratégia de Nuvem e Escalabilidade](docs/adrs/0001-estrategia-nuvem.md)
- [ADR 0002 – Padrão de Resiliência](docs/adrs/0002-padrao-resiliencia.md)
- [ADR 0003 – Modelo de Comunicação](docs/adrs/0003-modelo-comunicacao.md)

## Software Architecture Document (SAD)

- [SAD Fase 3](docs/sad/sad-fase3.md)

## Tecnologias Propostas

- Mobile App
- Web Admin
- API Gateway
- Microsserviços
- RabbitMQ
- PostgreSQL
- Docker
- AWS Cloud
- Inteligência Artificial

## Como Executar

Esta entrega possui foco arquitetural e documental.

Os documentos, diagramas, ADRs e SAD descrevem a arquitetura proposta para implantação em ambiente produtivo.

## Benefícios da Arquitetura

- Escalabilidade horizontal
- Alta disponibilidade
- Baixo acoplamento
- Tolerância a falhas
- Facilidade de manutenção

## Referências

- Pressman
- Sommerville
- Richards & Ford
- Sam Newman
