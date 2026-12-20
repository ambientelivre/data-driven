<div align="center">

# 🦉 Data Driven

**Stack de dados 100% open source em Kubernetes: uma alternativa livre a Databricks, Cloudera e Snowflake.**

Lakehouse com Iceberg, streaming, ETL, SQL distribuído, governança e orquestração, sem licença e sem vendor lock-in.
Nasce em **Kind** para laboratório e treinamento, e é desenhada para rodar em **Kubernetes bare metal**.

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![100% FLOSS](https://img.shields.io/badge/stack-100%25%20FLOSS-brightgreen.svg)](#-princípios)
[![Kubernetes](https://img.shields.io/badge/runs%20on-Kubernetes-326ce5.svg)](#-como-rodar)
[![Ambiente Livre](https://img.shields.io/badge/by-Ambiente%20Livre-0b7285.svg)](https://ambientelivre.com.br)

</div>

---

## 🎯 Objetivo

Reunir em um só repositório os manifests, charts e exemplos para subir uma **plataforma de dados completa** com software livre, do dado bruto ao SQL analítico:

- **Ingestão**: CDC com Debezium, Kafka e fluxos NiFi
- **Armazenamento**: object storage compatível com S3 + tabelas Apache Iceberg
- **Processamento**: Spark (batch) e Flink (streaming), com ETL visual em Apache Hop
- **Consulta**: Trino com SQL federado sobre o lakehouse
- **Orquestração**: Airflow executando pipelines como Pods no Kubernetes
- **Governança**: Apache Atlas (catálogo e linhagem) e Apache Ranger (autorização)

Tudo declarativo, versionado em Git e pronto para ser aplicado com `kubectl` e `helm`.

---

## 🧭 Princípios

1. **100% open source**: somente licenças FLOSS.
2. **Formatos abertos**: Parquet e Iceberg; seus dados não ficam presos a nenhum fornecedor.
3. **Cloud native**: cada componente roda como workload Kubernetes, preferindo *operators* oficiais ou da comunidade.
4. **Portável**: o que sobe no Kind sobe em um cluster kubeadm em servidores físicos.
5. **Validado em campo**: só entra na stack o que foi implementado de verdade, não apenas lido na documentação.

---

## 🏗️ Arquitetura

```
┌──────────────────────────────────────────────────────────────────────┐
│  CONSULTA        Trino (SQL federado)  ·  Spark SQL                  │
├──────────────────────────────────────────────────────────────────────┤
│  GOVERNANÇA      Apache Atlas (catálogo/linhagem) · Apache Ranger    │
├──────────────────────────────────────────────────────────────────────┤
│  ORQUESTRAÇÃO    Apache Airflow  →  KubernetesPodOperator            │
├──────────────────────────────────────────────────────────────────────┤
│  PROCESSAMENTO   Apache Spark · Apache Flink · Apache Hop            │
├──────────────────────────────────────────────────────────────────────┤
│  LAKEHOUSE       Apache Iceberg  +  Catálogo (Hive Metastore / REST) │
├──────────────────────────────────────────────────────────────────────┤
│  STORAGE         MinIO (S3 API)                                      │
├──────────────────────────────────────────────────────────────────────┤
│  INGESTÃO        Kafka (Strimzi) · Kafka Connect + Debezium · NiFi   │
├──────────────────────────────────────────────────────────────────────┤
│  PLATAFORMA      Kubernetes (Kind → kubeadm bare metal) · Helm       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🧱 Componentes

| Camada | Componente | Como é implantado | Pasta |
|---|---|---|---|
| Storage | **MinIO** | Manifest (Namespace, PVC, Deployment) | [`deploy/kind/minio`](deploy/kind/minio) |
| Catálogo | **Hive Metastore** (PostgreSQL) | Imagem própria + Helm values | [`deploy/kind/hive-metastore`](deploy/kind/hive-metastore) |
| Catálogo | **Iceberg REST Catalog** | Manifest (ConfigMap, Deployment, Service) | [`deploy/kind/spark`](deploy/kind/spark) |
| Consulta | **Trino** | Helm chart oficial + `values.yaml` | [`deploy/kind/trino`](deploy/kind/trino) |
| Batch | **Apache Spark** | Spark Kubernetes Operator + HPA + imagem com Iceberg | [`deploy/kind/spark`](deploy/kind/spark) |
| Streaming | **Apache Flink** | Flink Kubernetes Operator | [`deploy/kind/flink`](deploy/kind/flink) |
| Mensageria | **Kafka** | Operator Strimzi | [`deploy/kind/kafka`](deploy/kind/kafka) |
| CDC | **Kafka Connect + Debezium (PostgreSQL)** | KafkaConnect / KafkaConnector (Strimzi) | [`deploy/kind/kafka`](deploy/kind/kafka) |
| Fluxos de dados | **Apache NiFi** | NiFiKop (operator) + cert-manager | [`deploy/kind/nifi`](deploy/kind/nifi) |
| ETL visual | **Apache Hop** | Hop Server em Deployment | [`deploy/kind/hop`](deploy/kind/hop) |
| Orquestração | **Apache Airflow 3.x** | Helm chart oficial + `values.yaml` | [`deploy/kind/airflow`](deploy/kind/airflow) |
| Governança | **Apache Atlas** | Manifest + imagem própria | [`deploy/kind/atlas`](deploy/kind/atlas) |
| Autorização | **Apache Ranger** | Helm chart + PostgreSQL | [`deploy/kind/ranger`](deploy/kind/ranger) |
| Exemplos | **DAGs do Airflow** | Código Python | [`components/airflow/dags`](components/airflow/dags) |

---

## ⚖️ Equivalência com plataformas proprietárias

| Capacidade | Databricks | Cloudera | Snowflake | **Data Driven** |
|---|---|---|---|---|
| Formato de tabela | Delta Lake | Iceberg / Hive | Nativo / Iceberg | **Apache Iceberg** |
| Catálogo de metadados | Unity Catalog | Hive Metastore / Atlas | Horizon | **Hive Metastore + Iceberg REST + Atlas** |
| Processamento distribuído | Spark (Photon) | Spark / Impala | Warehouse virtual | **Spark + Flink** |
| SQL analítico | Databricks SQL | Impala / Hive | SQL nativo | **Trino** |
| Streaming / CDC | Structured Streaming | NiFi / Kafka | Snowpipe | **Kafka + Debezium + Flink + NiFi** |
| Orquestração | Workflows | Oozie / Airflow | Tasks | **Airflow** |
| Autorização e auditoria | Unity Catalog | Ranger | RBAC | **Apache Ranger** |
| Licença | Por DBU | Por nó/core | Por crédito | **Apache 2.0 / FLOSS** |
| Onde roda | Nuvem | Nuvem / on-prem | Nuvem | **Qualquer Kubernetes** |

> A proposta não é paridade função a função, e sim cobrir os casos de uso reais com formatos abertos e controle total da infraestrutura.

---

## 🚀 Como rodar

### Pré-requisitos

- Docker
- [Kind](https://kind.sigs.k8s.io/), `kubectl` e `helm`
- Recursos sugeridos para a stack completa: **16+ GB de RAM** e **8+ vCPUs**. Suba por partes se tiver menos.

### 1. Clonar e criar o cluster

```bash
git clone https://github.com/ambientelivre/data-driven.git
cd data-driven

kind create cluster --name data-driven
```

### 2. Subir os componentes (ordem sugerida)

```bash
# Storage
kubectl apply -f deploy/kind/minio/minio.yaml

# Streaming e CDC (Strimzi + Kafka Connect + Debezium)
# veja deploy/kind/kafka/README.md

# Catálogo + SQL
# Hive Metastore e Trino: deploy/kind/hive-metastore e deploy/kind/trino
kubectl apply -f deploy/kind/trino/trino-ns.yaml
helm repo add trino https://trinodb.github.io/charts
helm upgrade --install trino-cluster trino/trino \
  -f deploy/kind/trino/values.yaml \
  --namespace trino \
  --post-renderer ./deploy/kind/trino/remove-keystore.sh

# Processamento
# Spark: deploy/kind/spark  ·  Flink: deploy/kind/flink

# Orquestração
helm repo add apache-airflow https://airflow.apache.org
helm upgrade --install airflow apache-airflow/airflow \
  --namespace airflow --create-namespace \
  -f deploy/kind/airflow/values.yaml

# Governança
# Atlas: deploy/kind/atlas  ·  Ranger: deploy/kind/ranger
```

Cada pasta em `deploy/kind/<componente>` tem o seu próprio README com os detalhes, comandos de teste e dicas de depuração.

### 3. Testar o lakehouse

```sql
-- Trino
CREATE SCHEMA iceberg.demo WITH (location = 's3a://warehouse/demo/');

CREATE TABLE iceberg.demo.taxis (
  vendor_id BIGINT,
  trip_id BIGINT,
  trip_distance DOUBLE,
  fare_amount DOUBLE,
  store_and_fwd_flag VARCHAR
);
```

Exemplos de Spark com catálogo Iceberg (REST e Hive Metastore) estão em [`deploy/kind/spark/README.md`](deploy/kind/spark/README.md).

---

## 🔄 Fluxo de referência

1. **PostgreSQL** gera mudanças → **Debezium** (Kafka Connect) captura via CDC
2. **Kafka** (Strimzi) transporta os eventos
3. **Flink** ou **NiFi** tratam e gravam no lakehouse
4. **Spark** e **Hop** executam transformações em batch, disparados pelo **Airflow** como Pods
5. Os dados ficam em tabelas **Iceberg** no **MinIO**
6. **Trino** consulta o lake com SQL
7. **Atlas** registra metadados e linhagem; **Ranger** controla o acesso

---

## 📁 Estrutura do repositório

```
data-driven/
├── components/
│   └── airflow/dags/        # DAGs de exemplo (KubernetesPodOperator, Apache Hop)
├── deploy/
│   └── kind/                # Manifests, charts e imagens por componente
│       ├── airflow/   ├── atlas/     ├── flink/
│       ├── hive-metastore/ ├── hop/   ├── kafka/
│       ├── minio/     ├── nifi/      ├── ranger/
│       └── spark/     └── trino/
├── img/
├── LICENSE
└── README.md
```

---

## ⚠️ Segurança

Este repositório é de **laboratório e treinamento**. Os manifests e READMEs trazem **credenciais de exemplo** e imagens `latest` em alguns pontos. **Não use como está em produção.** Antes de levar para um ambiente real:

- Troque todas as senhas e chaves por *Secrets* (idealmente com Vault ou Sealed Secrets)
- Fixe as versões das imagens
- Habilite TLS e autenticação em todos os componentes expostos

---

## 🗺️ Roadmap

- [ ] README individual para MinIO, Hop e Flink
- [ ] Remover credenciais fixas dos manifests (Secrets)
- [ ] Script único de bootstrap do ambiente Kind
- [ ] Perfil para Kubernetes bare metal (kubeadm, Cilium, Longhorn, ArgoCD)
- [ ] Migração do object storage de MinIO para Ceph RGW
- [ ] SSO com Keycloak nos componentes
- [ ] Observabilidade (Prometheus, Grafana, Loki)
- [ ] Integração Atlas/Ranger com Trino e Spark
- [ ] Pipelines de exemplo ponta a ponta (CDC → Iceberg → Trino)

---

## 🎓 Treinamentos

Os componentes desta stack têm treinamento prático in-company na Ambiente Livre, com laboratórios baseados neste repositório.

👉 [Hacking Data Driven](https://ambientelivre.com.br/hacking-program/data-driven.html)

---

## 🤝 Contribuindo

1. Faça um fork
2. Crie uma branch: `git checkout -b feature/minha-melhoria`
3. Commit: `git commit -m "feat: descrição"`
4. Abra um Pull Request

Contribuições com experiência real de campo são muito bem-vindas. Abra uma *issue* para dúvidas, bugs ou sugestões de componentes.

---

## 📄 Licença

[Apache License 2.0](LICENSE). Cada componente da stack mantém a sua própria licença.

---

<div align="center">

**[Ambiente Livre](https://ambientelivre.com.br)** · 22 anos de open source · Curitiba, PR 🇧🇷

</div>
