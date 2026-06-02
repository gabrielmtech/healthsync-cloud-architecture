# ADR 0002 - Padrão de Resiliência

## Status
Aceito

## Contexto
A API de IA é um componente crítico para o funcionamento do HealthSync.

## Decisão
Aplicar API Gateway, Circuit Breaker, Retry e Health Checks.

## Alternativas Rejeitadas
Comunicação REST direta sem mecanismos de proteção.

## Justificativa
Evitar propagação de falhas e aumentar disponibilidade do sistema.

## Trade-offs

### Benefícios
- Isolamento de falhas
- Melhor experiência do usuário
- Alta disponibilidade

### Desvantagens
- Complexidade operacional maior
- Necessidade de monitoramento

## Referências
Chris Richardson - Microservices Patterns
