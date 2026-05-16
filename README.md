# PetClinic — Migração para Microserviços

Migração do monólito Spring PetClinic para 3 microserviços independentes usando o **Strangler Fig Pattern**.

## Serviços

| Serviço | Porta | Responsabilidade |
|---|---|---|
| api-gateway | 8000 | Ponto de entrada (encaminhamento de pedidos) |
| customer-service | 8080 | Owners + Pets + PetTypes |
| vet-service | 8081 | Vets + Specialties |
| visit-service | 8082 | Visits |

## Comunicação entre serviços
- O **visit-service** valida remotamente o `petId` no **customer-service** antes de criar uma visita (chamada REST síncrona)
- **Circuit breaker** com Resilience4j: se o customer-service falhar, a visita é rejeitada com erro controlado

## Observabilidade — OpenTelemetry + Jaeger
- OpenTelemetry Java agent incluído em cada imagem Docker
- JVM arranca com `-javaagent` — sem alterações ao código da aplicação
- Traces enviados via OTLP para Jaeger all-in-one em Kubernetes

## Demonstração

### 1. Build das imagens

```bash
cd api-gateway && mvn package -DskipTests && docker build -t grupo1/api-gateway:latest .
cd ../customer-service && mvn package -DskipTests && docker build -t grupo1/customer-service:latest .
cd ../vet-service && mvn package -DskipTests && docker build -t grupo1/vet-service:latest .
cd ../visit-service && mvn package -DskipTests && docker build -t grupo1/visit-service:latest .
```

### 2. Deploy no Kubernetes

```bash
cd ../k8s
kubectl apply -f jaeger.yaml
kubectl apply -f api-gateway.yaml
kubectl apply -f customer-service.yaml
kubectl apply -f vet-service.yaml
kubectl apply -f visit-service.yaml
kubectl get pods
```

Resultado esperado: 5 pods em `Running`.

### 3. Expor localmente

```bash
kubectl port-forward svc/api-gateway 8000:8000 &
kubectl port-forward svc/customer-service 8080:8080 &
kubectl port-forward svc/vet-service 8081:8081 &
kubectl port-forward svc/visit-service 8082:8082 &
kubectl port-forward svc/jaeger 16686:16686 &
```

### 4. Gerar tráfego

```bash
# Criar owner
curl -X POST http://localhost:8000/owners \
  -H "Content-Type: application/json" \
  -d '{"firstName":"João","lastName":"Silva","address":"Rua A","city":"Lisboa","telephone":"912345678"}'

# Listar vets
curl http://localhost:8000/vets

# Criar visita (valida pet no customer-service)
curl -X POST http://localhost:8000/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Consulta de rotina"}'

# Testar circuit breaker
kubectl scale deployment customer-service --replicas=0
curl -X POST http://localhost:8000/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Teste fallback"}'
kubectl scale deployment customer-service --replicas=1
```

### 5. Traces no Jaeger

Abrir **http://localhost:16686** → selecionar `visit-service` → Find Traces.

Confirmar spans de `visit-service` e `customer-service` no mesmo trace.

### 6. Swagger

| Serviço | URL |
|---|---|
| customer-service | http://localhost:8080/swagger-ui.html |
| vet-service | http://localhost:8081/swagger-ui.html |
| visit-service | http://localhost:8082/swagger-ui.html |
