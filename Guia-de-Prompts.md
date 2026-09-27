# 💡 Guia Rápido de Escolha de Prompts (41 Prompts)

Encontre abaixo o que você deseja executar e o comando direto correspondente para o Claude Code, Cursor, VSCode ou Windsurf.

---

### 🛡️ 1. Segurança & AppSec (19 Prompts)

* **Conduzir uma Auditoria AppSec 360° em profundidade (OWASP ASTF, ASVS L2, Mantis e SARIF):**  
  `@[.claude/prompts/security/appsec_auditor.md]`  
  *Execute a auditoria de segurança em profundidade nesta aplicação e gere a matriz calibrada com SARIF.*

* **Auditar a segurança de APIs (OWASP API Top 10 2023, ASTF, GraphQL e gRPC):**  
  `@[.claude/prompts/security/api.md]`  
  *Execute a auditoria de APIs neste repositório e gere o relatório em PDF e SARIF.*

* **Auditar controle de acesso contra BOLA, IDOR e escalada de privilégio (C1/A01):**  
  `@[.claude/prompts/security/access_control.md]`  
  *Audite o controle de acesso e autorização deste repositório contra BOLA, IDOR e escalada.*

* **Auditar fluxos de autenticação, sessões, MFA e JWT (C7):**  
  `@[.claude/prompts/security/authn_identity.md]`  
  *Audite os fluxos de autenticação, gerenciamento de sessões e emissão de tokens JWT.*

* **Auditar validação de entrada, DTOs e Mass Assignment (C3):**  
  `@[.claude/prompts/security/input_validation.md]`  
  *Audite os endpoints e DTOs contra Mass Assignment, injeções e vazamento de stack traces.*

* **Auditar configurações seguras, headers HTTP, CORS e cookies (C5):**  
  `@[.claude/prompts/security/secure_config.md]`  
  *Audite as configurações de segurança, headers HTTP, CORS e cookies da aplicação.*

* **Auditar requisições de saída contra SSRF e DNS Rebinding (C10):**  
  `@[.claude/prompts/security/ssrf.md]`  
  *Audite todas as chamadas HTTP externas e webhooks contra Server-Side Request Forgery (SSRF).*

* **Encontrar fraudes, falhas em regras de negócio e idempotência:**  
  `@[.claude/prompts/security/business.md]`  
  *Audite as regras de negócio contra fraudes, race conditions (TOCTOU) e falta de idempotência.*

* **Auditar menor privilégio, TLS, NoSQL e SQLi no banco:**  
  `@[.claude/prompts/security/db.md]`  
  *Audite as queries, permissões de banco e migrações contra SQLi, NoSQL injection e concorrência.*

* **Auditar frontend contra DOM XSS, Trusted Types e CSRF:**  
  `@[.claude/prompts/security/frontend.md]`  
  *Audite os componentes frontend contra DOM XSS, vazamento de tokens e CWV.*

* **Checar vazamento de segredos e hashing com TruffleHog3 & Argon2id:**  
  `@[.claude/prompts/security/secrets.md]`  
  *Configure o venv, execute o TruffleHog3 e faça a triagem de segredos e hashing.*

* **Verificar dependências, pacotes alucinados (Slopsquatting) e gerar SBOM (SCVS):**  
  `@[.claude/prompts/security/supply_chain.md]`  
  *Audite as dependências contra pacotes alucinados, gere o SBOM e verifique CVEs.*

* **Mapear ameaças com STRIDE-per-Element e DFD:**  
  `@[.claude/prompts/security/threat_modeling.md]`  
  *Faça a modelagem de ameaças STRIDE e DFD para a arquitetura desta aplicação.*

* **Auditar integrações com IA / LLMs contra Prompt Injection (OWASP LLM):**  
  `@[.claude/prompts/security/ai_appsec.md]`  
  *Audite as integrações de IA contra Prompt Injection e Insecure Output.*

* **Aplicar correção adversarial Red/Blue com re-ataque (Google Mantis):**  
  `@[.claude/prompts/security/adversarial_patching.md]`  
  *Aplique o loop de correção adversarial Red/Blue com re-ataque para eliminar bypasses.*

* **Compor múltiplos achados em cadeias de ataque multi-stage (Kill Chains):**  
  `@[.claude/prompts/security/exploit_chaining.md]`  
  *Analise os achados desta aplicação e componha cenários de exploit chaining / kill chains.*

* **Minerar histórico Git em busca de regressões e invariantes:**  
  `@[.claude/prompts/security/vcs_security_history.md]`  
  *Mine o histórico de commits do repositório em busca de regressões e invariantes de segurança.*

* **Ter um conselheiro defensivo em tempo real durante a escrita de código:**  
  `@[.claude/prompts/security/sec_advisor.md]`  
  *Atue como Developer Security Advisor e avalie este trecho de código em tempo real.*

---

### 🎯 2. Driven Developments, Arquitetura & Testes (12 Prompts)

* **Fazer validação holística 360° da aplicação sem overkill e sem overlap:**  
  `@[.claude/prompts/driven-development/full_app_validator.md]`  
  *Faça a validação holística 360° desta aplicação e apresente o Health Card executivo.*

* **Planejar feature com SDD e Schemas Zod:**  
  `@[.claude/prompts/driven-development/sdd_spec_driven.md]`  
  *Crie o Software Design Document e os Schemas Zod para a nova funcionalidade.*

* **Criar testes de invasão, abuso e concorrência (SecDD):**  
  `@[.claude/prompts/driven-development/secdd_abuse_cases.md]`  
  *Crie a suíte de testes de abuso para o módulo de pagamentos e transferências.*

* **Modelar comportamento em Gherkin (BDD):**  
  `@[.claude/prompts/driven-development/bdd_behavior_driven.md]`  
  *Modele as regras de transição de status do pedido em arquivos .feature com sintaxe Gherkin.*

* **Aplicar TDD em nova lógica (Red-Green-Refactor):**  
  `@[.claude/prompts/driven-development/tdd_test_driven.md]`  
  *Aplique TDD para criar os testes unitários antes de codificar a lógica.*

* **Validar contratos de API e prevenir breaking changes (CDD / Pact):**  
  `@[.claude/prompts/driven-development/cdd_contract_driven.md]`  
  *Valide os contratos da API e certifique-se de que não há breaking changes com o frontend.*

* **Modelar regras de negócio e limites de agregação (DDD):**  
  `@[.claude/prompts/driven-development/ddd_domain_driven.md]`  
  *Modele o domínio deste módulo aplicando DDD estratégico e tático.*

* **Eliminar estados ilegais por tipagem estrita (TypeDD):**  
  `@[.claude/prompts/driven-development/typedd_type_driven.md]`  
  *Refatore este modelo de dados aplicando Type-Driven Design para eliminar estados ilegais.*

* **Modelar banco de dados a partir dos padrões de acesso (DataDD):**  
  `@[.claude/prompts/driven-development/datadd_data_driven.md]`  
  *Modele o esquema do banco de dados e os índices a partir dos padrões de acesso da aplicação.*

* **Gerar e rodar a suíte completa de testes:**  
  `@[.claude/prompts/driven-development/test_suite_generator.md]`  
  *Gere a suíte de testes unitários e de integração deste módulo e execute até passar 100%.*

* **Gerar documentação técnica completa (Docs-as-Code & C4):**  
  `@[.claude/prompts/driven-development/technical_documentation.md]`  
  *Gere a documentação técnica completa da aplicação em docs/architecture/.*

* **Criar dicionário do projeto (CONTEXT.md e regras de IA):**  
  `@[.claude/prompts/driven-development/project_context.md]`  
  *Crie o CONTEXT.md com o dicionário de negócio deste repositório e os arquivos de configuração para IAs.*

---

### ⚙️ 3. DevOps, CI/CD & SRE (3 Prompts)

* **Auditar CI/CD contra script injection e configurar OIDC:**  
  `@[.claude/prompts/devops/cicd_pipeline.md]`  
  *Audite os workflows de CI/CD contra script injection e configure autenticação OIDC com pinning SHA256.*

* **Auditar Docker e Kubernetes:**  
  `@[.claude/prompts/devops/iac_docker_k8s.md]`  
  *Audite Dockerfiles e manifestos Kubernetes garantindo securityContext restrito e limites de recursos.*

* **Auditar resiliência de filas, OTel e graceful shutdown:**  
  `@[.claude/prompts/devops/resilience_observability.md]`  
  *Audite os workers de mensageria, configure retry com DLQ, OpenTelemetry e graceful shutdown.*

---

### ⚡ 4. Jev & System One Models (8 Prompts)

* **Eliminar gargalos de LLMs com Two-Model Cascades e primitivas tipadas:**  
  `@[.claude/prompts/jev/system_one_architecture.md]`  
  *Analise este pipeline de IA e desenhe uma arquitetura em cascata Two-Model Cascade com Jev.*

* **Interceptar chamadas de ferramentas em agentes em <100ms:**  
  `@[.claude/prompts/jev/agent_guardrails_safety.md]`  
  *Implemente um guardrail de execução de tools em tempo real com Jev antes de comandos sensíveis.*

* **Criar roteamento de intenção e despacho dinâmico de alta velocidade:**  
  `@[.claude/prompts/jev/intent_routing_dispatch.md]`  
  *Projete uma camada de despacho dinâmico para triagem de requisições com Jev.*

* **Validar fidedignidade de RAG e verificar citações pós-geração:**  
  `@[.claude/prompts/jev/rag_verification_guardrails.md]`  
  *Audite o pipeline de RAG adicionando re-ranking e verificação de citações pós-geração com Jev.*

* **Eliminar falsos positivos na detecção de segredos com validação semântica:**  
  `@[.claude/prompts/jev/secret_detection_triage.md]`  
  *Construa um pipeline de triagem de segredos combinando regex e validação semântica com Jev.*

* **Escanear Agent Skills e configurações MCP contra tool poisoning:**  
  `@[.claude/prompts/jev/mcp_agent_security_scan.md]`  
  *Escaneie os diretórios de Agent Skills e configurações MCP para detectar comportamentos suspeitos.*

* **Sanitizar e mascarar dados sensíveis (PII) em 3 camadas:**  
  `@[.claude/prompts/jev/pii_sanitization_guardrail.md]`  
  *Implemente um guardrail de PII em três camadas com Jev antes de enviar dados a LLMs externos.*

* **Realizar triagem de falhas e cálculo determinístico de CVSS v3.1/v4.0:**  
  `@[.claude/prompts/jev/vulnerability_triage_cvss.md]`  
  *Construa uma esteira de triagem de segurança extraindo métricas qualitativas e calculando a pontuação CVSS.*
