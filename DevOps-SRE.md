# ⚙️ DevOps, Infraestrutura & Confiabilidade (SRE)

Prompts e templates para garantir que o software seja implantado com segurança e opere de forma resiliente em ambientes de produção de alta escala.

---

## 1. Hardening de CI/CD & Automação de AppSec
* **Arquivo:** `prompts/devops/cicd_pipeline.md`
* **Escopo:** Prevenção de script injection em GitHub Actions/GitLab CI, autenticação via OIDC com provedores de nuvem (sem chaves estáticas), pinning de actions por SHA256 e isolamento de runners.
* **Modelos Prontos para Clientes:** Disponibilizamos workflows prontos em `examples/ci-cd/github-actions-audit.yml` e `examples/ci-cd/gitlab-ci-audit.yml` para executar auditorias com IA em Pull Requests e publicar resultados na aba Security do GitHub via SARIF.

---

## 2. IaC, Docker & Kubernetes
* **Arquivo:** `prompts/devops/iac_docker_k8s.md`
* **Escopo:** Terraform IAM com menor privilégio, Dockerfiles multi-stage e rootless, Kubernetes `securityContext`, NetworkPolicies e Readiness/Liveness Probes.

---

## 3. Resiliência & Observabilidade
* **Arquivo:** `prompts/devops/resilience_observability.md`
* **Escopo:** Workers assíncronos com Dead Letter Queues (DLQ), Circuit Breakers, tracing distribuído com OpenTelemetry e Graceful Shutdown.
