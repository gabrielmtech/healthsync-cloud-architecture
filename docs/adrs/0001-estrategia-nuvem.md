# ADR 0001 - Estratégia de Nuvem e Escalabilidade

## Status
Aceito

## Contexto
O crescimento do número de agentes de saúde exige uma arquitetura escalável e resiliente.

## Decisão
Utilizar AWS em modelo PaaS com containers Docker, ECS Fargate, RDS PostgreSQL e CloudWatch.

## Alternativas Rejeitadas

### IaaS
Maior controle, porém maior esforço operacional.

### Serverless
Boa elasticidade, porém maior complexidade para integração com IA.

## Justificativa
A escalabilidade horizontal permite crescimento gradual sem alteração da aplicação.

## Trade-offs

### Benefícios
- Escalabilidade horizontal
- Menor esforço operacional
- Alta disponibilidade

### Desvantagens
- Dependência do provedor cloud
- Custos variáveis

## Referências
Sommerville (2019)
Richards & Ford (2020)
