# Tutorial de Demonstração — Telemetria e Observabilidade

**Objetivo:** mostrar traces distribuídos entre microserviços usando OpenTelemetry + Jaeger.

**Tempo estimado:** 10 minutos.

---

## Pré-requisitos (verificar antes)

Abrir o **Docker Desktop** e confirmar que o Kubernetes está ativo (ícone verde no canto inferior esquerdo).

---

## Passo 1 — Construir as imagens Docker

Abrir um terminal na pasta do projeto e correr:

```bash
cd api-gateway
docker build -t grupo1/api-gateway:latest .

cd ../customer-service
docker build -t grupo1/customer-service:latest .

cd ../vet-service
docker build -t grupo1/vet-service:latest .

cd ../visit-service
docker build -t grupo1/visit-service:latest .
```

Verificar que as 3 imagens foram criadas:
```bash
docker images | grep grupo1
```

Deve aparecer:
```
grupo1/visit-service      latest   ...
grupo1/vet-service        latest   ...
grupo1/customer-service   latest   ...
```

---

## Passo 2 — Fazer o deploy no Kubernetes

```bash
cd ../k8s
kubectl apply -f jaeger.yaml
kubectl apply -f api-gateway.yaml
kubectl apply -f customer-service.yaml
kubectl apply -f vet-service.yaml
kubectl apply -f visit-service.yaml
```

Verificar que tudo está a correr (pode demorar 30 segundos):
```bash
kubectl get pods
```

Só avançar quando os 4 pods estiverem em `Running`:
```
NAME                                READY   STATUS    
customer-service-xxx                1/1     Running   
jaeger-xxx                          1/1     Running   
vet-service-xxx                     1/1     Running   
visit-service-xxx                   1/1     Running   
```

---

## Passo 3 — Expor os serviços localmente

Abrir **4 terminais separados** e correr um comando em cada:

**Terminal 1 (API Gateway):**
```bash
kubectl port-forward svc/api-gateway 8000:8000
```

**Terminal 2:**
```bash
kubectl port-forward svc/customer-service 8080:8080
```

**Terminal 3:**
```bash
kubectl port-forward svc/vet-service 8081:8081
```

**Terminal 4:**
```bash
kubectl port-forward svc/visit-service 8082:8082
```

**Terminal 5 (Jaeger UI):**
```bash
kubectl port-forward svc/jaeger 16686:16686
```

---

## Passo 4 — Gerar tráfego

Abrir um **6º terminal** e correr os seguintes comandos:

**Criar um dono:**
```bash
curl -s -X POST http://localhost:8000/owners \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Maria","lastName":"Santos","address":"Rua B","city":"Porto","telephone":"912345678"}' | echo
```

**Listar veterinários:**
```bash
curl -s http://localhost:8000/vets | echo
```

**Criar uma visita** *(este é o mais importante — envolve 2 serviços)*:
```bash
curl -s -X POST http://localhost:8000/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Consulta de rotina"}' | echo
```

---

## Passo 5 — Ver os traces no Jaeger

1. Abrir o browser em **http://localhost:16686**
2. No campo **Service** (dropdown), selecionar `visit-service`
3. Clicar no botão **Find Traces**
4. Clicar num trace da lista

**O que mostrar à professora:**
- O trace mostra o pedido `POST /visits` a passar pelo `visit-service`
- Dentro desse trace há um span para a chamada ao `customer-service` (validação do pet)
- Isto prova que o rastreio é **distribuído** — um pedido gera spans em múltiplos serviços

---

## Passo 6 — Demonstrar o Circuit Breaker (bónus)

Mostrar o que acontece quando o `customer-service` cai:

```bash
# Desligar o customer-service
kubectl scale deployment customer-service --replicas=0

# Tentar criar uma visita — deve retornar erro controlado, não um crash
curl -s -X POST http://localhost:8000/visits \
  -H "Content-Type: application/json" \
  -d '{"petId":1,"date":"2026-05-10","description":"Teste"}' | echo

# Ligar de novo
kubectl scale deployment customer-service --replicas=1
```

O sistema não cai — devolve uma resposta de erro limpa. Isso é o **circuit breaker**.

---

## Limpeza no fim

```bash
kubectl delete -f k8s/
```

---

## Resumo do que foi demonstrado

| Conceito | Onde se vê |
|---|---|
| Microserviços independentes | `kubectl get pods` — 4 pods separados |
| Comunicação entre serviços | Trace do `POST /visits` com spans no customer-service |
| Rastreio distribuído | Jaeger UI — http://localhost:16686 |
| Isolamento de falhas | Circuit breaker — erro controlado quando customer-service cai |
