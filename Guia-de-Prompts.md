# 💡 Guia Rápido de Escolha de Prompts

Encontre abaixo o que você deseja executar e o comando direto correspondente:

---

### 🛡️ Segurança & AppSec (OWASP Standards)
* **Auditar segurança de APIs (OWASP ASTF 2023, GraphQL, gRPC e SARIF):**  
  `@[.agent/prompts/security/api.md] Execute a auditoria de APIs neste repositório e gere o relatório em PDF e SARIF.`
* **Procurar fraudes, falhas em regras de negócio e idempotência:**  
  `@[.agent/prompts/security/business.md] Audite as regras de negócio contra fraudes, race conditions (TOCTOU) e falta de idempotência.`
* **Checar vazamento de segredos e hashing com TruffleHog3 & Argon2id:**  
  `@[.agent/prompts/security/secrets.md] Configure o venv, execute o TruffleHog3 e faça a triagem de segredos e hashing.`
* **Auditar frontend contra DOM XSS, Trusted Types e CSRF:**  
  `@[.agent/prompts/security/frontend.md] Audite os componentes frontend contra DOM XSS, vazamento de tokens e CWV.`
* **Auditar menor privilégio, TLS, NoSQL e SQLi no banco:**  
  `@[.agent/prompts/security/db.md] Audite as queries, permissões de superuser, TLS e migrações contra SQLi e deadlocks.`
* **Verificar dependências, pacotes alucinados e gerar SBOM (SCA):**  
  `@[.agent/prompts/security/supply_chain.md] Audite as dependências contra pacotes alucinados, gere o SBOM e verifique CVEs.`
* **Mapear ameaças com STRIDE-per-Element e DFD:**  
  `@[.agent/prompts/security/threat_modeling.md] Faça a modelagem de ameaças STRIDE e DFD para a arquitetura desta aplicação.`
* **Auditar integrações com IA / LLMs contra Prompt Injection:**  
  `@[.agent/prompts/security/ai_appsec.md] Audite as integrações de IA contra Prompt Injection e Insecure Output.`

---

### 🎯 Arquitetura & Testes (Driven Developments)
* **Criar dicionário do projeto (CONTEXT.md e regras de IA):**  
  `@[.agent/prompts/driven-development/project_context.md] Crie o CONTEXT.md com o dicionário do projeto e os arquivos de regras de IA.`
* **Gerar documentação técnica completa (Docs-as-Code & C4):**  
  `@[.agent/prompts/driven-development/technical_documentation.md] Mapeie o projeto e gere o docs/architecture/ARCHITECTURE.md completo.`
* **Gerar e rodar a suíte completa de testes:**  
  `@[.agent/prompts/driven-development/test_suite_generator.md] Crie os testes que faltam neste projeto e execute até ficarem 100% verdes.`
* **Planejar feature com SDD e Schemas Zod:**  
  `@[.agent/prompts/driven-development/sdd_spec_driven.md] Crie o Software Design Document e os Schemas Zod para a nova feature.`
* **Criar testes de invasão, abuso e concorrência (SecDD):**  
  `@[.agent/prompts/driven-development/secdd_abuse_cases.md] Escreva testes de abuso simulando invasões e concorrência maliciosa.`
* **Modelar comportamento em Gherkin:**  
  `@[.agent/prompts/driven-development/bdd_behavior_driven.md] Modele os fluxos de negócio em arquivos .feature com sintaxe Gherkin.`
* **Aplicar TDD em nova lógica (Red-Green-Refactor):**  
  `@[.agent/prompts/driven-development/tdd_test_driven.md] Aplique TDD para criar os testes unitários antes de codificar a lógica.`
* **Validar contratos de API (CDD / Pact):**  
  `@[.agent/prompts/driven-development/cdd_contract_driven.md] Valide as rotas com a spec OpenAPI e configure testes de contrato Pact.`

---

### ⚙️ DevOps, CI/CD & SRE
* **Auditar CI/CD contra script injection e configurar OIDC:**  
  `@[.agent/prompts/devops/cicd_pipeline.md] Audite os workflows contra script injection, configure OIDC e pinning SHA256.`
* **Auditar Docker e Kubernetes:**  
  `@[.agent/prompts/devops/iac_docker_k8s.md] Audite Dockerfiles e K8s garantindo securityContext restrito e limites.`
* **Auditar resiliência de filas e OTel:**  
  `@[.agent/prompts/devops/resilience_observability.md] Audite os workers de fila, configure retry com DLQ e graceful shutdown.`
