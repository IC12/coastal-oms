# 🏖️ CoastalOms — Portal de Pedidos e Checkout de Viagens Litorâneas

## 🧭 1. Visão Geral do Projeto

* **Tipo de Sistema:** Portal de Pedidos e Checkout Transacional (**Mini-OMS — *Order Management System - Sistema de Gerenciamento de Pedidos***), estruturado em arquitetura moderna desacoplada (Web API em .NET + SPA em Angular). Diferente de um ERP completo, o sistema foca exclusivamente no fluxo crítico de vendas, reserva de inventário e integrações externas.
* **Domínio de Negócio:**
  * **Vertical:** Turismo e Hospitalidade (subdomínio de *OTA — Online Travel Agency*), simulando uma plataforma escalável de venda de pacotes turísticos e passeios para **destinos de praia e litoral** (ex.: Arraial do Cabo, Búzios, Porto de Galinhas, Florianópolis).
  * **Núcleo Transacional (Transversal):** Gestão de pedidos, controle de vagas sob alta demanda, processamento de pagamentos e emissão assíncrona de vouchers com parceiros externos (pousadas, resorts e operadoras de passeios).

---

## 🎯 2. Objetivos da Aplicação

Explorar na prática conceitos avançados de engenharia de software e resiliência em sistemas distribuídos, incluindo:

* **Arquitetura Híbrida (Síncrona e Assíncrona):** Reserva imediata de vagas e cobrança síncrona, combinadas com emissão assíncrona de vouchers via mensageria com **RabbitMQ** (garantindo que nenhum pedido se perca caso parceiros externos fiquem fora do ar).
* **Controle de Concorrência:** Prevenção de *overselling* (venda acima do estoque disponível) em cenários de múltiplos acessos simultâneos às últimas vagas de um destino.
* **Resiliência e Falhas de Integração:** Uso de políticas de *Retry*, *Timeout*, *Circuit Breaker* e **Chaves de Idempotência** para evitar cobranças duplicadas durante instabilidades de APIs externas.
* **Observabilidade Orientada a Dados:** Coleta de métricas e rastreamento distribuído (*tracing*) ponta a ponta utilizando **OpenTelemetry** e **Grafana**.
* **Performance e Qualidade:** Otimização de consultas no banco de dados **PostgreSQL** com **Entity Framework Core** (análise de planos de execução, índices e `.AsNoTracking()`) e **testes de integração orientados a riscos**.

---

## 📐 3. Princípios de Engenharia e Design

### ⚙️ Arquitetura e Sistemas Distribuídos
* **Idempotência (Ponta a Ponta):** Garantia de que requisições ou mensagens repetidas produzam o mesmo resultado sem efeitos colaterais, utilizando **Chaves de Idempotência (`Idempotency-Key`)** no checkout HTTP e **Consumidores Idempotentes** nas filas do RabbitMQ.
* **Design para Falhas (*Design for Failure*):** Proteção contra lentidão e quedas de parceiros externos utilizando **Timeout**, **Retry com Exponential Backoff** e **Circuit Breaker** (Polly).
* **Consistência de Dados:** Controle de concorrência otimista (`xmin` / `[ConcurrencyCheck]`) e pessimista (`FOR UPDATE`) no PostgreSQL para proteger o inventário de vagas.
* **Testes Orientados a Riscos (*Risk-Based Testing*):** Priorização de testes nos fluxos de maior impacto financeiro e operacional utilizando infraestrutura real via **Testcontainers**.

### 🧱 Desenvolvimento e Código Limpo
* **SOLID:** Aplicação rigorosa de Responsabilidade Única (SRP), Aberto/Fechado (OCP) para expansão de novos destinos/regras e Inversão de Dependência (DIP) com interfaces no backend .NET.
* **DRY (*Don't Repeat Yourself*):** Centralização de políticas de resiliência (Polly), tratamento global de exceções (*Middleware* no .NET) e anexação de tokens JWT (*Interceptors* no Angular).
* **KISS & YAGNI:** Foco exclusivo no núcleo crítico transacional (checkout, estoque e mensageria), evitando complexidades desnecessárias de um ERP completo.
* **Separation of Concerns (SoC):** Desacoplamento claro entre interface (Angular), regras de negócio (.NET), mensageria (RabbitMQ) e banco de dados (PostgreSQL).

---

## 🏗️ 4. Arquitetura de Sistema (Visão Macro / Fluxo em Tempo de Execução)

A aplicação segue o modelo **Cliente-Servidor Desacoplado com Processamento Híbrido (Síncrono + Assíncrono)**. Em tempo de execução, os componentes se comunicam da seguinte forma:

1. **Entrada e Segurança (Angular / k6 → .NET API):** O cliente envia a requisição de compra contendo o **Token JWT** (autenticação) e uma **`Idempotency-Key`** (prevenção de duplicidade).
2. **Processamento Síncrono (.NET API → PostgreSQL + WireMock Pagamento):** A API valida o token, reserva a vaga no **PostgreSQL** (aplicando controle de concorrência para evitar *overselling*) e consulta o **WireMock** (simulando o Gateway de Pagamento) protegido por políticas de resiliência (**Polly**).
3. **Desacoplamento Assíncrono (.NET API → RabbitMQ → Worker):** Com o pagamento aprovado, a API publica uma mensagem no **RabbitMQ** e responde rapidamente ao cliente. Em segundo plano, um **Worker (.NET)** consome essa fila e aciona o **WireMock** (simulando a API da Pousada/Operadora) para emitir o voucher — garantindo que nenhum pedido se perca se o parceiro cair.
4. **Observabilidade Contínua (OpenTelemetry → Stack Grafana):** Tanto a API quanto o Worker enviam métricas e rastreamento distribuído (*traces*) para o **OpenTelemetry**, que alimenta o **Grafana** (visualização), **Tempo** (rastreamento) e **Prometheus** (métricas).

---

## 💻 5. Arquitetura de Software (Visão Micro / Estrutura de Código)

```text
coastal-oms/
├── frontend/                             # Projeto Angular + PrimeNG (TypeScript) - Sem testes unitários
│   └── src/app/
│       ├── core/                         # Singleton: Auth/JWT, Interceptors (Idempotency-Key), Dark/Light Mode e PWA
│       ├── shared/                       # Componentes PrimeNG reutilizáveis, diretivas e pipes (Timezone local)
│       └── features/                     # Módulos de tela isolados (Login, Catálogo, Simulador de Carga e Histórico)
├── backend/                              # Solução .NET (CoastalOms.sln)
│   ├── src/
│   │   ├── CoastalOms.Domain/            # Entidades (Destination, TravelPackage, Order), Interfaces e Regras puras
│   │   ├── CoastalOms.Application/       # Casos de Uso (CreateOrderUseCase, IssueVoucherUseCase), DTOs e Idempotência
│   │   ├── CoastalOms.Infrastructure/    # EF Core (PostgreSQL), Polly (WireMock), RabbitMQ e OpenTelemetry
│   │   └── CoastalOms.Api/               # Controllers/Endpoints, Auth JWT, Middlewares e Background Worker
│   └── tests/                            # Projetos xUnit integrados à solução
│       ├── CoastalOms.UnitTests/         # Testes unitários rápidos (regras de negócio isoladas)
│       └── CoastalOms.IntegrationTests/  # Testes orientados a riscos (Testcontainers: PostgreSQL + RabbitMQ + WireMock)
├── load-tests/                           # Scripts externos de estresse e concorrência (Grafana k6)
└── docker-compose.yml                    # Infraestrutura local (PostgreSQL, RabbitMQ, WireMock e Stack Grafana)
```

### 🌊 Detalhamento das Camadas
* **Backend (.NET) — Clean Architecture Simplificada:** Separa o código-fonte (`src/`) em 4 camadas com inversão de dependência e agrupa os projetos xUnit (`tests/`) dentro da mesma solução `.NET`, facilitando a execução integrada no VS Code.
* **Frontend (Angular + PrimeNG) — Feature-Based Architecture:** Divide a aplicação em **Core** (serviços globais como tema Dark/Light, modo offline PWA, guarda de rotas e interceptors de JWT/`Idempotency-Key`), **Shared** (componentes visuais PrimeNG reutilizáveis e conversão de datas UTC para o timezone local) e **Features** (telas independentes carregadas sob demanda).
