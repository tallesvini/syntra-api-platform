<h1 align="center">🛡️ Syntra API Platform</h1>

<p align="center">
  Plataforma para gestão e governança de APIs: clientes, credenciais, planos e multi-tenancy.
</p>

<p align="center">
  <img alt=".NET 9" src="https://img.shields.io/badge/.NET-9-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img alt="C#" src="https://img.shields.io/badge/C%23-13-239120?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-2022-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img alt="Status" src="https://img.shields.io/badge/status-em%20desenvolvimento-F59E0B?style=for-the-badge"/>
</p>

---

## 📖 Sobre

O Syntra centraliza o cadastro e o controle de quem consome as APIs de uma organização. Cada consumidor é registrado como um **cliente de API**, recebe credenciais próprias e fica vinculado a um tenant e a um plano.

O projeto também é um estudo aplicado de arquitetura: um **monólito modular** em .NET 9, com **DDD**, **CQRS** e **Vertical Slice**, em que cada decisão relevante está registrada em um ADR.

## 📊 Estado atual

| Situação | Itens |
|---|---|
| ✅ Implementado | Módulo Management: cadastro e consulta de clientes de API · geração de credenciais com hash PBKDF2-SHA256 · CQRS com MediatR · validação com FluentValidation · persistência com EF Core e SQL Server · documentação OpenAPI com Scalar |
| 🧩 Modelado no domínio | Tenants e assinaturas · planos e funcionalidades · usuários, papéis e permissões · faturas e pagamentos |
| 🗺️ Planejado | Autenticação JWT · rate limiting · auditoria de requisições · monitoramento de consumo · observabilidade · testes automatizados · front-end em React |

## ✨ Funcionalidades

- 🔑 **Clientes de API:** cadastro com nome e descrição, classificados como internos ou externos
- 🔐 **Credenciais seguras:** o segredo é gerado pela plataforma e armazenado apenas como hash (PBKDF2-SHA256, 100.000 iterações, salt aleatório)
- 🧾 **Validação de entrada:** regras por caso de uso com FluentValidation
- 📚 **Referência interativa da API:** OpenAPI com interface Scalar em ambiente de desenvolvimento

## 🏗️ Arquitetura

```text
apps/backend/src
├── Api/                 Host ASP.NET Core: compõe os módulos e expõe a API
├── Modules/
│   └── Management/
│       ├── Domain          Agregados, value objects, erros e contratos de repositório
│       ├── Application     Casos de uso (commands, queries, handlers, validators)
│       ├── Infrastructure  EF Core, configurações, repositórios e migrations
│       └── Presentation    Controllers e contratos HTTP
├── BuildingBlocks/      Abstrações de CQRS, persistência e segurança
├── SharedKernel/        Entidades base, value objects, Result e paginação
└── Infrastructure/      Infraestrutura compartilhada
```

**Princípios**

- Cada módulo é dono do seu domínio, dos seus dados e dos seus contratos
- Os casos de uso são organizados por fatia vertical (`CreateClient`, `GetByClientId`)
- O domínio não depende de infraestrutura; as dependências apontam para dentro

### 📐 Decisões de arquitetura (ADRs)

| ADR | Decisão |
|---|---|
| 0001 | Arquitetura Modular Monolith |
| 0002 | Domain-Driven Design |
| 0003 | CQRS |
| 0004 | Vertical Slice Architecture |
| 0005 | Persistência com Entity Framework Core |
| 0006 | Estratégia de multi-tenancy |
| 0007 | API Gateway |
| 0008 | Autenticação com JWT |

Os documentos completos estão em [`docs/adr`](docs/adr/README.MD).

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Linguagem e runtime | C# · .NET 9 |
| API | ASP.NET Core · OpenAPI · Scalar |
| Aplicação | MediatR · FluentValidation |
| Persistência | Entity Framework Core · SQL Server |
| Infraestrutura | Docker Compose |

## 🚀 Como executar

**Pré-requisitos:** .NET 9 SDK e Docker.

```bash
# 1. Clone o repositório
git clone https://github.com/tallesvini/syntra-api-platform.git
cd syntra-api-platform

# 2. Suba o banco de dados
docker compose -f docker/docker-compose.yml up -d

# 3. Aplique as migrations
dotnet ef database update \
  --project apps/backend/src/Modules/Management/Syntra.Modules.Management.Infrastructure \
  --startup-project apps/backend/src/Api/Syntra.Api

# 4. Execute a API
dotnet run --project apps/backend/src/Api/Syntra.Api
```

Em ambiente de desenvolvimento, a referência da API fica disponível em `/scalar`.

> 🔒 Configure a connection string com `dotnet user-secrets` ou variáveis de ambiente. Não versione credenciais.

## 🤝 Convenções do projeto

- 🌿 [Estratégia de branches](docs/branch-convention.md)
- 📝 [Padrão de commits](docs/commit-convention.md)

## 👤 Autor

**Talles Vinicius** · [GitHub](https://github.com/tallesvini) · [LinkedIn](https://www.linkedin.com/in/tallesvinicius/)
