# Syntra API Platform

Plataforma para gestão e governança de APIs: cadastro de clientes de API, credenciais, planos e multi-tenancy. Backend em C# e .NET 9, organizado como monólito modular com DDD e CQRS.

> **Status:** em desenvolvimento. A tabela abaixo separa o que já está no código do que está planejado.

## Estado atual

| Situação | Itens |
|---|---|
| Implementado | Módulo Management: cadastro e consulta de clientes de API; geração de credenciais com hash PBKDF2-SHA256; CQRS com MediatR; validação com FluentValidation; persistência com EF Core e SQL Server; documentação OpenAPI com Scalar |
| Modelado no domínio | Tenants e assinaturas, planos e funcionalidades, usuários, papéis e permissões, faturas e pagamentos |
| Planejado | Autenticação JWT, rate limiting, auditoria de requisições, monitoramento de consumo, observabilidade, testes automatizados e front-end em React |

## Arquitetura

```text
apps/backend/src
├── Api/                 Host ASP.NET Core (composição dos módulos)
├── Modules/Management/  Domain · Application · Infrastructure · Presentation
├── BuildingBlocks/      Abstrações de CQRS, persistência e segurança
├── SharedKernel/        Entidades base, value objects, Result
└── Infrastructure/      Infraestrutura compartilhada
```

Cada módulo tem seu próprio domínio, casos de uso, persistência e contratos HTTP. As decisões de arquitetura estão registradas em [ADRs](docs/adr/README.MD):

- Monólito modular, DDD, CQRS e Vertical Slice
- Persistência com Entity Framework Core
- Estratégia de multi-tenancy
- API Gateway e autenticação com JWT

## Tecnologias

C# · .NET 9 · ASP.NET Core · Entity Framework Core · SQL Server · MediatR · FluentValidation · Scalar / OpenAPI · Docker

## Como executar

Pré-requisitos: .NET 9 SDK e Docker.

```bash
git clone https://github.com/tallesvini/syntra-api-platform.git
cd syntra-api-platform

# Banco de dados
docker compose -f docker/docker-compose.yml up -d

# Migrations
dotnet ef database update \
  --project apps/backend/src/Modules/Management/Syntra.Modules.Management.Infrastructure \
  --startup-project apps/backend/src/Api/Syntra.Api

# API
dotnet run --project apps/backend/src/Api/Syntra.Api
```

Em ambiente de desenvolvimento, a referência da API fica disponível em `/scalar`.

## Convenções

- [Estratégia de branches](docs/branch-convention.md)
- [Padrão de commits](docs/commit-convention.md)

## Autor

[Talles Vinicius](https://github.com/tallesvini)
