# ⚙️ DevOps, Infraestrutura & Confiabilidade (SRE)

Prompts e templates para garantir que o software seja implantado com segurança e opere de forma resiliente em ambientes de produção de alta escala.

---

## 1. Hardening de CI/CD & Automação de AppSec
* **Arquivo:** `prompts/devops/cicd_pipeline.md`
* **Escopo:** Prevenção de script injection em GitHub Actions/GitLab CI, autenticação via OIDC com provedores de nuvem (sem chaves estáticas), pinning de actions por SHA256 e isolamento de runners.
* **Comando:**
  ```markdown
  @[.claude/prompts/devops/cicd_pipeline.md]
  Audite os workflows de CI/CD contra script injection e configure autenticação OIDC com pinning SHA256.
  ```

---

## 2. IaC, Docker & Kubernetes
* **Arquivo:** `prompts/devops/iac_docker_k8s.md`
* **Escopo:** Terraform IAM com menor privilégio, Dockerfiles multi-stage e rootless, Kubernetes `securityContext`, NetworkPolicies e Readiness/Liveness Probes.
* **Comando:**
  ```markdown
  @[.claude/prompts/devops/iac_docker_k8s.md]
  Audite Dockerfiles e manifestos Kubernetes garantindo securityContext restrito e limites de recursos.
  ```

---

## 3. Resiliência & Observabilidade
* **Arquivo:** `prompts/devops/resilience_observability.md`
* **Escopo:** Workers assíncronos com Dead Letter Queues (DLQ), Circuit Breakers, tracing distribuído com OpenTelemetry e Graceful Shutdown.
* **Comando:**
  ```markdown
  @[.claude/prompts/devops/resilience_observability.md]
  Audite os workers de mensageria, configure retry com DLQ, OpenTelemetry e graceful shutdown.
  ```

---

## 📋 Modelos de CI/CD Prontos para Uso (`examples/ci-cd/`)

Disponibilizamos arquivos prontos para copiar e colar na esteira de integração contínua do seu projeto:

* **GitHub Actions:** [`examples/ci-cd/github-actions-audit.yml`](https://github.com/brunoez/skills-prompts/blob/main/examples/ci-cd/github-actions-audit.yml)  
  *Executa o agente em Pull Requests, publica o arquivo `results.sarif` na aba Security do GitHub, salva o PDF como artefato de build e sincroniza com GitHub Issues / Jira.*
* **GitLab CI:** [`examples/ci-cd/gitlab-ci-audit.yml`](https://github.com/brunoez/skills-prompts/blob/main/examples/ci-cd/gitlab-ci-audit.yml)  
  *Integração nativa com GitLab SAST reports, retenção de relatórios PDF e sincronização com GitLab Issues & Boards.*

### 🎫 Sincronizadores Automáticos de Tickets (Zero Duplicatas)
* **GitHub Issues:** [`examples/ci-cd/github_issues_sync.py`](https://github.com/brunoez/skills-prompts/blob/main/examples/ci-cd/github_issues_sync.py) — Cria issues detalhadas com labels `severity:critical`/`high` de forma nativa via `${{ secrets.GITHUB_TOKEN }}`.
* **GitLab Issues & Boards:** [`examples/ci-cd/gitlab_issues_sync.py`](https://github.com/brunoez/skills-prompts/blob/main/examples/ci-cd/gitlab_issues_sync.py) — Cria issues no GitLab com scoped labels (`severity::critical`) para quadros de gestão.
* **Jira (Atlassian):** [`examples/ci-cd/jira_sync.py`](https://github.com/brunoez/skills-prompts/blob/main/examples/ci-cd/jira_sync.py) — Cria cards de Bug via Jira REST API v3 com formatação rica ADF e consulta JQL anti-duplicação.
