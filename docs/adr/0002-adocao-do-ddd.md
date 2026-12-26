# ADR 0002 - Adoção do Domain-Driven Design (DDD)

- **Status:** Aceito
- **Data:** 25/07/2026
- **Atualização v1:** 26/12/2026

## Contexto

Syntra é uma plataforma de gerenciamento e orquestração de rotas e APIs, seu diferencial é a praticidade de configurar diversas integrações em um único sistema.

## Decisão

Foi adotado o Domain-Driven Design (DDD) como abordagem
para modelagem e organização do domínio.

## DDD Estratégico

### Core Domain - Orquestração e gerenciamento centralizado
- Gerenciamento centralizado das APIs.
- Administração de ambiente e configuração personalizadas.
- Controle do ciclo de vida das APIs.
- Governança e monitoramento de rotas.

### Supporting Domain - Suporte à operação
- Configuração de escala sob demanda.

### Generic Domain - Gestão de assinaturas e cobrança
- Controle de planos.
- Gerenciamento de assinaturas.
- Processo de cobrança recorrente.
- Controle de inadimplência.

### Bounded Context

#### 1. Api Management

**Responsabilidade:** Gerenciar o ciclo de vida das APIs dentro da plataforma.

**Principais Conceitos:**
- API
- Ambiente
- Configuração
- Publicação
- Versionamento


#### 2. Identity & Access

**Responsabilidade:** Gerenciar usuários, autenticação e controle de acesso à plataforma.

**Principais Conceitos:**
- Usuários
- Perfis
- Papeis
- Autenticação
- Permissão


#### 3. API Gateway

**Responsabilidade:** Controlar e orquestrar o tráfego das requisições entre clientes e APIs.

**Principais Conceitos:**
- Rotas
- Políticas de acesso
- Rate limiting
- Load Balancer

### Justificativa da Classificação

**Core Domain:**
Representa o principal diferencial competitivo do Syntra,
permitindo centralizar e simplificar o gerenciamento
e a orquestração de APIs.

**Supporting Domain:**
Oferece suporte operacional à plataforma, permitindo
ajustar a capacidade de processamento conforme a demanda.

**Generic Domain:**
Representa funcionalidades comuns de gestão comercial,
que podem ser implementadas através de soluções externas.

### Context Map

#### Identity & Access → API Management

**Relacionamento:** Customer-Supplier

**Descrição:**
O contexto API Management consome os serviços de
autenticação e autorização disponibilizados pelo
Identity & Access para validar as operações dos usuários.

#### API Management → API Gateway

**Relacionamento:** Customer-Supplier

**Descrição:**
O API Gateway consome as configurações de APIs,
ambientes e rotas gerenciadas pelo API Management,
utilizando essas informações para executar o roteamento
das requisições.

### Estratégia de Integração

- Comunicação através de contratos bem definidos.
- Isolamento dos modelos de domínio.
- Evitar compartilhamento de entidades entre contextos.
- Definir eventos de domínio ou integração quando necessário.
