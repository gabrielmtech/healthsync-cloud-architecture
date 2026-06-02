# ADR 0003 - Modelo de Comunicação

## Status
Aceito

## Contexto
Os microsserviços precisam trocar informações de forma eficiente.

## Decisão
Modelo híbrido utilizando REST e RabbitMQ.

## REST
- Login
- Consultas
- Cadastros

## RabbitMQ
- Notificações
- Processamento de eventos
- Integrações assíncronas

## Alternativas Rejeitadas

### Apenas REST
Maior acoplamento.

### Apenas Mensageria
Maior complexidade.

## Trade-offs

### Benefícios
- Escalabilidade
- Resiliência
- Baixo acoplamento

### Desvantagens
- Mais componentes para administrar

## Referências
Sam Newman - Building Microservices
