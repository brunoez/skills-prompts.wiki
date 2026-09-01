# ⚙️ DevOps, Infraestrutura & Confiabilidade (SRE)

Prompts para garantir que o software seja implantado com segurança e opere de forma resiliente em ambientes de produção de alta escala.

---

## 1. Hardening de CI/CD
* **Arquivo:** `prompts/devops/cicd_pipeline.md`
* **Escopo:** Prevenção de script injection em GitHub Actions/GitLab CI, autenticação via OIDC com provedores de nuvem (sem chaves estáticas) e pinning de actions por SHA256.

---

## 2. IaC, Docker & Kubernetes
* **Arquivo:** `prompts/devops/iac_docker_k8s.md`
* **Escopo:** Terraform IAM com menor privilégio, Dockerfiles multi-stage e rootless, Kubernetes `securityContext`, NetworkPolicies e Readiness/Liveness Probes.

---

## 3. Resiliência & Observabilidade
* **Arquivo:** `prompts/devops/resilience_observability.md`
* **Escopo:** Workers assíncronos com Dead Letter Queues (DLQ), Circuit Breakers, tracing distribuído com OpenTelemetry e Graceful Shutdown.
