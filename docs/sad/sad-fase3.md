# SAD - Software Architecture Document

## Introdução
Documento arquitetural do HealthSync.

## Objetivos
- Escalabilidade
- Disponibilidade
- Confiabilidade
- Operação offline

## Componentes
- Mobile App
- Web Admin
- API Gateway
- Microsserviço Usuários
- Microsserviço Vistorias
- Microsserviço IA
- Microsserviço Notificações
- RabbitMQ
- PostgreSQL

## Segurança
- JWT
- HTTPS
- Controle de acesso

## Resiliência
- Circuit Breaker
- Retry
- Health Checks

## Escalabilidade
Horizontal através de containers.

## Comunicação
REST para operações síncronas e RabbitMQ para eventos.

## Parecer Técnico Final

O HealthSync evoluiu para uma arquitetura cloud-native baseada em microsserviços, preparada para crescimento sustentável, alta disponibilidade e suporte a cenários reais de saúde pública com conectividade limitada.
