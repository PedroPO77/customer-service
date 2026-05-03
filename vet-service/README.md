# 🐾 Vet Service — Microserviço de Veterinários

**Projeto:** ASID — Sistemas de Informação Distribuídos  
**Grupo:** G01 | **Ano:** 2025/2026

---

## 📌 Contexto

Este microserviço é o **primeiro serviço extraído do monólito Spring PetClinic**, seguindo o padrão de migração **Strangler Fig**. A sua responsabilidade exclusiva é gerir o catálogo de veterinários e as suas especialidades.

Anteriormente, esta lógica residia no `VetController` do monólito, com acesso direto à base de dados partilhada. Agora, o `vet-service` tem a sua **própria base de dados isolada (Database per Service)** e expõe uma **API REST documentada**.

---

## 🏗️ Arquitetura

```
Utilizador / API Gateway
        │
        ▼
  [ Vet Service ]  ←── porta 8081
   ┌────────────┐
   │VetResource │  GET /api/vets
   │            │  GET /api/vets/{vetId}
   └─────┬──────┘
         │
   [ H2 Database ]  (vetdb — isolada)
```

### AS-IS vs TO-BE

|                   |       **AS-IS (Monólito)**        |    **TO-BE (Vet Service)**    |
|-------------------|-----------------------------------|-------------------------------|
| **Acesso**        | Direto via JPA partilhado         | API REST isolada              |
| **Base de Dados** | H2 partilhada com todos os módulos| H2 isolada (`vetdb`)          |
| **Porta**         | 8080 (monólito)                   | 8081 (microserviço)           |
| **Escalabilidade**| Escala o sistema inteiro          | Escala apenas este serviço    |

---

## 🚀 Como Correr

### Pré-requisitos
- Java 21+
- Maven 3.9+
- Docker Desktop

### Passo 1 — Subir a Stack de Observabilidade

Na pasta do monólito (`spring-petclinic-main`), executa:

```bash
docker compose up -d
```

Isto levanta os seguintes containers:

| Container       | Função                              | URL                      |
|-----------------|-------------------------------------|--------------------------|
| `otel-collector`| Recebe e distribui telemetria       | —                        |
| `jaeger`        | Traces distribuídos                 | http://localhost:16686   |
| `prometheus`    | Métricas de performance             | http://localhost:9090    |
| `loki`          | Logs centralizados                  | —                        |
| `grafana`       | Dashboard unificado                 | http://localhost:3000    |
| `mysql`         | Base de dados opcional              | —                        |
| `postgres`      | Base de dados opcional              | —                        |

### Passo 2 — Arrancar o Vet Service

Na pasta `vet-service`, executa:

```bash
mvn spring-boot:run
```

O serviço fica disponível em **http://localhost:8081**

### Passo 3 — Verificar que está a funcionar

```bash
# Listar todos os veterinários
curl http://localhost:8081/api/vets

# Ver detalhes de um veterinário específico
curl http://localhost:8081/api/vets/1

# Ver o estado de saúde do serviço
curl http://localhost:8081/actuator/health
```

---

## 📡 API REST

Documentação interativa (Swagger UI): **http://localhost:8081/swagger-ui.html**

| Método | Endpoint           | Descrição                            | Resposta                  |
|--------|--------------------|--------------------------------------|---------------------------|
| `GET`  | `/api/vets`        | Lista todos veterinários (paginada)  | `200 OK`                 |
| `GET`  | `/api/vets/{vetId}`| Detalhe de um veterinário por ID     | `200 OK` / `404 Not Found`|
| `GET`  | `/actuator/health` | Estado de saúde do serviço           | `200 OK`                  |

### Exemplo de Resposta — `GET /api/vets`

```json
{
  "content": [
    { "id": 1, "firstName": "James", "lastName": "Carter", "specialties": [] },
    { "id": 2, "firstName": "Helen", "lastName": "Leary", "specialties": [{ "id": 1, "name": "radiology" }] },
    { "id": 3, "firstName": "Linda", "lastName": "Douglas", "specialties": [{ "id": 3, "name": "dentistry" }, { "id": 2, "name": "surgery" }] }
  ],
  "totalElements": 6,
  "totalPages": 1,
  "pageSize": 20
}
```

---

## 📊 Observabilidade (OpenTelemetry — 3 Pilares)

Este serviço está instrumentado com **OpenTelemetry** e cobre os três pilares de observabilidade distribuída.

### Stack Completa

```
Vet Service
    │
    │  OTLP (HTTP :4318)
    ▼
OTel Collector
    ├──▶ Jaeger     → Traces   (rasto de cada pedido)
    ├──▶ Prometheus → Métricas (contadores, latências)
    └──▶ (debug log)

Logback (Loki4j)
    └──▶ Loki       → Logs centralizados

Grafana
    ├──▶ Prometheus (métricas)
    ├──▶ Jaeger     (traces)
    └──▶ Loki       (logs)
```

### O que é recolhido

| Pilar        | Ferramenta  | O que mostra                                  | URL                     |
|--------------|-------------|-----------------------------------------------|-------------------------|
| **Traces**   | Jaeger      | Rasto de cada pedido HTTP com duração por span| http://localhost:16686  |
| **Métricas** | Prometheus  | Contadores, latência, taxa de erro por rota   | http://localhost:9090   |
| **Logs**     | Grafana+Loki| Logs estruturados com `traceId` e `spanId`    | http://localhost:3000   |

### Ver Traces no Jaeger

1. Faz um pedido: `curl http://localhost:8081/api/vets`
2. Abre o **Jaeger**: http://localhost:16686
3. Em **Service**, seleciona `vet-service`
4. Clica **Find Traces**

### Ver Logs no Grafana (Loki)

1. Abre o **Grafana**: http://localhost:3000
2. Vai a **Explore** → datasource **Loki**
3. Usa a query: `{app="vet-service"}`
4. Clica **Run Query**

### Ver Métricas no Prometheus

Query útil para contar pedidos por rota:
```promql
http_server_requests_milliseconds_count{exported_job="vet-service"}
```

### Configuração OTLP (`application.yml`)

```yaml
management:
  tracing:
    sampling:
      probability: 1.0   # 100% dos pedidos são rastreados
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
    metrics:
      export:
        url: http://localhost:4318/v1/metrics
```

### Formato dos Logs (com Trace ID)

```
11:15:03 INFO  [vet-service,58dd1abbf16c,a2fb4a1d1a96] REST request to get all Vets
```

Formato: `[serviço, traceId, spanId]` — permite correlacionar qualquer log com o trace no Jaeger.

---

## 🔬 Resultados dos Testes de Observabilidade

Testes executados em sessão real com a stack completa operacional.

### Baseline AS-IS (Monólito)
*(Recolhida via JMeter — Relatório Intermédio G01)*

| Operação                 | Latência Média AS-IS |
|--------------------------|----------------------|
| Listagem de Veterinários | ~1800ms              |
| Detalhe de Veterinário   | ~2200ms              |

### Resultados TO-BE (Vet Service)

| Teste | Ferramenta    | Resultado                                                    |
|-------|---------------|--------------------------------------------------------------|
| 1     | API REST      | 6 veterinários em JSON paginado — serviço autónomo           |
| 2     | Jaeger        | 14 traces; latência estável **10–23ms** (cold start: ~250ms) |
| 3     | Prometheus    | Métricas por rota, método e código de resposta HTTP          |
| 4     | Grafana + Loki| 63 logs centralizados com `traceId` correlacionado           |

> Em regime estável, o `vet-service` responde **~80× mais rápido** que o monólito para a mesma operação, eliminando os JOINs com tabelas de owners, pets e visits.

---

## 🗂️ Estrutura do Projeto

```
vet-service/
├── src/
│   └── main/
│       ├── java/.../vet/
│       │   ├── web/
│       │   │   ├── VetResource.java           # REST Controller
│       │   │   └── GlobalExceptionHandler.java
│       │   ├── model/
│       │   │   ├── Vet.java                   # Entidade JPA
│       │   │   └── Specialty.java
│       │   ├── dto/
│       │   │   ├── VetDTO.java                # Data Transfer Object
│       │   │   └── SpecialtyDTO.java
│       │   └── repository/
│       │       └── VetRepository.java         # Acesso a dados
│       └── resources/
│           ├── application.yml                # Configuração principal (OTLP, Eureka, DB)
│           ├── logback-spring.xml             # Configuração de logs → Loki
│           └── data.sql                       # Dados de seed (6 veterinários)
├── pom.xml                                    # Dependências Maven (OTel, Loki4j, Swagger)
└── README.md                                  # Este ficheiro
```

---

## 🔗 Ligação ao Relatório (ASID — Semana 9)

| Secção do Relatório            | O que este serviço valida                                       |
|--------------------------------|-----------------------------------------------------------------|
| Workflow 1 (Add Vet / TO-BE)   | Serviço isolado, DB própria, API REST funcional                 |
| Proposta de Telemetria         | Stack OTel com 3 pilares: traces, métricas e logs centralizados |
| Baseline de Performance        | Latência TO-BE (10–23ms) vs AS-IS (~1800ms) documentada         |
| Observabilidade Correlacionada | `traceId` presente nos logs, ligando Loki ↔ Jaeger              |
