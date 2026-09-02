# ⚙️ DevOps, Infraestrutura & Confiabilidade (SRE)

Prompts e templates para garantir que o software seja implantado com segurança e opere de forma resiliente em ambientes de produção de alta escala.

---

## 1. Hardening de CI/CD & Automação de AppSec
* **Arquivo:** `prompts/devops/cicd_pipeline.md`
* **Escopo:** Prevenção de script injection em GitHub Actions/GitLab CI, autenticação via OIDC com provedores de nuvem (sem chaves estáticas), pinning de actions por SHA256 e isolamento de runners.
* **Modelos Prontos para Clientes (`examples/ci-cd/`):**
  * `github-actions-audit.yml`: Workflow para auditoria de PRs, publicação no GitHub Security (SARIF), relatórios PDF e criação automática de tickets no **GitHub Issues** e **Jira**.
  * `gitlab-ci-audit.yml`: Pipeline para GitLab CI com suporte a relatórios SAST e criação automática de cards nos **GitLab Issue Boards**.
  * `github_issues_sync.py`: Sincronizador autônomo com GitHub Issues com prevenção de duplicatas.
  * `gitlab_issues_sync.py`: Sincronizador autônomo com GitLab Issues & Boards com scoped labels.
  * `jira_sync.py`: Sincronizador autônomo com a API REST v3 do Jira.

---

## 2. IaC, Docker & Kubernetes
* **Arquivo:** `prompts/devops/iac_docker_k8s.md`
* **Escopo:** Terraform IAM com menor privilégio, Dockerfiles multi-stage e rootless, Kubernetes `securityContext`, NetworkPolicies e Readiness/Liveness Probes.

---

## 3. Resiliência & Observabilidade
* **Arquivo:** `prompts/devops/resilience_observability.md`
* **Escopo:** Workers assíncronos com Dead Letter Queues (DLQ), Circuit Breakers, tracing distribuído com OpenTelemetry e Graceful Shutdown.
