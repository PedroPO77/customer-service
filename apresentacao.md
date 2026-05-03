# Apresentação — Migração PetClinic para Microserviços

---

## O que foi feito

Migração do monólito Spring PetClinic para 3 microserviços independentes, usando o **Strangler Fig Pattern**.

### Serviços criados

| Serviço | Porta | Responsabilidade |
|---|---|---|
| customer-service | 8080 | Owners + Pets + PetTypes |
| vet-service | 8081 | Vets + Specialties |
| visit-service | 8082 | Visits |

### Comunicação entre serviços
- O **visit-service** valida remotamente o `petId` no **customer-service** antes de criar uma visita (chamada REST síncrona)
- **Circuit breaker** com Resilience4j: se o customer-service falhar, a visita é rejeitada com erro controlado

### Observabilidade — OpenTelemetry + Jaeger
- Cada serviço tem o **OpenTelemetry Java agent** incluído na imagem Docker
- A JVM arranca com `-javaagent` — sem alterações ao código da aplicação
- Os traces são enviados via OTLP para **Jaeger all-in-one** em Kubernetes
- Permite visualizar pedidos distribuídos entre serviços na UI do Jaeger

### Infraestrutura Kubernetes
- Deployment + Service para cada microserviço
- Deployment + Service do Jaeger
- Variáveis OTEL configuradas nos Deployments

---

## Guião de Demonstração

### Passo 1 — Build das imagens

```bash
cd customer-service
mvn package -DskipTests
docker build -t grupo1/customer-service:latest .

cd ../vet-service
mvn package -DskipTests
docker build -t grupo1/vet-service:latest .

cd ../visit-service
mvn package -DskipTests
docker build -t grupo1/visit-service:latest .
```

### Passo 2 — Deploy no Kubernetes

```bash
cd ../k8s
kubectl apply -f jaeger.yaml
kubectl apply -f customer-service.yaml
kubectl apply -f vet-service.yaml
kubectl apply -f visit-service.yaml
```

Verificar que estão todos a correr:
```bash
kubectl get pods
```

Resultado esperado:
```
customer-service-xxx   1/1   Running
vet-service-xxx        1/1   Running
visit-service-xxx      1/1   Running
jaeger-xxx             1/1   Running
```

### Passo 3 — Expor localmente

```bash
kubectl port-forward svc/customer-service 8080:8080 &
kubectl port-forward svc/vet-service 8081:8081 &
kubectl port-forward svc/visit-service 8082:8082 &
kubectl port-forward svc/jaeger 16686:16686 &
```

### Passo 4 — Gerar tráfego

**Criar um owner:**
```bash
curl -X POST http://localhost:8080/owners \
  -H "Content-Type: application/json" \
  -d '{"firstName":"João","lastName":"Silva","address":"Rua A","city":"Lisboa","telephone":"912345678"}'
```

**Listar vets:**
```bash
curl http://localhost:8081/vets
```

**Criar uma visita** (valida pet no customer-service — mostra comunicação entre serviços):
```bash
curl -X POST http://localhost:8082/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Consulta de rotina"}'
```

**Testar o circuit breaker** (parar o customer-service e tentar criar visita):
```bash
kubectl scale deployment customer-service --replicas=0
curl -X POST http://localhost:8082/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Teste fallback"}'
# Deve retornar erro controlado, não uma exceção genérica
kubectl scale deployment customer-service --replicas=1
```

### Passo 5 — Ver os traces no Jaeger

Abrir no browser: **http://localhost:16686**

1. No campo **Service**, selecionar `visit-service`
2. Clicar **Find Traces**
3. Abrir o trace do `POST /visits`
4. Mostrar que o pedido gerou spans em `visit-service` **e** `customer-service` — rastreio distribuído

### Passo 6 — Swagger (opcional)

| Serviço | URL |
|---|---|
| customer-service | http://localhost:8080/swagger-ui.html |
| vet-service | http://localhost:8081/swagger-ui.html |
| visit-service | http://localhost:8082/swagger-ui.html |

---

## O que mostrar obrigatoriamente

1. `kubectl get pods` — 4 pods Running
2. Trace no Jaeger com spans de múltiplos serviços
3. Erro controlado quando customer-service está em baixo (circuit breaker)
