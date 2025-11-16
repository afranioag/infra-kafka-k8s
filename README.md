# 🚀 Infra Kafka + LocalStack - Kubernetes

Infraestrutura compartilhada para Producer e Consumer services.

## 📦 Componentes

- **Zookeeper**: Coordenação do Kafka
- **Kafka**: Message broker
- **Kafka UI**: Interface web (http://minikube-ip:30080)
- **LocalStack**: Simula AWS S3

## 🏗️ Estrutura

```
infra-kafka-k8s/
├── namespace.yaml
├── zookeeper-deployment.yaml
├── kafka-deployment.yaml
├── kafka-ui-deployment.yaml
├── localstack-deployment.yaml
└── README.md
```

## 🚀 Deploy

### 1. Criar namespace
```bash
kubectl apply -f namespace.yaml
```

### 2. Deploy da infraestrutura
```bash
kubectl apply -f zookeeper-deployment.yaml
kubectl apply -f kafka-deployment.yaml
kubectl apply -f kafka-ui-deployment.yaml
kubectl apply -f localstack-deployment.yaml
```

Ou aplicar tudo de uma vez:
```bash
kubectl apply -f .
```

### 3. Verificar pods
```bash
kubectl get pods -n production -w
```

Aguarde todos ficarem `Running` (~2-3 minutos):
```
NAME                          READY   STATUS    RESTARTS   AGE
zookeeper-xxxxx               1/1     Running   0          2m
kafka-xxxxx                   1/1     Running   0          2m
kafka-ui-xxxxx                1/1     Running   0          2m
localstack-xxxxx              1/1     Running   0          2m
```

## 🔍 Acessar Kafka UI

```bash
# Obter IP do Minikube
minikube ip

# Acessar no navegador
http://<MINIKUBE-IP>:30080
```

## 🪣 Verificar bucket S3 criado

```bash
# Entrar no pod do LocalStack
kubectl exec -it -n production deployment/localstack -- bash

# Listar buckets
awslocal s3 ls

# Saída esperada:
# 2024-XX-XX XX:XX:XX csv-bucket
```

## 📊 Services disponíveis (DNS interno)

Para aplicações dentro do cluster:

- **Kafka**: `kafka-service:9092`
- **Kafka (interno)**: `kafka-service:29092`
- **Zookeeper**: `zookeeper-service:2181`
- **LocalStack**: `localstack-service:4566`

## 🔧 Troubleshooting

### Pods não iniciam

```bash
# Ver logs
kubectl logs -n production deployment/kafka
kubectl logs -n production deployment/localstack

# Descrever pod (ver eventos)
kubectl describe pod -n production <POD-NAME>
```

### Kafka não conecta

```bash
# Verificar se Zookeeper está rodando
kubectl get pods -n production -l app=zookeeper

# Testar conectividade
kubectl exec -it -n production deployment/kafka -- \
  kafka-broker-api-versions --bootstrap-server localhost:9092
```

### LocalStack não cria bucket

```bash
# Ver logs de inicialização
kubectl logs -n production deployment/localstack

# Executar script manualmente
kubectl exec -it -n production deployment/localstack -- \
  awslocal s3 mb s3://csv-bucket
```

## 🗑️ Limpar tudo

```bash
# Deletar todos os recursos
kubectl delete namespace production

# Ou deletar individualmente
kubectl delete -f .
```

## 💾 Persistência

Os dados são mantidos em PersistentVolumeClaims:
- `kafka-data-pvc` (2Gi)
- `zookeeper-data-pvc` (1Gi)
- `zookeeper-logs-pvc` (500Mi)
- `localstack-data-pvc` (1Gi)

**Se deletar o pod, os dados permanecem!**

Para limpar dados:
```bash
kubectl delete pvc -n production --all
```

## 📈 Recursos Utilizados

| Componente | CPU Request | Memory Request | CPU Limit | Memory Limit |
|------------|-------------|----------------|-----------|--------------|
| Zookeeper  | 250m        | 256Mi          | 500m      | 512Mi        |
| Kafka      | 500m        | 1Gi            | 1000m     | 2Gi          |
| Kafka UI   | 100m        | 256Mi          | 250m      | 512Mi        |
| LocalStack | 250m        | 512Mi          | 500m      | 1Gi          |
| **TOTAL**  | **1100m**   | **~2Gi**       | **2250m** | **~4Gi**     |

**Certifique-se que seu Minikube tem recursos suficientes:**
```bash
minikube start --cpus=4 --memory=6144
```